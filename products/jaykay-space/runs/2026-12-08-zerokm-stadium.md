# ZeroKM stadium prototype

## Goal and acceptance

Start the standalone ZeroKM map in `JKay93/jaykay-space`, scoped to `projects/zerokm/`. Match the approved flat isometric graphite and amber direction. Draw eight stations and a finish stripe on the home straight. Keep the oval continuous and omit seating and exterior architecture. Provide a responsive, interactive simulation demonstrating running, station entry, station exit and the finish, with accessible controls. Verify an interactive desktop layout and a phone-size layout, browser behaviour and a separate review before acceptance. Real-time pose detection, leaderboard, seasons and launch are outside this first slice.

## Tasks

- ZK-01 Orchestrator: confirm project boundaries, choose renderer and open run. Desktop terminal rejects the Windows sandbox configuration before starting a process. Use the verified private GitHub repository and a private candidate or preview when available.
- ZK-02 Builder: implement and run focused checks. Pending.
- ZK-03 Reviewer: independently review candidate and check evidence. Pending.
- ZK-04 Orchestrator: record evidence and delivery state. Pending.

## Decisions and open work

Use TypeScript and Canvas with projected 3D route coordinates. Simulated input is for map review. Keep app-local styles and code, produce no listing in the Playground directory. New questions and test evidence pending. Next action is Builder dispatch.

## Checkpoint

Private prototype branch: `JKay93/jaykay-space` `codex/zerokm-stadium`. Initial candidate `5a301a4c1df20c9f3d308137a95eda98c21eb61e` includes a standalone HTML preview, TypeScript route geometry, Canvas renderer, template, and tests. The model and embedded script completed all eight station transitions and crossed the finish stripe in simulated 840 × 440 and 350 × 300 viewports. Initial independent review reproduced behavior using test doubles. Visual polish and a floating-point test tolerance correction are in progress. The terminal and in-app browser fail to launch because the Windows workspace permission profile contains incompatible Linux paths. Real browser/device coverage remains outstanding.

| Role | Dispatch | Requested route | Routing blob | Actual activation |
| --- | --- | --- | --- | --- |
| Builder | `/root/stadium_builder` | GPT-6.1 Sol low, isolated | `77d3fc3b200a99e66f1b17bebd1dd67d2889f354` | Unknown |
| Independent reviewer | `/root/stadium_review` | GPT-6.1 Sol medium, isolated | `77d3fc3b200a99e66f1b17bebd1dd67d2889f354` | Unknown |
