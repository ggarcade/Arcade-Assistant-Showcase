# 04 · Undo-first configuration writes

**Problem.** Personas edit real emulator and lighting configuration files on a customer's machine. A bad write can break a game, and "undo" that replays steps in reverse drifts over time.

**Design.**

- **Preview** the change before it is applied.
- **Back up** the exact bytes being replaced into a dated undo folder.
- **Write atomically**: write to a temporary file, then swap it in, so a power cut never leaves half a file.
- **Undo restores bytes**, not steps.
- **Reset writes the known default**, the documented good end state, instead of replaying history.

```mermaid
flowchart LR
    R["Requested change"] --> P["Preview diff"]
    P --> B["Back up current bytes"]
    B --> W["Atomic write"]
    W --> U["Undo: restore backed-up bytes"]
    W --> D["Reset: write known default"]
```

## Illustrative code

```python
import difflib
import os
import shutil
import tempfile
from datetime import datetime
from pathlib import Path


def preview(target: Path, new_text: str) -> str:
    old = target.read_text(encoding="utf-8") if target.exists() else ""
    return "".join(difflib.unified_diff(old.splitlines(True), new_text.splitlines(True), "before", "after"))


def apply(target: Path, new_text: str, undo_root: Path) -> Path:
    stamp = datetime.now().strftime("%Y%m%d-%H%M%S")
    undo_dir = undo_root / stamp
    undo_dir.mkdir(parents=True, exist_ok=False)
    backup = undo_dir / (target.name + (".bak" if target.exists() else ".absent"))
    if target.exists():
        shutil.copy2(target, backup)
    else:
        backup.touch()  # record that there was no file, so undo can remove it

    fd, tmp = tempfile.mkstemp(dir=target.parent, prefix=target.name + ".")
    with os.fdopen(fd, "w", encoding="utf-8") as fh:
        fh.write(new_text)
    os.replace(tmp, target)  # atomic swap on the same volume
    return backup


def undo(target: Path, backup: Path) -> None:
    if backup.suffix == ".absent":
        target.unlink(missing_ok=True)
    else:
        shutil.copy2(backup, target)
```

**Result in production.** Each configuration writer keeps what it replaced, so a change on a customer's cabinet can be reversed exactly, and "reset" always lands on the same known state.
