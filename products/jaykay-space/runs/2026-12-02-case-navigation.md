# Case study navigation

Complete on portfolio/main ca101a6. Shared sticky studio link and accessible close control in both portfolio case views. Direct close uses Selected work. Overlay close reverses project transition (NavDeck panels retract to strip), restores scroll and focus, supports reduced motion. Desktop/mobile browser checks passed for direct and overlay paths, studio links, quick Back/Forward, Escape and reload. Independent review passed; Astro check, six tests and build passed. Builder /root/folded_ending and reviewer /root/folded_ending_qa.

In 0f282ae the sticky navbar gained a soft shadow in place of its border, verified on desktop and mobile.

2b9fb94 makes the sticky navbar transparent and applies a light halo to the controls. Scrolled NavDeck at 390px and 1280px, confirmed the full-width bar stays clear. Builder checks, build, six tests and independent source review passed.
