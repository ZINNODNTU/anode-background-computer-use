# Security, privacy and observability

## Threat model
A Windows child session is a UI separation boundary, **not a sandbox**. Files, local account privileges, network, some OS resources and single-instance applications may be shared with the main session. Untrusted sites or agents need stronger isolation (VM or distinct account and controlled permissions).

## Access and secrets
- User approves sensitive actions through an appropriate trusted UI; an agent should not silently bypass confirmation mechanisms.
- Seat credentials are entered by the human into Windows' native prompt; never collect, log, serialize, capture or auto-fill Windows passwords.
- Do not persist browser tokens, cookies, session secrets or full screenshot streams by default.
- Enforce read-only observer tokens with expiration; takeover is a separate, audited capability.

## Telemetry distinction
1. **Action log** — structured call metadata plus result/verification. Reliable if emitted at execution boundary.
2. **Live preview** — sampled seat frames. Useful to watch; it doesn't prove exactly which tool invoked an action.
3. **Capture evidence** — opt-in screenshots with task IDs, timestamps, retention and redaction.
4. **System metrics** — CPU/RAM/latency, no personal content required.

## Recommended retention
- In-memory live frames; avoid storage unless explicitly configured.
- Short rotating redacted action log, configurable storage cap.
- Sensitive capture disabled by default; encrypted, consent-controlled and time-limited when enabled.
- Deletion controls for user, task and whole history.

## Operational controls
- `VIEW_ONLY`, `AGENT_CONTROL`, `HUMAN_CONTROL`, `PAUSED`, `UNAVAILABLE` states.
- Human takeover revokes agent's write lease before accepting human input.
- Seat errors must fail closed rather than redirect tool input to main desktop.
