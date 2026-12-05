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

## Why no VM? What persists?

Anode runs a Windows child session associated with the **current Windows user**, rather than booting a separate guest operating system. Compared with a full Windows VM this can simplify installation, eliminate management of a guest OS/virtual disk, and potentially reduce overhead. **No independent RAM/CPU benchmark is claimed here**: Anode seat applications still consume resources, and protected/fullscreen/GPU workflows may behave differently.

**Windows sign-in is conditional.** Anode may reuse the current account authentication, but when automatic delegation fails the user must respond to a **native Windows credentials prompt**. Using a Windows PIN or Hello on the main desktop is not a guarantee that the child seat opens without a password prompt.

**Browser sign-in is separate but persistent.** Anode's Chrome and Edge profiles are independent from the primary desktop browser profile and persist across seat restarts. A user can sign in once inside the seat browser and often retain the session, but a website may still require reauthentication. A separately signed-in user does not imply cookie sharing with the main desktop.

## A seat is not an application instance

- **One seat per PC at a time:** Anode's seat is shared by agents. Many GUI programs can exist **inside that single seat**.
- **One input/focus domain per seat:** multiple programs do not create multiple independently controlled desktops. Concurrent GUI actions from different agents require a lease/queue; do not assume parallel GUI interactions are safe.
- **Single-instance programs:** a separate limit imposed by individual programs (for example, some Office and launchers). If such a program is already active on the main desktop, starting it from Anode may fail or redirect to the original session.
- **Multiple independent GUI agents:** use separate machines, VMs or another backend offering distinct sessions. Parallel headless/API tasks can run alongside a queued single GUI seat.

## Operational caveats

Anode targets Windows Pro/Enterprise/Education/Server, not Windows Home. Setup requires administrator permissions. Session separation does not isolate account files, secrets, or network; it is **not a security sandbox**. Viewer availability is not proof that every application supports screenshot and synthetic input. Validate each engine/Windows session target, protect logs, and never silently fall back to the main desktop.

Primary sources: [Anode README](https://github.com/skulitom/Anode), [USAGE](https://github.com/skulitom/Anode/blob/main/docs/USAGE.md), [SECURITY](https://github.com/skulitom/Anode/blob/main/docs/SECURITY.md), [COMPARISON](https://github.com/skulitom/Anode/blob/main/docs/COMPARISON.md).
