# Community research & contribution guide

## Purpose

This repository is a **public research and reference-architecture project**, not a completed computer-use product. The goal is to make Windows background computer use more practical: preserve the human desktop, keep agent actions observable, and share independently reproducible solutions.

## Research topics where help is welcome

1. **GUI engine integration:** route screenshot, click and keyboard to Anode's seat (verify Windows session IDs); no silent fallback to the main desktop.
2. **Live observability:** viewer, structured action/event log, task status and on-demand low-overhead image capture.
3. **Multi-agent coordination:** exclusive GUI leases, queued tasks, pause/takeover/handoff, recovery when an action's outcome is unknown.
4. **Single-instance application behavior:** document which applications cannot be opened in both desktops, plus practical workarounds and limitations.
5. **Persistence and sign-in:** distinguish native Windows credentials prompts from browser session persistence; do **not** upload credentials or session tokens.
6. **Real benchmarks:** report CPU/RAM/latency/FPS with hardware, OS edition/build, Anode version, exact workload, and reproduction steps.
7. **Alternative execution backends:** explore independent GUI sessions/VMs/remote machines without overstating Anode's one-seat capacity.

## How to contribute

- **Issues:** define the problem, tested Windows version/edition and Anode version, precise reproduction steps, expected vs actual behavior, and relevant sanitized logs or screenshots.
- **Pull requests:** describe architecture changes, test coverage, migration considerations and known limitations. Include diagrams or reproducible minimal examples when possible.
- **Research notes:** distinguish **upstream documented**, **upstream developer tested**, **reproduced locally**, and **proposal / hypothesis**. A design sketch is not evidence that an integration works.
- **Security:** never post passwords, access tokens, cookies, personal data, full desktop screenshots with confidential information or private filesystem paths.

## What success looks like

A minimal demonstration should show one AI GUI task working in Anode while the human uses the main desktop; all inputs and screenshots are routed to the correct session, live monitoring does not steal focus, actions are auditable, and failure does not cause the agent to start acting on the primary desktop.

**Important:** one Anode seat can contain **multiple applications**, but does not support multiple independent simultaneous GUI operators. Contributions that improve queuing and takeover are valuable even without multi-seat support.

Upstream source: https://github.com/skulitom/Anode
