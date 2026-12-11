# 03 · Teach-once controls with provenance

**Problem.** Every cabinet is wired a little differently. Thousands of arcade games each need their own control file. Writing them by hand is impossible, and copying them from another cabinet silently gives players the wrong buttons.

**Design.**

1. **Teach.** The owner presses each control once when asked. The cabinet records which physical input each logical control produces.
2. **Generate.** Per-game control files are built from the teach and the game's own layout.
3. **Stamp provenance.** Every generated file records which cabinet and which teach it came from.
4. **Refuse foreign files.** A file stamped by another cabinet, or by an older teach, is marked as needing a local rebuild instead of being trusted.

This last step came from a real failure: a cloned drive carried 193 control files generated for the donor cabinet's wiring, and a game played with the wrong buttons on the new cabinet.

```mermaid
flowchart LR
    T["Owner presses each control"] --> TB["Teach record<br/>(this cabinet)"]
    TB --> G["Generate per-game files"]
    G --> S["Stamp: cabinet + teach version"]
    S --> C{"On load:<br/>stamp matches?"}
    C -->|yes| OK["Use it"]
    C -->|no| RB["Mark: needs local rebuild"]
```

## Illustrative code

```python
import hashlib
import json
from dataclasses import dataclass


@dataclass(frozen=True)
class Teach:
    cabinet_id: str
    bindings: dict[str, str]  # logical control -> physical input, e.g. "P1_BUTTON1" -> "PAD0_B"

    @property
    def version(self) -> str:
        blob = json.dumps(self.bindings, sort_keys=True).encode()
        return hashlib.sha256(blob).hexdigest()[:12]


def generate(game: str, layout: list[str], teach: Teach) -> dict:
    missing = [c for c in layout if c not in teach.bindings]
    if missing:
        raise ValueError(f"{game}: teach has no binding for {missing}")  # never guess a button
    return {
        "game": game,
        "controls": {c: teach.bindings[c] for c in layout},
        "provenance": {"cabinet_id": teach.cabinet_id, "teach_version": teach.version},
    }


def classify(file: dict, teach: Teach) -> str:
    stamp = file.get("provenance", {})
    if stamp.get("cabinet_id") != teach.cabinet_id:
        return "foreign: needs local rebuild"
    if stamp.get("teach_version") != teach.version:
        return "stale: needs rebuild from current teach"
    return "current"
```

**Result in production.** A new cabinet's owner teaches the controls once. The cabinet then builds its own game files, and a cloned drive cannot pass off another cabinet's buttons as its own.
