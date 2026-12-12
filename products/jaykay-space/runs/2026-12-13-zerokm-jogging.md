<!-- studio {"id":"jaykay-space:run:2026-12-13-zerokm-jogging","scope":"jaykay-space","type":"run","status":"active","links":[{"relation":"requires","target":"jaykay-space:rule:project-work"}]} -->
# ZeroKM Camera Lab jogging · 13 December 2026

## Goal and checks

Jing Kang approved addressing the standalone dot dropout in the two revision 19 tests. The first shows a stop during continuing cadence, while the second shows quiet legs at the end. The exact transition time is unknown. Preserve independent cadence, observed cycles, station modes, privacy and paused startup distance. Keep the work in the lab.

- J20.1 · Builder. Prevent a short timing mismatch from unnecessarily clearing an established jog. Expose stop reasons in the bounded report and cover the changes with regression tests.
- J20.2 · Orchestrator. Compare both reconstructed reports across animation phases and delivery delays, the supplied video and public fixtures against revision 19. Require progress in the first reconstruction, no restart in the quiet tail, and prompt stops with planted feet or stale input.
- J20.3 · Independent QA. Check the candidate and regressions, including clock expiry and privacy, before acceptance.
- J20.4 · Orchestrator. Verify the build, preview and private branch delivery. No production release.

Routing file SHA-256 `737E1E9BD37C54C82639D5D708B4AE2DB0D83C0C4E44ED97AFC97D98B0AF9637`. User requested GPT-6.2 Sol high for both roles. Actual activation, usage and cost unknown.

## Status

Started from [revision 19](2026-12-12-zerokm-jogging.md) on the private development branch at `d5005ac`. Next check the correction against the recorded cases. No unresolved scope questions. High knees remain separate.
