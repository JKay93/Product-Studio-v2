<!-- studio {"id":"jaykay-space:run:2026-12-09-code-organisation","scope":"jaykay-space","type":"document","status":"draft"} -->
# Website code organisation review

Reviewed the Astro site and both local Playground apps. Organised the portfolio by feature under src/components/portfolio, extracted selected-work and case-opening styles and interactions, and consolidated five-panel transition timings. The root TypeScript configuration checks the site, while each app owns its checks. Updated README and AGENTS guidance. Split Match Corner’s 868-line stylesheet into seven ordered modules with identical expanded rules. ZeroKM retained its standalone build outputs and vendored renderer. Its authored landing JS and CSS remain densely formatted.

Site check passed without diagnostics, six tests passed, and the static build omitted preview routes. ZeroKM passed its build, simulator checks and HTTP/SQLite tests. Match Corner passed model checks and desktop/mobile file-based browser interactions. Portfolio browser checks passed at 1440 and 390 pixels with both motion preferences for both cases, including case URLs, closing, Back, restored scroll/focus and noindex.

Website candidate is in the local jaykay.space checkout based on ce83aa1. Awaiting Jing Kang’s sign-off for website delivery. Both Playground app trees were untracked on local main before this review; preserve their separate delivery scope. Do not commit either entire app into main with the website refactor.

Builder roles portfolio_structure and match_styles requested gpt-6.1-sol/low. Independent reviewer structure_review requested gpt-6.1-sol/medium. Isolated context for each. Actual backend activation unverified. No open product decision.
