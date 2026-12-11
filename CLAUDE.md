# Design

The website has its own look, described in `DESIGN.md`: notebook paper whose dots turn into a code editor with plain sentences in it, no code. Read it, and `PRODUCT.md`, before any UI work.

- Colours, spacing and type live in `src/styles/site.css`. Use its variables; don't hard-code colours or add a second font.
- `design-system/` is Solotvj's product design system. This site no longer uses it. Treat it as read-only.
- The site states information and does not sell: no slogans, pitches or repeated calls to action.
- Copy: write as "we", address "you" (voseo in Spanish); sentence case; no emoji, no exclamation marks, no hype words.
- Legal pages (`src/pages/*.md`, `/baja`): Meta uses them. Keep their addresses, and don't change their text unless asked.
- `/precios` must stay: the terms refer to it.
- No horizontal scrolling at 320px. Motion stops under `prefers-reduced-motion`.

When a step does not need my input, keep going, and put status notes in the same message as your next action. Stop and ask only when you cannot continue without me, or before anything that cannot be undone, such as deleting files, overwriting other people's work or changing anything outside this folder.