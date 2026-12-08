# ZeroKM web foundation

## Goal and scope

Set up a basic local ZeroKM web and backend foundation in `projects/zerokm/` in the private Jaykay repository. The user deferred stadium visual review. Preserve the separately runnable stadium demo and add a functional practice page, versioned course/season data, validated practice runs and local persistence.

## Outcomes and evidence

- ZKF-01: materialized byte-verified stadium source from `8b15e46d42dca529ff4133586edc3f410511ae4d` into the approved local ZeroKM directory. Existing instructions were retained and updated for the current scope.
- ZKF-02: local Node.js 24 and TypeScript app with local SQLite, minimal landing page, practice API, app-local package scripts and lockfile. New practice runs pin a Singapore-month season, course, stadium, and ordered running/station fixtures. The storage interface accepts synchronous or asynchronous adapters. The existing stadium is served separately at `/stadium`.
- ZKF-03: independent review passed. App build, strict TypeScript, simulator checks and HTTP integration tests passed. Exercised real HTTP validation, season rollover, same-key retries, concurrent duplicate submissions/finish, and SQLite reopen. Also checked `/`, `/stadium`, and `/api/course` against packaged output over real HTTP. Local root checks/build passed, as did [Jaykay GitHub checks](https://github.com/JKay93/jaykay-space/actions/runs/48037109571).
- ZKF-04: delivered exclusively `projects/zerokm/` to [private branch `codex/zerokm-foundation`](https://github.com/JKay93/jaykay-space/tree/codex/zerokm-foundation/projects/zerokm) at verified revision `cb32c778dd7bfacb3fa1506c0ff7c3cc286d75e0`. Main and production are outside this delivery.

## Decisions and follow-up

Use local SQLite to develop the API without hosted provisioning. Courses, legs and station units in this version are sample data and results are practice-only. No exercise selection, camera tracking or competitive data model was approved. When the user resumes visual review, use the `/stadium` route and the [stadium prototype handoff](2026-12-08-zerokm-stadium.md) for its remaining real-device/browser checks. The web foundation request is complete. No unresolved question blocks use of the local practice app.

| Role | Dispatch | Requested route | Routing blob | Actual activation |
| --- | --- | --- | --- | --- |
| Builder | `/root/stadium_builder` follow-up | GPT-6.1 Sol low, isolated | `77d3fc3b200a99e66f1b17bebd1dd67d2889f354` | Unknown |
| Independent reviewer | `/root/stadium_review` follow-up | GPT-6.1 Sol medium, isolated | `77d3fc3b200a99e66f1b17bebd1dd67d2889f354` | Unknown |
