<!-- studio {"id":"jaykay-space:rule:project-work","scope":"jaykay-space","type":"rule","status":"approved","links":[{"relation":"requires","target":"studio:rule:standing-orders"},{"relation":"requires","target":"studio:rule:run-records"}]} -->
# Working on Jaykay.space

## Start in the right place

Use the shared Product Studio workflow, role routing and independent review. Read the website checkout’s AGENTS.md and follow the matching entry in [the handoff directory](CURRENT_RUN.md). Give the Builder and reviewer the same working scope. Keep one current link per active app, one for the main space and one for the portfolio. When resuming an app, read its linked run and reconcile it with its files and Git state. Update only the relevant entries; preserve other chats’ handoffs when merging concurrent changes.

## Boundaries and design

- Playground apps live in `projects/<slug>/` in the website repository. An app owns its code, assets, styles and project dependencies. Establish its typography, colour, layout and motion for its audience; keep approved choices in the app’s design notes. Studio visual defaults apply to the main space. Reusing its branding inside an app is Jing Kang’s choice.
- The main space owns the home page, About, navigation, shared studio styles and Playground directory. Building an app does not include listing it. Change the directory or other shared files when Jing Kang asks. If a shared change is genuinely necessary, identify it and continue independent work.
- Portfolio pages, case studies, animations and personal contact links are a separate scope. Edit them only for an explicit portfolio request. Access to the shared checkout does not grant additional task scope.
- Discussion and standalone mockups stay in that form until implementation is requested. Approval of a mockup settles its design within the requested scope.

## Sign-off and delivery

“Looks good, let’s move on” or “now let’s do this” clears the preceding finished item when Jing Kang moves to the next task. An explicit rejection, outstanding requested fix, or pause keeps that item open. A revisit is a new change to the accepted version. Avoid a second sign-off request.

At that checkpoint, update the affected current instructions, decision or design notes and handoff in the same change cycle. Replace obsolete guidance at its source; preserve historical decisions in dated runs or Git history. Run the applicable checks, including the user-visible behaviour or preview route that changed, and get independent review. Commit only the cleared work and push it to its verified repository before taking up the next item. Verify the remote revision and record it in the handoff. If delivery fails, record the blocker and report the actual state. A push to GitHub does not authorise a production deployment.
