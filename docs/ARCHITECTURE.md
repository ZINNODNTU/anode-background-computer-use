# Architecture & task lifecycle

## Components
1. **Task scheduler:** task states `queued → acquiring-seat → running → verifying → completed|failed|needs-human`.
2. **Seat adapter:** wrapper over Anode MCP/CLI, always check session/capabilities before execution.
3. **Lease manager:** single writer, TTL/heartbeat, lease token enforced at every action, non-idempotent actions not replayed blindly.
4. **Observer:** read-only screen previews; action events from tool call/result; agent health and status.
5. **Takeover coordinator:** atomic transition `agent-owned → pausing → human-owned → resuming → agent-owned`.
6. **Audit store:** minimal metadata, redacted data, short retention, optional screenshots encrypted at rest.

## Execution / observer separation
The observer must not acquire keyboard focus, issue synthetic input or secretly modify the foreground. Capturing and displaying the seat must be independent from the agent's control channel. Avoid network streaming by default for local observer. Every screenshot must carry a verifiable seat/session identifier.

## Task concurrency model
- **Human vs agent:** simultaneous use on different Windows sessions — desired.
- **Agent vs agent on same Anode seat:** serialized GUI actions — mandatory due to Anode's one-seat model.
- **Agent vs agent in distinct apps within one seat:** **not** equivalent to independent desktops; may still conflict over focus/input.
- **Parallel headless tasks:** can proceed concurrently without the seat, bounded by resource limits.
- **True GUI concurrency:** multiple isolated VMs or additional machines/sessions provided by other backends.

## Failure handling
- Lost seat/capture: stop input, mark task `needs-human` or retry only safe read operations.
- Lease expiry: do not permit another agent until reconciliation establishes no command is in flight.
- Unknown click outcome: screenshot/inspect, never automatically click twice.
- Human takeover: cancel pending tool writes, flush event log, verify ownership.
- Wrong session target: fail closed; do not fall back to physical desktop.

## Implementation interfaces (conceptual)

```typescript
interface SeatAdapter {
  checkCapabilities(): Promise<{ seatReady: boolean; input: boolean; capture: boolean }>;
  acquireLease(agentId: string): Promise<{ token: string }>;
  performAction(token: string, action: GUIAction): Promise<ActionResult>;
  capture(token?: string): Promise<{ seatId: string; imageRef: string }>;
  releaseLease(token: string): Promise<void>;
}
```

*Interface is illustrative only: not the literal Anode API.*

## Seat capacity vs. application capacity

Anode currently provides **one active child seat per PC**, not a one-application limit. **Multiple applications** may run in that seat, but all share the same session input/focus; the GUI lease should therefore cover **the entire seat**, not just a window. A separate single-instance limitation belongs to particular applications, some of which refuse a second copy while the main desktop already owns the instance.

Anode uses the current Windows account (not a guest VM OS). A seat may require native Windows credential entry when automatic sign-in fails. Chrome/Edge in the seat should use dedicated persistent profiles; sign-in from the main desktop is not automatically inherited.

These observations follow [Anode USAGE](https://github.com/skulitom/Anode/blob/main/docs/USAGE.md) and [ARCHITECTURE](https://github.com/skulitom/Anode/blob/main/docs/ARCHITECTURE.md); this repository's event timeline, lease implementation and monitoring dashboard remain proposed, not deployed.
