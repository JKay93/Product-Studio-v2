# ZeroKM web foundation

## Goal and acceptance

Build a basic local web and backend foundation for ZeroKM. The user has deferred visual review of the existing stadium preview. Use the private ZeroKM development branch based on the stadium candidate, keep changes inside `projects/zerokm/`, and keep the entry page functional and simple. Establish immutable/versioned season and course data, server-owned practice sessions, validated completion, and local persistence. Verify start-to-finish through HTTP, persistence across a restart, invalid submissions, repeat submission, and the existing stadium build. Separate simulated results from standings. Hosting, managed database/account provisioning, real camera/scoring and visual approval are future scope.

## Tasks

- ZKF-01 Orchestrator: verify base and isolated workspace. In progress.
- ZKF-02 Builder: implement and run focused checks. Pending.
- ZKF-03 Reviewer: independent inspection and verification. Pending.
- ZKF-04 Orchestrator: record evidence and deliver reviewed branch. Pending.

## Decision and handoff

Use TypeScript on Node 24 and local SQLite for development, with a storage boundary for a future managed backend. Use the existing dependency-light standalone simulator as a secondary route. Resume with the builder and keep current preview branch ancestry intact. Physical mobile inspection is deferred with visual review.
