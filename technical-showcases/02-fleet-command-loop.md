# 02 · Fleet command loop

**Problem.** Cabinets sit in homes and venues. The owner needs to know they are alive and to fix them remotely, but a remote channel that can run anything is a security hole.

**Design.**

- A small agent on each cabinet sends a heartbeat and polls for commands.
- Commands come from a **fixed allow-list**. Anything else is rejected and reported.
- Every command reports a result, including "deferred" for actions that are deliberately switched off.
- Dangerous actions (applying an update, rolling back) exist as named commands but stay inert until a separately reviewed path turns them on. Today an update can only be downloaded and staged.

```mermaid
sequenceDiagram
    participant A as Cabinet agent
    participant C as Cloud API
    loop every interval
        A->>C: heartbeat (identity, versions, health)
        A->>C: any pending commands?
        C-->>A: command list
        A->>A: dispatch through allow-list
        A->>C: result for each command
    end
```

## Illustrative code

```python
import logging
from typing import Callable

log = logging.getLogger("fleet-agent")


def ping(cmd: dict) -> dict:
    return {"status": "ok", "result": {"pong": True}}


def stage_update(cmd: dict) -> dict:
    # Download and verify only. Nothing running on the cabinet is replaced.
    return {"status": "ok", "result": {"staged": cmd["payload"]["version"]}}


def deferred(cmd: dict) -> dict:
    # Named and accepted, but intentionally inert until a reviewed apply path exists.
    log.info("%s %s deferred: stage-only build", cmd["type"], cmd["id"])
    return {"status": "failed", "result": {"reason": "deferred_stage_only"}}


HANDLERS: dict[str, Callable[[dict], dict]] = {
    "PING": ping,
    "DOWNLOAD_UPDATE": stage_update,
    "APPLY_UPDATE": deferred,
    "ROLLBACK": deferred,
}


def run_once(api) -> None:
    api.send_heartbeat()
    for cmd in api.pending_commands():
        handler = HANDLERS.get(cmd["type"])
        if handler is None:
            result = {"status": "rejected", "result": {"reason": "not_in_allow_list"}}
        else:
            try:
                result = handler(cmd)
            except Exception as exc:  # report every failure; never drop a command silently
                log.exception("command %s failed", cmd["id"])
                result = {"status": "failed", "result": {"error": str(exc)}}
        api.report(cmd["id"], result)
```

**Result in production.** Cabinets report in, can be pinged and re-synced remotely, and can receive staged updates, without any remote path that can run arbitrary code.
