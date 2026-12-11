# Roadmap

Status as of 2026-12-11. Three plain categories: built and in use, in progress, and planned.

## Built and in use

| Area | What works |
|---|---|
| Nine personas | All nine panels live on both cabinets, on one shared panel kit |
| Game library | LoRa finds and launches games by conversation; runs on Grok by default |
| Game launch and exit | About 20 launch adapters; launch attempts logged; hold-to-exit |
| Arcade controls | Teach-once controls; per-game MAME controls built from the cabinet's own teach, with provenance |
| Console controls | Controller setup written for the console emulators, including handheld controllers |
| Lighting | Per-game button lighting through LEDBlinky and LED-Wiz boards |
| Scores | High scores read from MAME games and credited to players; tournaments |
| Coaching | Dewey pauses the game when summoned, reads the screen and coaches with checked move lists |
| Player identity | Signed-in players; Dewey greets them and remembers their last game |
| Voice | Speech in and out for every persona |
| Fleet | Enrollment codes, per-device credentials, heartbeats, remote ping and config sync, staged update downloads |
| Cloning | Clone seal and preflight gate for duplicating the golden drive |

## In progress

| Area | State |
|---|---|
| Dewey Ultra Coaching | Deep, checked coaching for a growing set of games; a labelled test bench scores how well Dewey recognizes the moment |
| Dewey game-state reading | Read-only game memory readers are built and run in shadow mode, off by default |
| Doc's PC check-up | Temperatures and a plain verdict on the computer itself; live on the 4-player cabinet first |
| Bringing the 2-player cabinet level | Pulling the 4-player cabinet's proven December work |
| New encoder board | A replacement board for the 2-player cabinet is in hand; the owner re-teaches the cabinet after the swap |
| Light guns | Detection and honest readiness are built; calibration waits for the chosen guns on the bench |
| LoRa's model routing | Rethinking how much goes to the model versus fast rules, while keeping the speed |

## Planned

| Area | Plan |
|---|---|
| Remote update apply and rollback | Designed and stubbed; turned on only after a separate review |
| Fleet duplication | Clone the golden drive to more cabinets once the current work settles |
| Stream Deck | A Stream Deck on every build, with Arcade Assistant as a plugin inside Elgato's app (decided, not yet built) |
| More coached games | Extend Ultra Coaching game by game, each checked before it ships |

## Deliberately out of scope

Some lanes were considered and ruled out to finish the product: for example, extra pause-screen work for two late-generation console emulators, and support for one third-party arcade loader. Saying no is part of shipping.
