# Security and Privacy

Two subjects: how Arcade Assistant protects cabinets and players, and how this public showcase was cleared for publication.

## How the product protects cabinets and players

| Control | What it does |
|---|---|
| No provider keys on cabinets | AI provider keys live only in cloud edge-function secrets. Cabinets call proxies with their own credential. |
| Per-device credentials | Each cabinet gets its own scoped credential through a one-time enrollment code, so no two cabinets share a secret. |
| Machine-bound local vault | The local credential store is tied to the machine, so it does not survive being copied to another drive. |
| Row-level security | Enabled on every cloud table; changes go through timestamped migrations. |
| Allow-listed remote commands | The fleet channel accepts a short list of named commands and nothing else. |
| Clone seal and preflight | Before a drive is duplicated, a preflight scan blocks it if it still holds one cabinet's identity, generated state or private strings. |
| Undo for every write | Configuration changes back up what they replace. |

## How this showcase was cleared

This repository is a new Git repository with its own history. It is not a copy or fork of the production repository, and none of the production Git history is included.

Before publishing, every file was reviewed against this checklist:

| Check | Result |
|---|---|
| API keys, tokens, credentials | None. Automated pattern scan over every file, plus a manual read |
| Environment files | None present |
| Customer identities | None. The 4-player customer cabinet is described only by its player count |
| Cabinet identifiers, hostnames, network addresses | None |
| Cloud project identifiers, URLs, private infrastructure configuration | None |
| Proprietary production source code | None. Code samples were written for this showcase and are simplified illustrations |
| Diagnostic logs | None |
| ROMs, game assets, third-party artwork, screenshots | None. Diagrams are Mermaid text that GitHub renders |
| Private Git history | None. This repository's history starts with the showcase itself |
| License | None granted. All rights reserved |

Product and emulator names (for example MAME, RetroArch, LaunchBox, LEDBlinky, LED-Wiz) are mentioned only to describe what Arcade Assistant integrates with. They belong to their respective owners.
