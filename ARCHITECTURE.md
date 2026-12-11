# Architecture

Arcade Assistant runs on the arcade cabinet's own Windows PC. The cloud adds AI conversation, fleet management and score history, but the cabinet does not depend on the cloud to play games.

This page describes the design. It does not publish the production source code.

---

## 1. The stack on the cabinet

```mermaid
flowchart TB
    subgraph Screen["What the player sees"]
        SH["Electron shell<br/>full-screen, summoned by a cabinet button"]
        UI["React + Vite UI<br/>nine persona panels, shared panel kit"]
        SH --> UI
    end
    subgraph Local["Local services"]
        GW["Gateway: Node.js + Express<br/>serves the UI, proxies the backend,<br/>WebSockets, AI routes"]
        BE["Backend: Python + FastAPI<br/>70 routers, game lifecycle,<br/>hardware, config writers"]
        FL["Fleet agent (Python)<br/>heartbeat, remote commands"]
    end
    subgraph Content["Cabinet content"]
        LB["LaunchBox library<br/>+ C# bridge plugin"]
        EM["Emulators<br/>MAME, RetroArch, PCSX2, Dolphin,<br/>DuckStation, PPSSPP, Supermodel,<br/>Flycast, Hypseus and others"]
        LUA["MAME Lua plugins<br/>scores, game report,<br/>4-way stick, game state"]
    end
    subgraph Hardware["Cabinet hardware"]
        ENC["Encoder board<br/>(sticks + buttons)"]
        LED["LED-Wiz boards<br/>via LEDBlinky"]
        GUN["Light guns"]
        MQ["Marquee display"]
    end
    UI <--> GW <--> BE
    BE --> LB
    BE --> EM
    EM --> LUA --> BE
    BE --> ENC
    BE --> LED
    BE --> GUN
    BE --> MQ
```

| Layer | Technology | Job |
|---|---|---|
| Shell | Electron | Full-screen window that a cabinet button summons over a running game |
| UI | React, Vite | Nine persona panels built from one shared panel kit |
| Gateway | Node.js, Express | Serves the UI, proxies the backend, carries WebSocket events, runs some AI routes |
| Backend | Python, FastAPI | Game launch and exit, hardware access, configuration writers, scores, persona tools |
| Fleet agent | Python | Sends heartbeats and runs allow-listed remote commands |
| Library bridge | C# LaunchBox plugin | Lets the backend see and drive the LaunchBox game library |
| Game hooks | MAME Lua plugins | Read high scores and game state from inside running MAME games |

### Three fixed roots

Early versions searched the disk for files and broke as soon as a path moved. The architecture now fixes three roots and validates them at startup:

| Root | Holds |
|---|---|
| **Repo root** | Source code, prompts, scripts, the built UI |
| **Drive root** | Emulators, game library, BIOS files, media |
| **Identity root** | This cabinet's identity, state, logs and backups |

Keeping identity apart from content is what makes a drive cloneable: copy the content, then give each new cabinet its own identity.

---

## 2. Persona architecture

Each persona is a panel, a prompt and a set of tools, with a written charter of what it **sees**, what it **may do**, what it **may not do**, and how its work is **proven**.

```mermaid
flowchart LR
    P["Player speaks or types"] --> PN["Persona panel"]
    PN --> R{"Per-panel routing<br/>(cloud config table)"}
    R --> M1["Gemini"]
    R --> M2["Grok"]
    R --> M3["Claude"]
    R --> M4["OpenAI"]
    M1 & M2 & M3 & M4 --> T["Persona tools<br/>(only the ones in its charter)"]
    T --> PV["Preview of the change"]
    PV --> AP["Apply, with a backup"]
    AP --> UN["Undo restores the exact prior state"]
```

- **Provider and model are data, not code.** A cloud table names each panel's provider, model and fallback. Changing a persona's model is a row change, not a release. LoRa, the library persona, runs on Grok by default.
- **Jurisdiction.** Each subject has one owner. Arcade controls belong to Chuck, console emulators to the Wizard, light guns to Gunner, lights to Blinky. A persona does not write another persona's files, and the persona that owns a subject is the one that speaks about it.
- **Preview, apply, undo.** Personas that change configuration show the change first, back up what they replace, and can put back the exact prior state.
- **Fast paths for common requests.** The library persona answers common requests from rules for speed and hands open-ended sentences to the model.

See [technical-showcases/01-per-panel-model-routing.md](technical-showcases/01-per-panel-model-routing.md).

---

## 3. Hardware and software integration

| Hardware | How Arcade Assistant handles it |
|---|---|
| **Encoder board** (sticks and buttons) | The owner teaches the cabinet by pressing each control once. Chuck turns the teach into per-game controls for MAME and other emulators. The system learns the board's current mode from live input instead of requiring new firmware. |
| **LED-Wiz boards** (three on the 2-player cabinet) | Blinky drives LEDBlinky so each game lights only the buttons it uses, and can repair the resting light layout. |
| **Light guns** | Gunner detects guns through Windows device listings and reports four honest states instead of guessing. |
| **Handheld controllers** | The Wizard seats handheld controllers for console emulators alongside the arcade panel. |
| **Marquee display** | Shows art for the selected or running game. |
| **Microphone and speakers** | Speech in and out, with automatic ducking of game audio while a persona speaks. |

Two lessons shaped this layer:

1. **Generated files carry provenance.** Configuration built for one cabinet's wiring is marked with where it came from. On a different cabinet it is treated as foreign and rebuilt from that cabinet's own teach instead of being trusted. See [technical-showcases/03-teach-once-controls.md](technical-showcases/03-teach-once-controls.md).
2. **Every write can be undone.** See [technical-showcases/04-undo-first-config-writes.md](technical-showcases/04-undo-first-config-writes.md).

---

## 4. Game lifecycle

```mermaid
sequenceDiagram
    participant P as Player
    participant L as LoRa (library)
    participant B as Backend
    participant E as Emulator
    participant D as Dewey (coach)
    P->>L: "Play Galaga"
    L->>B: launch request
    B->>B: pick launch adapter, set controls and lights
    B->>E: start game, bring it to the front
    B-->>B: record the launch attempt
    P->>D: presses the summon button mid-game
    D->>E: pause the game
    D->>D: look at the screen, find the moment
    D-->>P: coaching, spoken and on screen
    P->>E: resume
    E-->>B: game ends, scores read by Lua plugin
    B-->>B: credit score to signed-in player
```

The backend chooses one of about 20 launch adapters per emulator family, tracks every launch attempt in a log, and returns control to the cabinet's front end when the game exits. Holding the exit button (1.5 seconds by default) leaves a game.

See [technical-showcases/05-in-game-coaching-pipeline.md](technical-showcases/05-in-game-coaching-pipeline.md).

---

## 5. Cloud and fleet layer

```mermaid
flowchart LR
    subgraph C1["Cabinet"]
        A["Fleet agent"]
        B["Backend"]
    end
    subgraph S["Supabase"]
        E1["cabinet API<br/>edge function"]
        E2["AI proxy<br/>edge functions"]
        T[("Tables with RLS:<br/>cabinets, credentials,<br/>panel config, scores,<br/>commands, telemetry")]
    end
    FC["Fleet Console<br/>(separate web app)"]
    A -- "heartbeat / poll commands" --> E1
    B -- "scores, config" --> E1
    B -- "persona requests" --> E2
    E1 --> T
    E2 --> AI["AI providers"]
    FC --> T
```

- **Enrollment.** A new cabinet is enrolled with a one-time code issued from the Fleet Console. Redeeming it installs the cabinet's own identity and credential.
- **Per-device credentials.** Cabinets authenticate with their own scoped credential. AI provider keys live only in edge-function secrets.
- **Row-level security** is on for every table. Migrations are timestamped.
- **Remote commands** are a fixed allow-list: ping, sync configuration, download update, apply update, roll back. Today the build is deliberately **stage-only**: an update can be downloaded and staged, while apply and rollback are defined but intentionally inert until a reviewed apply path is turned on. See [technical-showcases/02-fleet-command-loop.md](technical-showcases/02-fleet-command-loop.md).
- **Fleet Console.** A separate web application for operators. It is a different repository and is not covered in detail here.

---

## 6. Recovery and resilience

| Mechanism | What it does |
|---|---|
| Startup gates | Validate roots, identity and required services before the cabinet goes live |
| Component restart tasks | Restart the backend, gateway or shell one at a time without rebooting the PC |
| Undo folders and backups | Every configuration writer keeps what it replaced |
| Reset to known default | "Reset" writes the known good end state rather than replaying past steps |
| Staged updates | Fleet updates are downloaded and staged only; remote apply and rollback are designed but not yet switched on |
| Factory seal | A clone-preparation step strips one cabinet's identity and generated state before a drive is duplicated |
