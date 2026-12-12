<!-- studio {"id":"jaykay-space:run:2026-12-13-zerokm-pace","scope":"jaykay-space","type":"run","status":"active","links":[{"relation":"requires","target":"jaykay-space:rule:project-work"}]} -->
# ZeroKM jogging pace · 13 December 2026

## Goal and acceptance criteria

Jing Kang approved separating evidence of jogging from evidence of speed after the [revision 21](2026-12-13-zerokm-startup.md) guided run. Keep standalone Camera Lab startup. Prevent weak or old evidence from accelerating the dot while preserving sustained jogging, responsiveness to real pace changes and timely stops. Keep raw cadence and cycles separate, local processing, paused catch-up, stations and stadium unchanged.

- J22.1 · Builder. Update standalone display speed and focused tests, including weak evidence and speed changes. Keep the report clear about the source of pace.
- J22.2 · Orchestrator. Replay the existing reports, controlled cases and recordings against `f351c66`. Check movement intervals, late acceleration, responsiveness and raw metrics. No new capture requested.
- J22.3 · Independent reviewer. Check the candidate against the criteria and regressions.
- J22.4 · Orchestrator. Check the build and preview, then deliver accepted files to the verified private branch. No deployment.

The user requested GPT-6.2 Sol high for both existing agents. Routing SHA-256 `737E1E9BD37C54C82639D5D708B4AE2DB0D83C0C4E44ED97AFC97D98B0AF9637`. Actual activation, usage and cost are unknown.

## Status

The live dot accelerated toward an old speed during weak motion. Implementation and replay next. No open scope questions. Physical calibration and race integration remain separate.
