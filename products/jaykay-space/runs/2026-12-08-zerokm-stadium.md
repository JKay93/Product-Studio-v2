# ZeroKM stadium prototype

## Goal and acceptance

Start the standalone ZeroKM course map in `JKay93/jaykay-space` under `projects/zerokm/`. Use a flat graphite and amber isometric course inspired by the National Stadium's athletics track, with eight numbered stations and a finish stripe across the home straight. Keep the oval continuous and omit seating, roof, and exterior terrain. Provide a responsive simulation showing moving laps, station entry and exit, and the finish. Verify desktop and phone views, browser behavior, and an independent review before acceptance.

## Outcomes and evidence

- ZK-01 Setup complete. The application stays in `projects/zerokm/`; the website, other apps and the Playground directory have no candidate changes.
- ZK-02 Implementation complete on private branch `codex/zerokm-stadium` at verified head `8b15e46d42dca529ff4133586edc3f410511ae4d`. `projects/zerokm/index.html` is a self-contained preview. The TypeScript model owns the 3D coordinates and race state; the Canvas 2D renderer projects them to the flat isometric view.
- ZK-03 Independent review partial. The final standalone HTML matches the source, checked behavior visits 01–08 in order, station arrival pauses, the runner finishes across the home-straight stripe only after 08, and play/pause, step, reset, keyboard and reduced-motion states pass with test doubles. Orchestrator verified rendering and geometry at 840 × 440 and 350 × 300 simulated canvas sizes; the software renderer is not browser evidence. [GitHub Check run](https://github.com/JKay93/jaykay-space/actions/runs/48029304484) passed the root check and build.
- ZK-04 Candidate available on the private branch. Formal acceptance and merge are pending real browser checks. No production publication.

## Decisions and open work

The first implementation consumes simulated movement. Camera, exercise detection, seasons and leaderboard belong to later increments. No open design question is needed for this checkpoint. Windows terminal and in-app browser startup are blocked by incompatible non-Windows permission paths in the current host profile. On resumption, open the same standalone HTML in real desktop and phone browsers and exercise layout, controls, keyboard/touch, and motion. Reconcile the branch and refresh the same review checkpoint before accepting or merging.

| Role | Dispatch | Requested route | Routing blob | Actual activation |
| --- | --- | --- | --- | --- |
| Builder | `/root/stadium_builder` | GPT-6.1 Sol low, isolated | `77d3fc3b200a99e66f1b17bebd1dd67d2889f354` | Unknown |
| Independent reviewer | `/root/stadium_review` | GPT-6.1 Sol medium, isolated | `77d3fc3b200a99e66f1b17bebd1dd67d2889f354` | Unknown |
