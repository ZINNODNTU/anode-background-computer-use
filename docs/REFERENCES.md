# Primary references and confidence

Reviewed 2026-12-05. These are upstream statements and published developer tests, **not benchmark results from this repository**.

1. [skulitom/Anode README](https://github.com/skulitom/Anode) — Windows child session, separate focus/input, `anode show`, one seat per PC, system requirements, non-sandbox security boundary. **Confidence:** upstream documentation.
2. [Anode architecture](https://github.com/skulitom/Anode/blob/main/docs/ARCHITECTURE.md) — seat/session implementation. **Confidence:** upstream documentation.
3. [Anode comparison](https://github.com/skulitom/Anode/blob/main/docs/COMPARISON.md) — alternative designs and restrictions. **Confidence:** comparison authored by Anode developer; validate with alternatives independently.
4. [Anode + Windows-MCP walkthrough](https://github.com/skulitom/Anode/blob/main/docs/WINDOWS-MCP.md) — 22 Oct 2026: 13 tool calls, no control-gate pause, no desktop cursor/foreground changes; **nobody actively used the PC during the test**. **Confidence:** developer-reported test, limited scope.
5. [Anode + Claude Code test summary](https://github.com/skulitom/Anode) — 15 Nov 2026: 5 of 6 runs of a small WinForms app, one blocked by permission policy. **Confidence:** developer-reported test, not a general reliability estimate.
6. [enwong93-sketch/background-computer-use](https://github.com/enwong93-sketch/background-computer-use) — independent BgDesk approach; **not built on Anode**. **Confidence:** upstream README.
7. [CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP) — computer-use backend for Windows, which can be launched inside the Anode seat in the upstream walkthrough. **Confidence:** upstream README and walkthrough.

## Integrity policy
Always label statements as **upstream documented**, **developer tested**, **locally validated**, or **proposed**. Do not present illustrative architecture, FPS, or resource estimates as observed facts. Version-pin and provide reproduction steps for any local benchmark.

## Additional verified upstream limitations (2026-12-05)

- [Anode USAGE](https://github.com/skulitom/Anode/blob/main/docs/USAGE.md): one connected child seat per machine; Windows credentials can be requested after Windows Hello/PIN sign-in; single-instance programs can fail to run in both sessions; Chrome/Edge require separate profiles. **Source type:** upstream documentation.
- [Anode SECURITY](https://github.com/skulitom/Anode/blob/main/docs/SECURITY.md): child session runs with the user's account, not as an isolated security principal; browser profile data may survive seat restarts. **Source type:** upstream documentation.
- [Anode ARCHITECTURE](https://github.com/skulitom/Anode/blob/main/docs/ARCHITECTURE.md): implementation relies on Windows child-session facilities rather than a full guest Windows VM; Windows may reuse credentials but can require native authentication. **Source type:** upstream documentation.
- [Anode COMPARISON](https://github.com/skulitom/Anode/blob/main/docs/COMPARISON.md): intended difference from tools operating in the foreground; eligibility by Windows edition and the one-seat tradeoff. **Source type:** upstream-maintainer comparison.

**Claim boundaries:** “No VM required” does **not** mean “zero overhead” or “sandbox”. “Can persist browser authentication” does **not** mean “shares desktop browser profile” or “never has to sign in again”. “One Anode seat” does **not** mean “only one application in the seat”. No CPU/RAM, concurrent-GUI or sign-in reliability benchmark is claimed by this research repo.
