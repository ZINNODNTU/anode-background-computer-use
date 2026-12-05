# Roadmap & test strategy

## Phase 0 — Compatibility and evidence
- Detect Windows SKU, architecture, Anode version, seat session ID and feature capabilities.
- Smoke tests: launch Notepad and Chrome inside seat; click, type, screenshot and verify seat/process ownership.
- Record precise environment, versions, timestamps and pass/fail evidence.

## Phase 1 — Reliable single-agent flow
- Anode adapter, verified targeting, strict fail-closed behavior.
- Exclusive lease with heartbeat, timeout, reconciliation and idempotency safeguards.
- Event stream from actual tool calls, not speculative video analysis.

## Phase 2 — Live observer
- Hidden/no streaming; thumbnail rate limit; focused adaptive preview.
- Read-only controls, redaction, explicit save/retention configuration.
- View open/close while task continues; no change to desktop main focus.

## Phase 3 — Human handoff
- Atomic pause, stop pending inputs, human takeover inside seat, manual handback.
- Human intervention prompts for credentials and uncertain actions.

## Phase 4 — Multi-task orchestration
- Task queue; priorities; per-task context; cancel and retry safeguards.
- Headless tasks run parallel; GUI seat remains single-writer.
- Later: pluggable remote/VM seat pool for actual parallel GUI agents.

## Test matrix

| Test | Procedure | Pass condition |
| --- | --- | --- |
| Main cursor | User moves mouse on main desktop while agent clicks seat | Pointer unchanged by agent |
| Focus isolation | User types in local editor during agent input | Local editor keeps focus, content separate |
| Session targeting | Compare process session ID and capture target | All actions/captures from seat |
| Observer overhead | Compare idle/hidden/thumbnail/focused states | CPU/RAM/FPS recorded; configurable limits |
| Wrong-target failure | Force seat unavailable then call click | Fail closed; no input on main desktop |
| Dual agent contention | Issue simultaneous GUI commands | Exactly one valid owner, other queued |
| App compatibility | Test Chrome, Notepad, dialog, single-instance app | Per-app outcome documented |
| Takeover handoff | Pause during task; user acts; resume | No overlapped input, no blind replay |
| Privacy | Trigger password field, token-like text | No sensitive data in event store/screenshots exported |
| Reconnect | Reconnect with viewer closed and open | Explicit seat state, no hidden fallback |

## Measurement protocol
Collect P50/P95 action latency, capture latency, failed actions, CPU/RAM peak/idle, GPU use where applicable, thumbnail/focused FPS, persistent disk consumption, and number of unintended focus/pointer changes. Do 3+ runs per scenario. Do not claim performance improvement without measurement.
