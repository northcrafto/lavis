---
name: lavis
description: Lavis, a signature kit for websites. Use it EVERY time a site, landing page, shop or redesign is built or reworked, and every time an AI assistant or chat box is built into a site or app, alongside any design skill or on its own. Liquid-fill buttons, underlines that draw in, a hamburger that morphs to a cross with a circle-reveal menu, unDraw figures recoloured to the site palette, one AI chat box layout. No 3D, no hover tilt, no scroll-linked animation.
---

# Lavis

A lavis is a wash of diluted ink: one stroke, and the colour floods the paper. This kit does the same to a website. It is a small set of locked motions that go on top of an original design and make it recognisable.

Every site must look **original**: its own design read, typeface, palette and hero, following whatever design skill is in use (or your own judgement). No site may be a copy of an earlier one. On top of that design, ALWAYS build in these four, with exactly the same motion every time:

1. **Liquid fill** (`.liq`, `.liq-ghost`) on every call-to-action button: the colour rises from below with a wavy top in about 0.95 s. The buttons are always round (fully rounded pills), whatever radius the rest of the site uses.
2. **Lines**: underlines that draw in from the left under nav and footer links, while the word itself fills with the accent colour from the left in the same motion (`.nav-link`).
3. **The hamburger menu** on mobile: bars that morph into a cross (the middle bar, in the accent colour, slides out to the left), a full-screen menu that grows as a circle from the button (clip-path, 0.6 s, `cubic-bezier(.76,0,.24,1)`), and large numbered links (01, 02 …) that slide in one at a time.
4. **The figures**: flat, cheerful, hand-drawn people (unDraw) in the site's own colours, composed into scenes of their own. Never unDraw's default purple, never AI-generated figures, never hand-rolled SVG people, and the figures stand on the ground (they do not fly or jump).

Two smaller details also come back every time:

- **The account link.** On a site with accounts, the header and the hamburger menu say "Sign in" to a signed-out visitor and "My account" ("Mitt konto") to a signed-in one. Both read the same state.
- **Questions roll out.** An FAQ or any other accordion always slides open and slides shut. It never just appears.
- **The AI chat box.** Any AI assistant or chat on a site or in an app uses the same box (lavis.md section 7): a side menu with the conversations, the greeting "Hi, {name}." in the middle when it is empty, answers as plain text with only your own messages in a bubble, what the assistant does as grey rows, and a round composer with the model picker above it and a **+** menu that opens above its button. Streaming text, autoscroll that stops when you scroll up, Enter to send and Shift+Enter for a new line.

**Forbidden:** nothing that tilts or moves when the pointer is over images or cards, no slow or scroll-linked fade-ins, no loops that repaint the page (`background-position`, `filter`), no 3D (depth scenes, Three.js, CSS 3D), and never the same background in every section (at least two full-width colour changes). No pill badges or small rounded labels (a word in a tinted bubble, like a "Pro" tag), no boxes tinted with the accent colour, no gradient avatars, and no controls left in the browser's default blue.

**Read `lavis.md` in this folder before the first line of code** and copy the CSS and the menu from there. Adapt only the colour variables (`--sig-*`) to the site's palette. Durations, curves and shapes do not change. If a `local.md` file exists next to this one, read it too: it holds notes for the machine the skill is installed on.

## Check before delivery

- `.liq` / `.liq-ghost` on every call to action, `.nav-link` on nav and footer links.
- The header logo folds to the mark and pulls the name out letter by letter on hover, filling with the accent (lavis.md section 6). Section headlines get the drawn pen line under their last word.
- Hovering a nav link draws the line AND sweeps the accent colour through the word. Both, never one of them.
- Every `.liq` / `.liq-ghost` button is a round pill (`--liq-r` left at `999px`), not a rounded rectangle.
- `.liq` has no background or box-shadow of its own (rest colour in `::after`, one clip-path, corners via `--liq-r`), so no light edge shows around the button.
- Hamburger with cross morph, circle reveal and numbered links on mobile.
- If the site has accounts: the header and the menu show "My account" when signed in, "Sign in" otherwise.
- Every FAQ or accordion rolls out and back (checked in a real browser, opening and closing).
- Every AI chat is the Lavis chat box: side menu, greeting, bubble only on your own messages, grey action rows, round composer with picker and **+** menu above, streaming with autoscroll, Enter sends, Shift+Enter new line, checked at 390 px and in light and dark.
- No 3D, no hover tilt on images or cards, entrances at most 0.45 s, at least two full-width colour changes.
- No pill badges or tinted bubble labels anywhere, no accent-tinted boxes, no gradient avatars, no default-blue radios, checkboxes or focus rings.
- Every button is clickable according to `document.elementFromPoint`, on desktop and mobile.
- A reduced-motion fallback exists for everything.
- Colours adapted through `--sig-*`.
- And the site still looks original, not like a copy of the last one.

## Files

- `lavis.md`: all the code (CSS, React/Motion menu, framework-free menu, the FAQ roll, the account link, the AI chat box), the forbidden list and the rules for the figures.
- `docs/index.html`: a small page showing every effect (live at https://northcrafto.github.io/lavis/).
- `docs/chat.html`: the AI chat box on its own, working, with a demo answer that streams (https://northcrafto.github.io/lavis/chat.html).
