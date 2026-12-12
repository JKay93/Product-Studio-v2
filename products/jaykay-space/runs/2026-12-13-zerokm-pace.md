<!-- studio {"id":"jaykay-space:run:2026-12-13-zerokm-pace","scope":"jaykay-space","type":"run","status":"active","links":[{"relation":"requires","target":"jaykay-space:rule:project-work"}]} -->
# ZeroKM jogging pace · 13 December 2026

## Goal and acceptance criteria

Jing Kang approved separating evidence of jogging from evidence of speed after the [revision 21](2026-12-13-zerokm-startup.md) guided run. Keep standalone Camera Lab startup. Prevent weak or old evidence from accelerating the dot while preserving sustained jogging, responsiveness to real pace changes and timely stops. Keep raw cadence and cycles separate, local processing, paused catch-up, stations and stadium unchanged.

- J22.1 · Builder. Update standalone display speed and focused tests, including weak evidence and speed changes. Keep the report clear about the source of pace.
- J22.2 · Orchestrator. Replay the existing reports, controlled cases and recordings against `f351c66`. Check movement intervals, late acceleration, responsiveness and raw metrics. No new capture requested.
- J22.3 · Independent reviewer. Check the candidate against the criteria and regressions.
- J22.4 · Orchestrator. Check the build and preview, then deliver accepted files to the verified private branch. No deployment.

The user requested GPT-6.2 Sol high for both existing agents. Routing SHA-256 `737E1E9BD37C54C82639D5D708B4AE2DB0D83C0C4E44ED97AFC97D98B0AF9637`. Actual activation, usage and cost are unknown.

## Checkpoint

- J22.1 · `/root/jog_state_builder` separated display speed updates from evidence that keeps jogging active. The first candidate requires repeated leg timing and holds speed between updates.
- J22.2 · In paired checks on the first candidate, the latest guide reconstruction went from nine speed increases after the cue to zero. In 24 controlled freezes with recorded upper-body motion, 16 became faster on revision 21 and zero became faster on the candidate. All 64 public runs kept their start, movement and stop results. One 15 fps sampling of the original home video exposed a pause of about 640 ms in the final jog on both versions. This differs from earlier uninterrupted samples.
- J22.3 · `/root/jog_state_qa` found a sustained slowdown that left the displayed pace high at some frame rates. Builder is checking fresh timing for lower speed without weakening acceleration checks.
- J22.4 · Final review, regression, preview and delivery pending. No open product decision.
