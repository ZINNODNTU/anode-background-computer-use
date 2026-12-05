# Strengths, weaknesses & alternatives

| Solution | Main desktop uninterrupted | Separate Windows session | Observer | GUI concurrency | Notes |
| --- | --- | --- | --- | --- | --- |
| Anode native MCP/CLI | Intended yes | Yes, child session | Built-in viewer (`anode show`); enriched dashboard proposed | **One seat, agents take turns** | Windows Pro-family x64, not a sandbox |
| Windows-MCP on main desktop | Not guaranteed | No | Captures available | One shared focus/pointer | May pause on human control |
| Windows-MCP hosted in Anode | Shown in Anode demonstration | Yes, via Anode | Via Anode viewer | One shared seat | Limited validation; not proof under active human use |
| BgDesk | Intended yes | Uses separate session | Agent monitoring UX | Consult BgDesk documentation | Independent project, not Anode integration |
| Full Windows VM | Usually yes | Separate OS | Remote viewer | Multiple VMs possible | Higher setup/resource overhead; stronger isolation if correctly configured |
| API/headless browser | Yes for non-GUI workflows | Not needed | Logs/traces | Usually high | Preferred when desktop GUI is unnecessary |

## What Anode does well
- Natural mouse/keyboard/focus separation because the AI works on another Windows session.
- Ordinary GUI programs and headed browsers can operate in the background.
- MCP and CLI make agent wiring feasible without a custom OS virtualization stack.
- A built-in seat viewer allows a human to open/close visual observation.

## What Anode does not promise
- Multi-seat GUI parallelism on one PC.
- Security isolation from the user's files/accounts/network.
- Universal compatibility with DRM/protected fullscreen, GPU-specific or single-instance software.
- Transparent interception of all existing agent/computer-use tools.
- Fully featured action timeline / polished multi-agent dashboard out of the box.

## Tradeoff decision
Use **Anode + observer** for one concurrent GUI agent while the user works, plus queued GUI jobs and parallel non-GUI tasks. Use VM/remote agents if independent multiple GUI sessions or hard sandbox isolation is a requirement.
