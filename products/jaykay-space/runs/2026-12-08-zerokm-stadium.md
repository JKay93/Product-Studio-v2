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
