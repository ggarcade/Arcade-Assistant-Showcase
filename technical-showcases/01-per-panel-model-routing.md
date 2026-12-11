# 01 · Per-panel model routing

**Problem.** Nine personas, four AI providers, and models that change every few months. Hard-coding a model into each persona would mean a software release for every model change, and putting provider keys on every cabinet drive would leak them the moment a drive is cloned.

**Design.**

- A cloud table holds one row per panel: provider, model, fallback provider, fallback model, and limits. An optional per-cabinet row can override the fleet default.
- The cabinet never calls a provider directly. It calls a cloud proxy with its own device credential, and the proxy holds the provider keys.
- If the primary provider fails with a temporary error, the call is retried once on the fallback.

```mermaid
flowchart LR
    P["Persona panel"] --> R["Resolve route<br/>cabinet row, else fleet row"]
    R --> X["Cloud proxy<br/>(device credential)"]
    X -->|primary| A["Provider A"]
    X -->|temporary error| B["Fallback provider"]
```

## Illustrative code

```python
from dataclasses import dataclass

TEMPORARY_ERRORS = {429, 500, 502, 503, 504}


@dataclass(frozen=True)
class Route:
    provider: str
    model: str
    fallback_provider: str | None = None
    fallback_model: str | None = None


def resolve_route(panel: str, cabinet_id: str, rows: list[dict]) -> Route:
    """A cabinet-specific row wins over the fleet-wide row for the same panel."""
    cabinet_row = next((r for r in rows if r["panel"] == panel and r["cabinet_id"] == cabinet_id), None)
    fleet_row = next((r for r in rows if r["panel"] == panel and r["cabinet_id"] is None), None)
    row = cabinet_row or fleet_row
    if row is None:
        # Fail loud: a persona with no route is a configuration error, not a silent default.
        raise LookupError(f"No model route configured for panel '{panel}'")
    return Route(row["provider"], row["model"], row.get("fallback_provider"), row.get("fallback_model"))


def ask(panel: str, cabinet_id: str, prompt: str, rows: list[dict], proxy) -> str:
    route = resolve_route(panel, cabinet_id, rows)
    status, text = proxy.call(route.provider, route.model, prompt)
    if status == 200:
        return text
    if status in TEMPORARY_ERRORS and route.fallback_provider:
        status, text = proxy.call(route.fallback_provider, route.fallback_model, prompt)
        if status == 200:
            return text
    raise RuntimeError(f"{panel}: AI provider unavailable (status {status})")
```

**Result in production.** Changing which model a persona uses is a row change in the cloud. The library persona runs on Grok by default while other personas run on Gemini, and a newer model can be trialled on one cabinet before the fleet.
