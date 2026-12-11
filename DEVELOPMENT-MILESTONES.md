# Development Milestones

Dates come from the production repository's commit history. Each entry is a step that changed what the cabinet could do.

```mermaid
timeline
    title Arcade Assistant, 2026
    February : First commit : LED logic and tournament monitor : Persona card grid
    March : Shared Engineering Bay sidebar for personas : Diagnosis Mode planned
    June : Dewey knowledge base and conversation memory : Supabase security hardening
    July : Clean code-only restart of the production line : Per-device cabinet credentials : MAME score reading
    August : Cabinet enrollment codes : Fleet agent update staging : Controller teach and Configure All
    September : LoRa runs on Grok : Persona panels standardized : Clone seal and preflight gate
    October : Exit hold and pause screens : Golden drive cloned to a 4-player customer cabinet : Grok becomes push gatekeeper
    November : Board mode learned from live input : Signed-in players across the cabinet
    December : Dewey coaches named games with move lists : Dewey Ultra Coaching : Doc reads PC temperatures
```

## Detail

| Date | Milestone |
|---|---|
| 2026-02-01 | First commit of the Arcade Assistant codebase |
| 2026-02-03 | Tournament monitor and stateless cloud sessions for the library and score personas |
| 2026-02-08 | LED control logic consolidated |
| 2026-03-02 | One shared chat sidebar for the engineering personas, backed by a unified AI route |
| 2026-06-17 to 06-19 | Dewey's knowledge base, media awareness and search caching |
| 2026-07-06 | Clean, code-only restart of the production line; the current branch history begins here |
| 2026-07-16 to 07-20 | Per-device cabinet credentials and factory-issued credentials in the cloud |
| 2026-08-09 | One-time enrollment codes for new cabinets |
| 2026-08-10 | Fleet agent can download and stage updates (stage-only by design) |
| 2026-08-14 onward | "Configure All": the console persona writes controller setup for every console emulator in one pass |
| 2026-09-10 | LoRa, the library persona, runs on Grok through a cloud proxy using the cabinet's enrolled identity |
| 2026-09-15 | Every engineering persona moved onto one shared panel kit |
| 2026-09-25 | Clone seal and preflight gate: a drive is checked and stripped of one cabinet's private state before duplication |
| 2026-10-01 | Pause screens for console games |
| 2026-10-09 | Holding the exit button leaves a game (1.5 seconds by default) |
| October 2026 | The golden drive is cloned to a 4-player cabinet built for a customer; development moves there and the 2-player cabinet pulls proven work back |
| 2026-10-21 | Roles recorded: Grok gates what is pushed to GitHub; Claude builds and recommends; Greg proves at the cabinet and pulls onto the golden drive |
| 2026-11-22 | The cabinet learns the encoder board's mode from live input, with no firmware change |
| 2026-12-03 to 12-05 | Signed-in players: Dewey greets them, remembers their last game, and their play history grows |
| 2026-12-04 to 12-09 | Dewey coaches named games with their own move lists (Street Fighter, Mortal Kombat and more) |
| 2026-12-09 to 12-10 | Dewey Ultra Coaching: checked key moments for selected games, and a test bench of 122 labelled game screens |
| 2026-12-11 | Doc reads the PC's real temperatures and gives one plain verdict on the computer's health |

## Two cabinets, two states

Development now leads on the 4-player customer cabinet. The 2-player cabinet, which holds the golden drive, pulls work after it is proven.

On 2026-12-11 the 2-player cabinet's branch was **33 commits behind** the 4-player line, and a sync was in progress. The items not yet on the 2-player cabinet were all from 9 to 11 December:

- Dewey Ultra Coaching for seven more games, and the 122-screen recognition bench
- Repair of the resting button-light layout
- Doc's PC check-up and temperature history
- Microphone level keeper
- A second RetroArch instance for run-ahead
- Dewey's read-only game-state reader and MAME memory plugin (both built, both off or not installed by default)

The 2-player cabinet also carries its own work not on the 4-player line, chiefly two library-search improvements for LoRa and the investigation logs for its two-player handheld controller setup.
