# Arcade Assistant

**An AI-assisted software ecosystem that runs on real, commercial arcade cabinets.**
Built by Greg, founder of G&G Arcade: an arcade cabinet builder, not a trained software engineer, who directs a team of AI models to turn product vision into working software.

> This is a public showcase. The production source code is proprietary and is not published here.
> Everything below is drawn from the real production repository and its Git history, and is written to hold up under technical scrutiny.

---

## In 60 seconds

| | |
|---|---|
| **Who** | Greg, founder of G&G Arcade. Product architect, arcade domain expert and AI development orchestrator. |
| **Problem** | A home or venue arcade cabinet holds thousands of games across dozens of emulators, plus encoder boards, LED buttons, light guns and marquees. Setting it up and keeping it working takes expert knowledge the owner does not have. |
| **Solution** | Arcade Assistant: nine AI personas on the cabinet itself, each owning one part of the machine (controls, lights, consoles, light guns, game library, coaching, scores, voice, health), backed by a local-first stack and a cloud fleet layer. |
| **Real hardware** | Running today on a 2-player cabinet (the "golden drive" that new cabinets are cloned from) and on a 4-player cabinet built for a customer. |
| **How it was built** | Human-directed, AI-assisted development since February 2026: about 3,000 commits, written by AI coding agents (mostly Claude, plus Traycer, Codex and Grok), each change directed, reviewed and proven at the cabinet by Greg. |
| **Why it matters** | It shows a non-engineer founder shipping a large, hardware-integrated product by running AI models as a disciplined engineering team. |

---

## 🎬 Video demonstration

**Coming soon.** A walkthrough recorded on the cabinets will be linked here. See [demonstrations/VIDEO-DEMO-PLAN.md](demonstrations/VIDEO-DEMO-PLAN.md) for what it will show.

---

## The nine personas

Each panel is a persona with its own job, its own tools and its own limits on what it may change.

| Persona | Owns | What it does on the cabinet |
|---|---|---|
| **LoRa** | Game library | Finds and launches games by conversation ("all the Street Fighter games on this arcade") across thousands of titles. |
| **Dewey** | Coaching and hosting | Pauses the running game when summoned, looks at the screen, and coaches the player using checked move lists and game knowledge. Greets signed-in players and remembers them. |
| **Controller Chuck** | Arcade controls | Learns the cabinet's buttons by having the owner press each one, then writes controls for each arcade game. |
| **Console Wizard** | Console emulators | Configures controllers for console emulators (RetroArch, PCSX2, Dolphin, DuckStation, PPSSPP and others). |
| **LED Blinky** | Button lighting | Lights the buttons each game uses, through LEDBlinky and LED-Wiz boards, and repairs the resting light layout. |
| **Gunner** | Light guns | Detects light guns and reports honestly what is and is not ready. |
| **ScoreKeeper Sam** | Scores and tournaments | Reads high scores from MAME games, credits them to players, and runs tournaments. |
| **Vicky** | Voice | Speech in and speech out for the whole cabinet. |
| **Doc** | System health | Reads the cabinet's own health and explains it in plain words. |

---

## Architecture at a glance

```mermaid
flowchart LR
    subgraph Cabinet["Arcade cabinet (Windows PC)"]
        UI["React UI<br/>9 persona panels"]
        GW["Node.js gateway<br/>port 8787"]
        BE["Python FastAPI backend<br/>70 routers"]
        AG["Fleet agent"]
        UI --> GW --> BE
        BE --> EMU["Emulators + LaunchBox<br/>MAME, RetroArch, PCSX2,<br/>Dolphin and more"]
        BE --> HW["Hardware<br/>encoder board, LED-Wiz,<br/>light guns, marquee"]
        EMU --> LUA["MAME Lua plugins<br/>scores, game state"]
    end
    subgraph Cloud["Supabase cloud"]
        EF["Edge functions<br/>AI proxies, cabinet API"]
        DB[("Postgres + RLS<br/>scores, config, fleet")]
    end
    GW -- "device credential" --> EF
    BE -- "device credential" --> EF
    AG -- "heartbeat, commands" --> EF
    EF --> DB
    EF --> AI["AI providers<br/>Gemini, Grok, Claude, OpenAI"]
```

**Local-first.** Games, controls, lights and scores work on the cabinet itself. The cloud adds AI conversation, fleet management and score history. AI provider keys stay in the cloud: each cabinet signs in with its own device credential, so no provider key ships on a drive.

More in [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Measured, not estimated

Counted on 2026-12-11 from the production repository (current branch unless noted). Line counts include blank lines and comments.

| Measure | Value |
|---|---|
| Development period | February 2026 to today |
| Commits across all branches of the local repository (a handful are early side experiments) | about 3,000 |
| Commits on the current production line since its clean restart on 2026-07-06 | 1,989 |
| Backend (Python, FastAPI) | about 1,100 files, about 300,000 lines |
| Backend tests (pytest) | 552 files, about 219,000 lines |
| Frontend (React) | 341 source files, about 128,000 lines, plus 87 test files |
| Gateway (Node.js) | 165 files, about 84,000 lines, including 68 test files |
| Backend API routers | 70 |
| Emulator launch adapters | about 20 |
| Supabase edge functions / SQL migrations | 13 / 17 |
| Custom MAME Lua plugins | 4 |

Where commits came from on the current line: **Claude 1,295 · Traycer 576 · Codex 36 · Grok 2** (by each commit's agent tag; Grok also has a third commit on an earlier branch). Grok's larger role was as lead, reviewer and gatekeeper, explained in [AI-DEVELOPMENT-WORKFLOW.md](AI-DEVELOPMENT-WORKFLOW.md).

---

## How AI built it

Greg decides what the cabinet should do and how it should feel to a customer. AI models do the software engineering under rules he set:

- **Every change is a small, tagged commit** (`[Claude]`, `[Traycer]`, `[Codex]`, `[Grok]`) with tests, so each one can be reviewed and undone.
- **Planner, builder and checker are different agents.** One model writes the brief, another builds it, and a third checks the work before anything counts as done.
- **Nothing counts as fixed until it works on the cabinet.** Greg plays the game, presses the button or watches the lights.
- **Nothing reaches the fleet until it has been proven on one cabinet.**

Full method: [AI-DEVELOPMENT-WORKFLOW.md](AI-DEVELOPMENT-WORKFLOW.md).

---

## Explore

| Document | What it covers |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | The local-first stack, persona architecture, cloud fleet layer and hardware integration |
| [AI-DEVELOPMENT-WORKFLOW.md](AI-DEVELOPMENT-WORKFLOW.md) | Greg's role, the AI team, and how a requirement becomes proven software |
| [DEVELOPMENT-MILESTONES.md](DEVELOPMENT-MILESTONES.md) | The timeline from first commit to two cabinets in service |
| [ROADMAP.md](ROADMAP.md) | What is built, what is in progress, and what comes next |
| [SECURITY-AND-PRIVACY.md](SECURITY-AND-PRIVACY.md) | How cabinets, players and secrets are protected, and how this showcase was cleared |
| [technical-showcases/](technical-showcases/) | Five engineering patterns, explained with code written for this showcase |
| [demonstrations/](demonstrations/) | The plan for the video walkthrough |

---

## About the builder

Greg founded G&G Arcade to build arcade cabinets. He brings what AI models cannot: years of hands-on arcade knowledge, the customer's point of view, and the discipline to prove every change on physical hardware. Arcade Assistant is what happens when that domain expertise directs AI as an engineering team.

© 2026 G&G Arcade. All rights reserved. This showcase is published for review only. No license is granted to use, copy or redistribute its contents.
