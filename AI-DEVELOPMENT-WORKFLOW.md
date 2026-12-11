# AI Development Workflow

Arcade Assistant was not written by a traditional engineering team. It was built by one founder directing several AI models, each with a defined role, under rules that make their work reviewable, testable and provable on real hardware.

---

## 1. Greg's role

| Role | What it means in practice |
|---|---|
| **Product architect** | Decides what each persona is for, what it may and may not change, and how the parts fit together. |
| **Arcade domain expert** | Knows the cabinets, encoder boards, LED wiring, emulators and game libraries that the software has to work with. |
| **Customer experience designer** | Judges every change from the player's seat. A press that leads to dead air counts as a failure, even when the code is "correct". |
| **Technical decision-maker** | Makes the rulings: which approach, which hardware, what ships and what waits. |
| **AI development orchestrator** | Assigns work to models, routes briefs between them, and sets the rules they work under. |
| **Hardware integration and validation lead** | Runs the physical proofs: plays the game, presses the buttons, watches the lights, at the cabinet. |

---

## 2. The AI team

Every commit carries the tag of the agent that wrote it, so the history itself shows who did what.

| Agent | Role | Evidence |
|---|---|---|
| **Claude** (Claude Code) | Primary builder, reviewer of other agents' work, and runner of proofs on the cabinet | 1,295 tagged commits on the current production line |
| **Traycer** | Larger planned batches in its own workspace, run as multi-agent jobs with one lane per sub-agent | 576 tagged commits (tagged `[Traycer]` and `[Tracer]`) |
| **Codex** | Implementer for heavier sections, from briefs written by Claude | 36 tagged commits |
| **Grok** | Project lead, reviewer, gatekeeper for what is pushed, researcher, runtime model for the library persona, and occasional implementer | See section 4 |
| **Gemini** | Lead architect in the early months; runtime model for most personas today | Project instruction files; cloud routing configuration |

Earlier experiments also used Jules and other assistants for audits and reviews.

---

## 3. How a requirement becomes proven software

```mermaid
flowchart TB
    G1["Greg states the goal<br/>from the customer's seat"] --> M["Map first<br/>read the code, logs and history;<br/>draw the path the player takes"]
    M --> R{"Greg rules<br/>one decision at a time"}
    R --> B["Brief<br/>written to a file: facts, rules,<br/>scope, proofs required"]
    B --> I["Build<br/>small tagged commits with tests"]
    I --> V["Review by a different agent<br/>re-run the tests, check every claim"]
    V -->|issues| I
    V --> P["Proof on the cabinet<br/>Greg plays it; logs confirm it"]
    P -->|fails| M
    P --> F["Pushed to GitHub<br/>after the push gate"]
    F --> D["Pulled onto other cabinets"]
```

### Rules the agents work under

These rules came from real failures and are written into the project's agent instructions.

- **Evidence before claims.** Every finding is marked verified, reasoned or unknown. Guessing is called out.
- **Fail loud.** Code must never hide a failure. A swallowed error is treated as a defect.
- **Small, scoped changes.** An agent stops and asks if a task grows past a few files.
- **Separate the builder from the checker.** One agent writes the brief, another builds, and a third verifies before anything counts as done.
- **Briefs are self-contained files.** Each brief stands on its own, so any model can pick it up with no prior context.
- **No restarts during play.** Agents check that no game is running before restarting anything on a live cabinet.
- **Proven on one cabinet before the fleet.** Work is proven on the lead cabinet, then pushed, then pulled by the others.

### Where AI accelerates the work

| Stage | What the models do |
|---|---|
| Translating requirements | Turn Greg's spoken direction into a written brief with facts, scope and proofs |
| Diagnosis | Read logs, trace a button press or a game launch end to end, and draw the path as a diagram |
| Implementation | Write the code and its tests in small commits |
| Review | Re-run tests, check claims in comments and commit messages, and flag anything that would silently do nothing |
| Architecture | Propose options with trade-offs; Greg chooses |
| Research | Gather game knowledge (move lists, key moments) that is then checked before it ships |

---

## 4. Grok's contribution

The following is limited to what the repository history and project documents show.

| When | What Grok did | Evidence in the repository |
|---|---|---|
| June 2026 | Implemented and verified part of Dewey's knowledge base and its lookup | A `[Grok]` commit: Dewey knowledge base folder, index, resolver verification and lookup hardening |
| June 2026 | Audited Dewey and the controller routing | Dedicated audit and prompt files addressed to Grok |
| August 2026 | Worked the fast lane for smaller tasks | A `[Grok]` commit adding a handheld controller to the controller catalogs |
| September 2026 | Became the runtime model for LoRa, the library persona | Commits routing LoRa through a Grok proxy with the cabinet's enrolled identity, and setting the reasoning level for a newer Grok model |
| October 2026 | Led multi-agent investigations, assembling the work of other models | Investigation documents that name "Lead: Grok 4.7" |
| October 2026 | Became the gatekeeper for what is pushed to GitHub for the golden drive | A roles document: Grok decides what is committed to, pushed to or held from GitHub; Claude recommends |
| November 2026 | Implemented an LED board watchdog and encoder resolver | A `[Grok]` commit for the watchdog relaunch and encoder resolver |
| November 2026 | Reviewed open problems and issued rulings | A shared log between Claude and Grok, with review requests, Grok's responses and rulings on the controller path |
| December 2026 | Researched key game moments for in-game coaching | Coaching commits built from Grok's research after each item was checked |

**What Grok did not do:** most of the code was written by Claude and Traycer. Grok's three implementation commits are small next to its roles as lead, reviewer, gatekeeper and researcher. This showcase does not credit Grok with work the history shows other models did.

---

## 5. What this shows

- AI can carry a large, hardware-facing codebase when a human sets clear roles, rules and proofs.
- Choosing the right model for each job (lead, builder, reviewer, researcher, runtime voice) matters more than which single model is "best".
- The founder's domain knowledge and physical testing remain the part AI cannot replace: they decide what "working" means.
