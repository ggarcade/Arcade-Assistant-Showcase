# 05 · In-game coaching pipeline

**Problem.** A player is stuck mid-game and presses the summon button. A useful coach has to answer within seconds, about *this* moment in *this* game, and must never invent a move that does not exist.

**Design.**

1. **Pause first.** The game is paused and stays on screen, so the player loses nothing.
2. **Look.** Capture the current frame and identify the game, version and the moment on screen.
3. **Ground the answer.** Coaching comes from checked knowledge for that exact game: move lists per game version, and for selected games a pack of verified key moments.
4. **Speak and show.** The answer is spoken, and a card points at the relevant part of the screen in step with the speech.
5. **Measure.** A bench of labelled game screens scores how often the moment is recognized correctly.

```mermaid
sequenceDiagram
    participant P as Player
    participant D as Dewey
    participant G as Game
    participant K as Checked knowledge
    P->>D: summon button
    D->>G: pause
    D->>G: capture frame
    D->>D: identify game, version, moment
    D->>K: move list / key-moment pack for this game only
    K-->>D: grounded facts
    D-->>P: spoken coaching + on-screen pointer
    P->>G: resume
```

## Illustrative code

```python
from dataclasses import dataclass


@dataclass
class Moment:
    game: str
    version: str
    label: str        # e.g. "boss_phase_2"
    confidence: float


def coach(moment: Moment, packs: dict, model) -> str:
    """Answer only from the checked pack for this exact game and version."""
    pack = packs.get((moment.game, moment.version))
    if pack is None:
        # Honest fallback: general advice for the genre, clearly framed, no invented moves.
        return model.general_tip(moment.game)

    facts = pack["moments"].get(moment.label) if moment.confidence >= 0.6 else None
    moves = pack["move_list"]  # one list per game version; never borrowed from a sibling game
    return model.answer(
        instructions="Use only the facts and moves given. If unsure, say so.",
        facts=facts,
        moves=moves,
    )


def bench_score(labelled: list[tuple[bytes, str]], recognize) -> float:
    """Share of labelled screens where the recognized moment matches the label."""
    hits = sum(1 for frame, label in labelled if recognize(frame).label == label)
    return hits / len(labelled)
```

**Result in production.** Dewey pauses the game, coaches named games with their own move lists, and for a growing set of games uses checked key moments. A labelled bench of 122 game screens keeps the recognition honest.
