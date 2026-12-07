# Lavis: the kit

Every site gets its **own, original design**: its own typeface, palette, layout and hero. Four things come back **every time**, because they are the signature:

1. **Liquid fill** on buttons (`.liq`): colour rises from below with a wavy top, in about one second.
2. **Drawn lines**: underlines that draw in from the left under links, while the word itself fills with the accent colour from the left (`.nav-link`).
3. **The hamburger menu**: three bars morph into a cross, a full-screen menu grows as a circle out of the button, and numbered links slide in one at a time.
4. **The figures**: flat, cheerful hand-drawn people from unDraw, recoloured to the site palette and composed into scenes of their own (section 5).

The motion (durations, curves, shapes) is locked. Only the **colours** adapt to the site, through CSS variables. Never swap in a faster fill, a circular blob, or a slide-out drawer in place of the circle.

---

## 1. CSS (paste into globals.css / your main stylesheet)

Set the variables to the site's own colours. Copy the rest verbatim.

```css
:root {
  --sig-accent: #e8622c;    /* the site's accent: underlines, the middle bar of the hamburger */
  --sig-btn: #ffffff;       /* button at rest */
  --sig-btn-ink: #16161a;   /* text at rest */
  --sig-fill-top: #2b2b30;  /* the liquid, top */
  --sig-fill-bottom: #121214; /* the liquid, bottom (text turns --sig-btn when filled) */
}

/* Liquid fill: the button fills from below with a wavy top.
   IMPORTANT: the button itself has NO background and no box-shadow. The rest colour and the edge ring live in
   ::after (bottom layer), the liquid in ::before, and the whole button is clipped with ONE clip-path. With the rest
   colour on the button itself it leaked out as a thin light line around the rounded edge under GPU rendering
   (Chromium; it does not show in headless screenshots). Set the corner radius with --liq-r, never border-radius
   directly. Never put background or box-shadow on .liq.
   The buttons are always round: leave --liq-r at 999px. */
.liq {
  --liq-r: 999px;
  position: relative; isolation: isolate; overflow: hidden; border: 0;
  border-radius: var(--liq-r); clip-path: inset(0 round var(--liq-r));
  background: transparent; color: var(--sig-btn-ink);
  transition: color .6s ease, transform .2s ease;
}
.liq::after {               /* rest colour + edge ring */
  content: ""; position: absolute; inset: 0; z-index: -2; pointer-events: none; border-radius: inherit;
  background: var(--sig-btn);
  box-shadow: inset 0 0 0 1.5px color-mix(in srgb, var(--sig-btn-ink) 20%, transparent);
  transition: opacity 0s;    /* back at once when the pointer leaves */
}
.liq::before {              /* the liquid */
  content: ""; position: absolute; z-index: -1; left: -15%; width: 130%; bottom: -2px; height: 170%;
  transform: translateY(100%);
  background: linear-gradient(180deg, var(--sig-fill-top) 0%, var(--sig-fill-bottom) 100%);
  border-radius: 46% 46% 0 0;
  transition: transform .95s cubic-bezier(.2,.75,.25,1);
  pointer-events: none;
}
.liq:hover, .liq:focus-visible { color: var(--sig-btn); }
.liq:hover::before, .liq:focus-visible::before { transform: translateY(0); }
/* Once the liquid reaches the top the rest colour is removed, so it cannot show at the edge */
.liq:hover::after, .liq:focus-visible::after { opacity: 0; transition: opacity 0s .95s; }
.liq:active { transform: translateY(1px); }
.liq:focus-visible { outline: 2px solid var(--sig-accent); outline-offset: 3px; }

/* Outline button that fills with the accent (secondary buttons). Same layering: the ring lives in ::after. */
.liq-ghost {
  --liq-r: 999px;
  position: relative; isolation: isolate; overflow: hidden; border: 0;
  border-radius: var(--liq-r); clip-path: inset(0 round var(--liq-r));
  background: transparent; color: inherit;
  transition: color .6s ease, transform .2s ease;
}
.liq-ghost::after {
  content: ""; position: absolute; inset: 0; z-index: -2; pointer-events: none; border-radius: inherit;
  box-shadow: inset 0 0 0 1px color-mix(in srgb, currentColor 18%, transparent);
  transition: opacity 0s;
}
.liq-ghost::before {
  content: ""; position: absolute; z-index: -1; left: -15%; width: 130%; bottom: -2px; height: 170%;
  transform: translateY(100%); background: var(--sig-accent); border-radius: 46% 46% 0 0;
  transition: transform .95s cubic-bezier(.2,.75,.25,1); pointer-events: none;
}
.liq-ghost:hover, .liq-ghost:focus-visible { color: var(--sig-btn); }
.liq-ghost:hover::before, .liq-ghost:focus-visible::before { transform: translateY(0); }
.liq-ghost:hover::after, .liq-ghost:focus-visible::after { opacity: 0; transition: opacity 0s .95s; }
.liq-ghost:active { transform: translateY(1px); }
.liq-ghost:focus-visible { outline: 2px solid var(--sig-accent); outline-offset: 3px; }

/* Underline drawn in from the left (nav, footer, "view all" links) */
.nav-link { position: relative; }
.nav-link::after {
  content: ""; position: absolute; left: 0; right: 0; bottom: -5px; height: 2px; border-radius: 2px;
  background: var(--sig-accent); transform: scaleX(0); transform-origin: left center;
  transition: transform .3s cubic-bezier(.4,0,.2,1);
}
.nav-link:hover::after, .nav-link:focus-visible::after, .nav-link[aria-current="page"]::after { transform: scaleX(1); }

/* The word itself fills with the accent colour from the left, in step with the line */
.nav-link {
  background-image: linear-gradient(var(--sig-accent), var(--sig-accent)), linear-gradient(currentColor, currentColor);
  background-repeat: no-repeat; background-size: 0% 100%, 100% 100%;
  -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;
  transition: background-size .45s cubic-bezier(.4,0,.2,1);
}
.nav-link:hover, .nav-link:focus-visible { background-size: 100% 100%, 100% 100%; }
@media (forced-colors: active) { .nav-link { background: none; -webkit-text-fill-color: currentColor; } }

@media (prefers-reduced-motion: reduce) {
  .liq::before, .liq-ghost::before { border-radius: 0; bottom: 0; height: 100%; transition: transform .2s ease; }
  .liq:hover::after, .liq:focus-visible::after, .liq-ghost:hover::after, .liq-ghost:focus-visible::after { transition: opacity 0s .2s; }
  .nav-link, .nav-link::after { transition: none; }
}
```

**Where the effects go:**
- `.liq` on every primary call to action (Buy, Book, Send, Download, Play). `.liq-ghost` on secondary buttons. Never both variants for the same intent.
- `.nav-link` on every text link in the header and the footer.
- **The colour sweep belongs to the line.** On hover and keyboard focus the link text fills with `--sig-accent` from left to right in 0.45 s while the line draws in under it. It is one motion, so never ship the line without the sweep or the sweep without the line. The text is painted with two stacked backgrounds clipped to the letters, so do not set `color: transparent` or a `background` of your own on a `.nav-link`, and check that the accent is readable on the surface the link stands on (pick a lighter accent for links on dark surfaces by setting `--sig-accent` on that section).
- On dark sites: a light or accent-coloured button that fills dark, or a dark `--sig-btn` with a light liquid. Check contrast in both states.
- **The buttons are round.** `.liq` and `.liq-ghost` are always fully rounded pills (`--liq-r: 999px`), on every site, whatever radius the rest of the design uses for cards and fields. Do not lower `--liq-r` to match the boxes. The round button is part of the signature, like the wave on top of the liquid.

---

## 2. The hamburger menu: React / Next (Motion)

Shown below `md`. The menu sits **outside** `<header>`, because `backdrop-filter` on the header would otherwise make `position: fixed` relative to the header. The header (logo and cross) has a higher z-index than the menu, so both stay visible on top of it.

```tsx
"use client";
import Link from "next/link";
import { useEffect, useState } from "react";
import { AnimatePresence, motion, useReducedMotion } from "motion/react";

const LINKS = [
  { href: "/#services", label: "Services" },
  { href: "/#pricing", label: "Pricing" },
  { href: "/about", label: "About" },
  { href: "/contact", label: "Contact" },
];
// Centre of the circle = centre of the hamburger button (right edge minus ~42px, half the header height)
const ORIGIN = "calc(100% - 42px) 34px";

export function Nav() {
  const [open, setOpen] = useState(false);
  const reduce = useReducedMotion();

  useEffect(() => {
    document.body.style.overflow = open ? "hidden" : "";
    return () => { document.body.style.overflow = ""; };
  }, [open]);
  useEffect(() => {
    const h = (e: KeyboardEvent) => e.key === "Escape" && setOpen(false);
    window.addEventListener("keydown", h);
    return () => window.removeEventListener("keydown", h);
  }, []);

  return (
    <>
      <header className="sticky top-0 z-40 border-b border-line bg-bg/85 backdrop-blur-md">
        <nav className="mx-auto flex h-[68px] max-w-[1280px] items-center justify-between px-5 md:px-8">
          <Link href="/" className="relative z-50" onClick={() => setOpen(false)}>{/* logo */}</Link>
          <ul className="hidden items-center gap-8 md:flex">
            {LINKS.map((l) => (
              <li key={l.href}><a href={l.href} className="nav-link text-[15px] font-medium">{l.label}</a></li>
            ))}
          </ul>
          <a href="/#book" className="liq hidden h-11 items-center rounded-full px-5 text-[15px] font-semibold md:inline-flex">Book</a>

          {/* Three bars morph into a cross; the middle bar, in the accent colour, slides out to the left */}
          <button
            onClick={() => setOpen(!open)}
            aria-expanded={open}
            aria-label={open ? "Close menu" : "Menu"}
            className="relative z-50 -mr-2 flex h-11 w-11 items-center justify-center md:hidden"
          >
            <span className="relative block h-[16px] w-[24px]">
              <span className={`absolute left-0 h-[2.5px] w-full rounded-full bg-current transition-all duration-[450ms] [transition-timing-function:cubic-bezier(.6,.05,.2,1)] ${open ? "top-[6.75px] rotate-45" : "top-0"}`} />
              <span className={`absolute left-0 top-[6.75px] h-[2.5px] w-full rounded-full bg-[var(--sig-accent)] transition-all duration-[350ms] ${open ? "-translate-x-8 scale-x-[.35] opacity-0" : ""}`} />
              <span className={`absolute left-0 h-[2.5px] w-full rounded-full bg-current transition-all duration-[450ms] [transition-timing-function:cubic-bezier(.6,.05,.2,1)] ${open ? "top-[6.75px] -rotate-45" : "top-[13.5px]"}`} />
            </span>
          </button>
        </nav>
      </header>

      <AnimatePresence>
        {open && (
          <motion.div
            key="menu"
            className="fixed inset-0 z-30 flex flex-col bg-bg md:hidden"
            initial={reduce ? { opacity: 0 } : { clipPath: `circle(0px at ${ORIGIN})` }}
            animate={reduce ? { opacity: 1 } : { clipPath: `circle(150% at ${ORIGIN})` }}
            exit={reduce ? { opacity: 0 } : { clipPath: `circle(0px at ${ORIGIN})` }}
            transition={{ duration: 0.6, ease: [0.76, 0, 0.24, 1] }}
          >
            {/* Optional: the site mark, large and faint, in the bottom corner */}
            <nav className="relative flex flex-1 flex-col justify-center px-8 pt-[68px]">
              <ul className="space-y-2">
                {LINKS.map((l, i) => (
                  <motion.li
                    key={l.href}
                    initial={reduce ? false : { opacity: 0, x: -28 }}
                    animate={{ opacity: 1, x: 0 }}
                    exit={reduce ? undefined : { opacity: 0, x: -16 }}
                    transition={{ duration: 0.5, delay: 0.18 + i * 0.07, ease: [0.16, 1, 0.3, 1] }}
                  >
                    <a href={l.href} onClick={() => setOpen(false)} className="group flex items-baseline gap-4 py-2 font-display text-[40px] font-bold leading-none tracking-tight">
                      <span className="text-base font-semibold tabular-nums text-[var(--sig-accent)]">0{i + 1}</span>
                      <span className="relative">
                        {l.label}
                        <span className="absolute -bottom-1 left-0 h-[3px] w-full origin-left scale-x-0 rounded-full bg-[var(--sig-accent)] transition-transform duration-300 group-hover:scale-x-100 group-active:scale-x-100" />
                      </span>
                    </a>
                  </motion.li>
                ))}
              </ul>
              <motion.div
                initial={reduce ? false : { opacity: 0, y: 20 }}
                animate={{ opacity: 1, y: 0 }}
                exit={reduce ? undefined : { opacity: 0 }}
                transition={{ duration: 0.5, delay: 0.18 + LINKS.length * 0.07, ease: [0.16, 1, 0.3, 1] }}
                className="mt-10"
              >
                <a href="/#book" onClick={() => setOpen(false)} className="liq inline-flex h-14 items-center rounded-full px-8 text-base font-semibold">Book</a>
              </motion.div>
            </nav>
          </motion.div>
        )}
      </AnimatePresence>
    </>
  );
}
```

## 3. The hamburger menu without a framework (static HTML, Shopify themes)

Same motion. The circle starts from the button's real position (`--cx`/`--cy` are computed on click).

```html
<button id="menu-btn" class="relative z-50 grid size-11 place-items-center md:hidden" aria-expanded="false" aria-controls="menu" aria-label="Menu">
  <span class="hb"><span></span><span></span><span></span></span>
</button>
<div id="menu" class="fixed inset-0 z-30 flex flex-col justify-center bg-[var(--bg)] px-8 md:hidden" aria-hidden="true">
  <ul class="space-y-2">
    <li class="m-item" style="--i:0"><a href="#services" class="flex items-baseline gap-4 py-2 text-[40px] font-bold leading-none"><span class="text-base text-[var(--sig-accent)]">01</span>Services</a></li>
    <li class="m-item" style="--i:1"><a href="#pricing" class="flex items-baseline gap-4 py-2 text-[40px] font-bold leading-none"><span class="text-base text-[var(--sig-accent)]">02</span>Pricing</a></li>
  </ul>
</div>
```

```css
.hb { position: relative; display: block; width: 24px; height: 16px; }
.hb span { position: absolute; left: 0; width: 100%; height: 2.5px; border-radius: 9px; background: currentColor;
  transition: top .45s cubic-bezier(.6,.05,.2,1), transform .45s cubic-bezier(.6,.05,.2,1), opacity .35s ease; }
.hb span:nth-child(1) { top: 0; }
.hb span:nth-child(2) { top: 6.75px; background: var(--sig-accent); }
.hb span:nth-child(3) { top: 13.5px; }
#menu-btn.open .hb span:nth-child(1) { top: 6.75px; transform: rotate(45deg); }
#menu-btn.open .hb span:nth-child(2) { opacity: 0; transform: translateX(-32px) scaleX(.35); }
#menu-btn.open .hb span:nth-child(3) { top: 6.75px; transform: rotate(-45deg); }

#menu { clip-path: circle(0px at var(--cx, calc(100% - 42px)) var(--cy, 34px)); visibility: hidden;
  transition: clip-path .6s cubic-bezier(.76,0,.24,1), visibility 0s linear .6s; }
#menu.open { clip-path: circle(150% at var(--cx, calc(100% - 42px)) var(--cy, 34px)); visibility: visible;
  transition: clip-path .6s cubic-bezier(.76,0,.24,1), visibility 0s; }
#menu .m-item { opacity: 0; transform: translateX(-28px); transition: opacity .3s ease, transform .3s ease; }
#menu.open .m-item { opacity: 1; transform: none;
  transition: opacity .5s ease calc(.18s + var(--i) * .07s), transform .6s cubic-bezier(.16,1,.3,1) calc(.18s + var(--i) * .07s); }
@media (prefers-reduced-motion: reduce) {
  #menu, #menu.open { clip-path: none; transition: opacity .2s; }
  #menu:not(.open) { opacity: 0; }
  #menu .m-item, #menu.open .m-item, .hb span { transition-duration: .15s; transition-delay: 0s; }
}
```

```js
const btn = document.getElementById('menu-btn'), menu = document.getElementById('menu');
const set = (open) => {
  const r = btn.getBoundingClientRect();
  menu.style.setProperty('--cx', `${r.left + r.width / 2}px`);
  menu.style.setProperty('--cy', `${r.top + r.height / 2}px`);
  btn.classList.toggle('open', open); menu.classList.toggle('open', open);
  btn.setAttribute('aria-expanded', open); menu.setAttribute('aria-hidden', !open);
  document.body.style.overflow = open ? 'hidden' : '';
};
btn.addEventListener('click', () => set(!menu.classList.contains('open')));
menu.addEventListener('click', (e) => e.target.closest('a') && set(false));
addEventListener('keydown', (e) => e.key === 'Escape' && set(false));
```

---

## 4. Forbidden

These rules come from real complaints about real sites: "I can't click anything", "the animations take forever", "the same colour everywhere", "it's hard to use when the mouse is over the images".

- **Nothing tilts, rotates or moves when the pointer is over images or cards.** No tilt cards, no pointer-driven scene, no parallax on hover. Allowed on hover: a slight zoom of the image (at most `scale(1.04)`, at most 0.5 s).
- **Fast animations.** Entrance on page load at most 0.45 s with at most 12 px of travel. No scroll-linked animations (`animation-timeline: view()`), and no content waits to fade in while you scroll. The liquid fill (about 0.95 s) is the one exception.
- **Nothing repaints the page continuously.** Never animate `background-position`, `filter` or `box-shadow` in a loop. Loops may only animate `transform` and `opacity`.
- **No 3D.** No depth scenes, Three.js models, CSS 3D figures or WebGL canvases. After the build, check every button and link with `document.elementFromPoint` on desktop and mobile.
- **Not the same colour everywhere.** Every page has at least two full-width sections that change surface, for example one band in the text colour (inverted) and one block in the accent colour. If every section sits on the same background, the design is not finished.
- **No pill badges.** Never put a word in a small rounded bubble with a tinted background: plan names ("Pro"), "New", "Beta", status tags, counters dressed up as chips. It is the fastest way to make an interface look generated. A label is plain text: the same typeface as its surroundings, set apart by weight, size or the accent colour, with no background and no border. A real count (unread messages) may sit in a solid circle, nothing else.
- **No accent-tinted boxes.** Do not fill a box with the accent colour at low opacity (the brown or peach panel behind a code, a card number, a notice). Boxes sit on the neutral surface with a hairline border, and the accent is kept for the one thing that can be pressed.
- **No gradient avatars.** A placeholder avatar is a flat circle in the text colour with the initial in the background colour. No rounded squares, no gradients.
- **No default-blue controls.** Radios, checkboxes, range sliders and focus rings never stay in the browser's blue. Set `accent-color` and the focus outline from the site's own colours.

## 5. The figures

Flat, cheerful, hand-drawn people give a site a warm, human feel that stock photos don't.

- **Source:** unDraw (undraw.co, by Katerina Limpitsouni, free to use commercially).
- **Always recolour.** unDraw's default purple (`#6c63ff`) is replaced with the site's accent. Clothes and details that would vanish against a coloured surface get a light tone. A figure still in purple is not finished.
- **Scenes of your own.** Compose the figures into scenes only that site has. Cut them apart and combine them freely, but do not draw new figures.
- **Forbidden:** AI-generated figures, hand-rolled SVG people, and figures that fly or float. They stand on the ground.
- **Keep them through a redesign.** Never remove a site's figures when it is redone; new sections use the same style and preferably the same figures.

## 6. Details that come back

Small things that every site gets right, because they are noticed the moment they are wrong.

### The account link says where you are

If the site has accounts, the link in the header and in the hamburger menu follows the visitor's state:

- signed out: **Sign in** (in the site's language: "Logga in")
- signed in: **My account** ("Mitt konto"), pointing at the account page

Never show "Sign in" to someone who is already signed in. Ask the server once on load (a `/me` call that reads the session cookie), keep the answer in one place, and use it for both the header link and the menu link, so the two can never disagree. Until the answer arrives, show the signed-out label so the header does not jump.

```tsx
const [signedIn, setSignedIn] = useState<boolean | null>(null);
useEffect(() => {
  fetch("/api/auth/me").then((r) => setSignedIn(r.ok)).catch(() => setSignedIn(false));
}, []);
const accountLabel = signedIn ? "My account" : "Sign in";
// <Link href="/account" className="nav-link">{accountLabel}</Link>  in the header AND in the menu's LINKS
```

### Questions roll out

An FAQ, or anything else that opens and closes (accordion, "read more", filters), **always rolls out and rolls back**. An answer that pops in with no motion is not finished. Build it on `<details>` so it works without script, and animate the height:

```css
.faq { interpolate-size: allow-keywords; }
.faq details { border-bottom: 1px solid var(--line); }
.faq summary { list-style: none; cursor: pointer; display: flex; justify-content: space-between; align-items: center; gap: 24px; padding: 24px 0; transition: color .25s ease; }
.faq summary::-webkit-details-marker { display: none; }
/* plus that turns into a cross in the accent colour */
.faq summary::after {
  content: ""; flex: none; width: 14px; height: 14px;
  background: linear-gradient(currentColor, currentColor) center / 100% 2px no-repeat,
              linear-gradient(currentColor, currentColor) center / 2px 100% no-repeat;
  transition: transform .3s cubic-bezier(.2,.75,.25,1);
}
.faq details[open] summary::after { transform: rotate(45deg); color: var(--sig-accent); }
/* the answer slides down when the question opens and up when it closes */
.faq details::details-content {
  block-size: 0; overflow: clip;
  transition: block-size .45s cubic-bezier(.2,.75,.25,1), content-visibility .45s allow-discrete;
}
.faq details[open]::details-content { block-size: auto; }
.faq details p { opacity: 0; transform: translateY(-8px); transition: opacity .3s ease, transform .45s cubic-bezier(.2,.75,.25,1); }
.faq details[open] p { opacity: 1; transform: none; transition-delay: .08s; }
@media (prefers-reduced-motion: reduce) {
  .faq details::details-content, .faq details p { transition: none; }
}
```

```html
<div class="faq">
  <details><summary>Does it cost anything?</summary><p>No.</p></details>
  <details><summary>Do you collect data about me?</summary><p>No.</p></details>
</div>
```

`interpolate-size` and `::details-content` do the work in current Chromium and Safari. Where they are missing the answer still opens, only without the slide, so check the roll in a real browser before delivery. If the accordion is built from buttons and divs instead of `<details>`, animate `grid-template-rows: 0fr` to `1fr` with the same 0.45 s curve. Either way the closing is animated too.

### The name pulls out of the mark

The logo in the header is the mark plus the name, and the name is built so it can fold away. Each letter is its own element. When folded, only the mark shows; on hover and keyboard focus the letters pull out one after another from behind the mark, and while they do, each letter fills with the accent colour from the bottom up, like the liquid in the buttons. The mark gives a short squash as the name comes out. Moving the pointer away folds the letters back in reverse order.

When the name folds is the site's choice: always (a mark-only header, the name only on hover), or only once the page is scrolled past the hero. A device that cannot hover shows the name once on the first visit of the session, then folds it, so phones see it too.

```css
.logo-name { display: inline-flex; align-items: baseline; }
.lb { position: relative; display: inline-block; max-width: 1.2em; overflow: clip; overflow-clip-margin: 3px;
  transition: max-width .55s cubic-bezier(.2,.75,.25,1), opacity .4s ease; transition-delay: calc(var(--i) * 35ms); }
/* the accent copy of each letter, revealed from the bottom */
.lb::after { content: attr(data-b); position: absolute; left: 0; top: 0; color: var(--sig-accent);
  clip-path: inset(105% -2px -4px -2px); transition: clip-path .75s cubic-bezier(.2,.75,.25,1); transition-delay: calc(var(--i) * 55ms); }
.logo:hover .lb::after, .logo:focus-visible .lb::after, .logo.hello .lb::after { clip-path: inset(-4px -2px -4px -2px); }
/* folded: add .folded to the header (always, or when scrolled past the hero) */
.folded .logo:not(:hover):not(:focus-visible):not(.hello) .lb { max-width: 0; opacity: 0; transition-delay: calc((5 - var(--i)) * 30ms); }
.logo img { transform-origin: 50% 85%; }
.logo:hover img, .logo:focus-visible img, .logo.hello img { animation: squash .52s ease-in-out 2; }
@keyframes squash { 0%, 100% { transform: none; } 30% { transform: scale(1.07, .88); } 60% { transform: scale(.97, 1.04); } }
@media (prefers-reduced-motion: reduce) { .lb, .lb::after { transition: none; } .logo img { animation: none !important; } }
```

```js
// split the name into letters once; the visible name stays in aria-label on the link
const logo = document.querySelector(".logo"), name = logo.dataset.name; // e.g. data-name="acme"
const word = document.createElement("span"); word.className = "logo-name"; word.setAttribute("aria-hidden", "true");
[...name].forEach((ch, i) => { const b = document.createElement("span"); b.className = "lb"; b.dataset.b = ch; b.textContent = ch; b.style.setProperty("--i", i); word.append(b); });
logo.append(word);
// first visit of the session: show the whole name once, then fold it
let seen = false; try { seen = sessionStorage.getItem("logo-hello") === "1"; sessionStorage.setItem("logo-hello", "1"); } catch {}
if (!seen && !matchMedia("(prefers-reduced-motion: reduce)").matches)
  setTimeout(() => { logo.classList.add("hello"); setTimeout(() => logo.classList.remove("hello"), 1700); }, 900);
```

If the name is a drawn wordmark (SVG) rather than text, give each letter its own small SVG inside the `.lb` span and put a second copy in the accent colour on top (a `<use>` of the first, with `fill: currentColor` on the paths), clipped the same way. Max-width then becomes the letter's own width.

### A pen line under the headline

The last word of a section headline gets a hand-drawn line under it in the accent colour. It draws itself from left to right the first time the headline comes into view, and once more when the pointer is over the headline. One line per section, never under body text or buttons.

```css
.pen { position: relative; display: inline-block; white-space: nowrap; isolation: isolate; }
.pen svg { position: absolute; left: -2%; bottom: -.14em; width: 104%; height: .2em; z-index: -1; overflow: visible; pointer-events: none; }
.pen path { fill: none; stroke: var(--sig-accent); stroke-width: 4; stroke-linecap: round; stroke-dasharray: 1; stroke-dashoffset: 1;
  transition: stroke-dashoffset .9s cubic-bezier(.6,.05,.25,1) .15s; }
.seen .pen path { stroke-dashoffset: 0; }
h2.seen:hover .pen path { animation: draw .8s cubic-bezier(.6,.05,.25,1); }
@keyframes draw { from { stroke-dashoffset: 1; } to { stroke-dashoffset: 0; } }
@media (prefers-reduced-motion: reduce) { .pen path { transition: none; stroke-dashoffset: 0; } h2.seen:hover .pen path { animation: none; } }
```

```js
document.querySelectorAll(".pen").forEach((el) => el.insertAdjacentHTML("beforeend",
  '<svg viewBox="0 0 100 12" preserveAspectRatio="none" aria-hidden="true"><path pathLength="1" d="M2 8 C 22 3, 48 2, 70 5 S 92 9, 98 4"/></svg>'));
const io = new IntersectionObserver((es) => es.forEach((e) => { if (e.isIntersecting) { e.target.classList.add("seen"); io.unobserve(e.target); } }), { threshold: .6 });
document.querySelectorAll(".pen").forEach((el) => io.observe(el.closest("h2")));
```

```html
<h2>Built for <span class="pen">people.</span></h2>
```

The line drawing on view is the one entrance allowed to run when content scrolls in, because the text itself is already there: nothing waits to appear.

## 7. The AI chat box

Every AI assistant or chat on a site or in an app (a support bot, a writing helper, an in-product assistant, a page like "Ask our AI") uses this one layout. It is the same box every time, so people who have used one Lavis assistant know the next one. Only the colours and the copy change. A floating help bubble in the corner may open it, but what opens is this box, full height.

![The chat box with a conversation, the side menu and the round composer](assets/chat.png)

**The layout:**

- **Side menu** on the left (268 px): the assistant's name in the display face, then *New chat*, *Search chats* (a field that looks like a row until you click it) and any extra rows the product has (*Memories*, *Projects*). Below them every conversation, newest first, grouped under plain grey labels: Today, Yesterday, Previous 7 days, Previous 30 days, Older. The open conversation has a soft fill. A bin icon shows on hover. Every row is a full round pill.
- **Header** above the chat: the assistant's name with the open conversation's title under it in grey. While it thinks the title says so.
- **Empty conversation:** a greeting in the middle of the area. The accent spark, then "Hi, {name}." (or "Hi!" when the name is unknown) on one line and "What can I help you with?" in grey on the next, both in the display face. One sentence of help under it, and three suggestions as quiet rows with an arrow that turns accent on hover. A click puts the text in the field, it does not send.
- **Messages** in a column at most 760 px wide. The assistant writes plain text with no bubble, no avatar and no name. Only the person's own messages sit in a bubble: right-aligned, 20 px radius, filled with the text colour at 7 %. Under each message a row of round icon buttons (copy; edit on your own messages), visible on hover and always on the last message.
- **What the assistant does** (saves a memory, changes a setting, opens something, converts a file) is a calm grey row with a 16 px icon, a medium-weight label and the value: "Memory updated  Prefers short answers". Never a card, never a tinted box. A memory row opens the memories when clicked.
- **Composer** at the bottom, same width as the messages: the model picker above it on the left (a round outline button with the model name and a chevron; the menu opens upwards with a name, a one-line description and a tick on the chosen one), then the field: a 28 px round box with a round **+** on the left, the growing text area and the round send button on the right. The **+** opens a menu **above the button**, never below, and turns into a cross while open. One small grey line under it ("The assistant can be wrong.").
- **Phone (under 860 px):** the side menu leaves the layout and slides in from the left over the chat (0.42 s, `cubic-bezier(.32,.72,0,1)`) with a dimmed scrim; a three-line button in the header opens it, a cross closes it. At 390 px the field, the picker and the messages use the full width with 12 to 16 px margins.

**The behaviour:**

- **Enter sends, Shift+Enter makes a new line.** Ignore Enter while an IME is composing. The field grows with the text up to 180 px, then scrolls. The send button is disabled (35 % opacity) while the field is empty or an answer is being written.
- **Thinking:** before the first word arrives a row shows the spark turning a quarter turn at a time and the word "Thinking" breathing in opacity. Nothing else animates.
- **Streaming:** the answer is rendered as it arrives, with a small accent caret after the last word. If the backend only returns whole answers, reveal it word by word (about 30 ms a word, faster for long answers) so it still reads as writing. Markdown is rendered after escaping: paragraphs, lists, bold, inline code, https links only.
- **Autoscroll:** the view follows the text down while it streams. As soon as the person scrolls up it stops following, and it picks up again when they scroll back to the bottom. Sending always jumps to the bottom.
- **Conversations are kept** (in `localStorage` or on the server) with a title from the first message, and the side menu updates the moment a message is sent. Editing a message removes it and everything after it and puts the text back in the field.
- **One menu open at a time.** A click outside or Esc closes it (Esc also closes the side menu on a phone).
- **Errors are answers.** A failed request shows a plain sentence from the assistant ("Something went wrong. Try again in a moment.") in the same place a reply would be, never a red banner.

**Wiring it up.** Everything lives in the one script below; only `CONFIG.respond` talks to your backend. It gets the history and a callback for each piece of text, and resolves when the answer is done. A streaming endpoint (server-sent events or a plain text stream):

```js
async respond(messages, onText, { model, signal }) {
  const res = await fetch("/api/chat", { method: "POST", signal, headers: { "Content-Type": "application/json" }, body: JSON.stringify({ messages, model }) });
  if (!res.ok) throw new Error(await res.text());
  const reader = res.body.pipeThrough(new TextDecoderStream()).getReader();
  for (;;) { const { value, done } = await reader.read(); if (done) break; onText(value); }
}
```

An endpoint that returns the whole answer as JSON: `const { reply } = await res.json(); for (const w of reply.split(/(\s+)/)) { onText(w); await new Promise((r) => setTimeout(r, 28)); }`.

Set `--chat-display` to the site's display face and `--chat-font` to its text face. The surface tokens (`--chat-bg`, `--chat-side`, `--chat-field`, `--chat-ink` …) map to the site's own background, paper and text colours. In a site that already has dark mode tokens, point them at those instead of the `prefers-color-scheme` block. A live copy is in `docs/chat.html`.

### CSS

```css
/* ── Lavis AI chat box. Colours come from --sig-* (section 1) plus five surface tokens. ── */
:root {
  --sig-accent: #e8622c; --sig-btn: #16161a; --sig-btn-ink: #ffffff; --sig-fill-top: #f08a5d; --sig-fill-bottom: #e8622c;
  --chat-bg: #f7f5f0; --chat-side: #efece5; --chat-field: #ffffff; --chat-ink: #16161a; --chat-mut: #6b6a66;
  --chat-faint: #a3a19b; --chat-line: rgb(22 22 26 / .12); --chat-line-strong: rgb(22 22 26 / .24);
  --chat-hover: rgb(22 22 26 / .06); --chat-me: rgb(22 22 26 / .07);
  --chat-font: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; --chat-display: Georgia, "Times New Roman", serif;
}
@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) {
  --sig-btn: #eeede8; --sig-btn-ink: #16161a;
  --chat-bg: #191816; --chat-side: #161513; --chat-field: #22211f; --chat-ink: #eeede8; --chat-mut: #a2a097;
  --chat-faint: #77756d; --chat-line: rgb(255 255 255 / .09); --chat-line-strong: rgb(255 255 255 / .18);
  --chat-hover: rgb(255 255 255 / .06); --chat-me: rgb(255 255 255 / .08); } }
:root[data-theme="dark"] {
  --sig-btn: #eeede8; --sig-btn-ink: #16161a;
  --chat-bg: #191816; --chat-side: #161513; --chat-field: #22211f; --chat-ink: #eeede8; --chat-mut: #a2a097;
  --chat-faint: #77756d; --chat-line: rgb(255 255 255 / .09); --chat-line-strong: rgb(255 255 255 / .18);
  --chat-hover: rgb(255 255 255 / .06); --chat-me: rgb(255 255 255 / .08); }


/* .liq comes from section 1 */

.chat { position: relative; display: flex; height: 100%; min-height: 0; }
.chat :focus-visible { outline: 2px solid var(--sig-accent); outline-offset: 2px; }
.chat button { font: inherit; color: inherit; }

/* Side menu: new chat, search, then every conversation grouped by day */
.c-side { flex: 0 0 268px; width: 268px; min-width: 0; display: flex; flex-direction: column; min-height: 0; background: var(--chat-side); border-right: 1px solid var(--chat-line); z-index: 20; }
.c-brand { display: flex; align-items: center; gap: 10px; height: 56px; padding: 0 10px 0 18px; font: 500 19px var(--chat-display); }
.c-brand .grow { flex: 1; }
.c-nav { display: flex; flex-direction: column; gap: 1px; padding: 2px 10px 8px; }
.c-item { display: flex; align-items: center; gap: 11px; width: 100%; height: 40px; padding: 0 12px; border: 0; border-radius: 999px; background: none; font-size: 15px; text-align: left; cursor: pointer; transition: background .15s; }
.c-item:hover { background: var(--chat-hover); }
.c-item svg { width: 18px; height: 18px; flex: none; color: var(--chat-mut); }
.c-search { cursor: text; }
.c-search input { flex: 1; min-width: 0; height: 100%; border: 0; outline: 0; background: none; color: inherit; font: inherit; }
.c-search input::placeholder { color: var(--chat-ink); opacity: 1; }
.c-search:focus-within { background: var(--chat-field); box-shadow: inset 0 0 0 1px var(--chat-line); }
.c-search:focus-within input::placeholder { color: var(--chat-faint); }
.c-list { flex: 1; overflow-y: auto; padding: 4px 10px 18px; }
.c-lbl { padding: 16px 12px 6px; font-size: 13px; font-weight: 600; color: var(--chat-mut); }
.c-conv { position: relative; display: flex; align-items: center; width: 100%; height: 38px; padding: 0 40px 0 12px; border: 0; border-radius: 999px; background: none; color: var(--chat-mut); font-size: 15px; text-align: left; cursor: pointer; transition: background .15s, color .15s; }
.c-conv span { overflow: hidden; white-space: nowrap; text-overflow: ellipsis; }
.c-conv:hover { background: var(--chat-hover); color: var(--chat-ink); }
.c-conv.on { background: var(--chat-me); color: var(--chat-ink); font-weight: 500; }
.c-conv .x { position: absolute; right: 5px; top: 5px; width: 28px; height: 28px; border-radius: 50%; display: none; place-items: center; }
.c-conv:hover .x, .c-conv.on .x { display: grid; }
.c-conv .x:hover { background: var(--chat-hover); }
.c-conv .x svg { width: 15px; height: 15px; }
.c-none { padding: 14px 12px; font-size: 14px; color: var(--chat-mut); line-height: 1.5; }
.c-scrim { display: none; }

/* Main column */
.c-main { position: relative; flex: 1; min-width: 0; display: flex; flex-direction: column; }
.c-head { flex: none; display: flex; align-items: center; gap: 8px; height: 56px; padding: 0 16px; }
.c-head .t { font-weight: 600; font-size: 15px; line-height: 1.2; min-width: 0; }
.c-head small { display: block; font-weight: 400; font-size: 13px; color: var(--chat-mut); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; max-width: 52vw; }
.c-ib { width: 38px; height: 38px; flex: none; border: 0; border-radius: 50%; display: grid; place-items: center; background: none; color: var(--chat-mut); cursor: pointer; transition: background .15s, color .15s; }
.c-ib:hover { background: var(--chat-hover); color: var(--chat-ink); }
.c-ib svg { width: 19px; height: 19px; }
.c-open, .c-close { display: none !important; }

.c-log { flex: 1; min-height: 0; overflow-y: auto; padding: 8px 20px 28px; display: flex; flex-direction: column; gap: 22px; }
.c-log > * { flex: 0 0 auto; width: 100%; max-width: 760px; margin-inline: auto; }

/* Greeting when the conversation is empty */
.c-hero { margin-block: auto; display: flex; flex-direction: column; align-items: center; text-align: center; padding: 24px 4px; animation: c-in .3s ease-out both; }
.c-hero .c-spark { width: 34px; height: 34px; margin-bottom: 16px; }
.c-hero h1 { font: 400 clamp(26px, 4vw, 34px)/1.15 var(--chat-display); letter-spacing: -.02em; }
.c-hero h1 span { display: block; color: var(--chat-mut); }
.c-hero p { margin-top: 10px; max-width: 40ch; font-size: 15.5px; line-height: 1.55; color: var(--chat-mut); }
.c-sugg { display: flex; flex-direction: column; gap: 2px; width: 100%; max-width: 460px; margin-top: 24px; }
.c-sugg button { display: flex; justify-content: space-between; gap: 10px; padding: 12px 18px; border: 0; border-radius: 999px; background: none; color: var(--chat-mut); font-size: 15px; text-align: left; cursor: pointer; transition: background .15s, color .15s; }
.c-sugg button:hover { background: var(--chat-hover); color: var(--chat-ink); }
.c-sugg button span { order: 2; color: var(--chat-faint); transition: color .15s, transform .2s; }
.c-sugg button:hover span { color: var(--sig-accent); transform: translateX(2px); }

/* Messages: the assistant writes plain text, only your own messages sit in a bubble */
.c-msg { display: flex; flex-direction: column; animation: c-in .2s ease-out both; }
@keyframes c-in { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: none; } }
.c-msg .bubble { min-width: 0; overflow-wrap: anywhere; }
.c-msg.ai .bubble { font-size: 16px; line-height: 1.7; }
.c-msg.me { align-items: flex-end; }
.c-msg.me .bubble { max-width: 82%; padding: 10px 16px; border-radius: 20px; background: var(--chat-me); font-size: 15.5px; line-height: 1.55; white-space: pre-wrap; }
.bubble p { margin: 0 0 .75em; } .bubble p:last-child { margin: 0; }
.bubble ul, .bubble ol { margin: 0 0 .75em; padding-left: 1.4em; } .bubble li { margin: .25em 0; } .bubble li::marker { color: var(--chat-mut); }
.bubble code { font: 14px ui-monospace, Menlo, monospace; padding: 1px 6px; border-radius: 6px; border: 1px solid var(--chat-line); }
.bubble a { color: inherit; text-decoration-color: var(--sig-accent); text-underline-offset: 3px; }
.c-caret { display: inline-block; width: .5em; height: 1em; margin-left: 2px; vertical-align: -.12em; border-radius: 2px; background: var(--sig-accent); animation: c-blink 1s steps(2) infinite; }
@keyframes c-blink { 50% { opacity: 0; } }

/* Icon row under each message: copy, edit */
.acts { display: flex; gap: 2px; margin-top: 6px; opacity: 0; transition: opacity .15s; }
.c-msg:hover .acts, .c-msg.last .acts, .acts:focus-within { opacity: 1; }
.c-msg.streaming .acts { display: none; }
.ab { width: 32px; height: 32px; border: 0; border-radius: 50%; display: grid; place-items: center; background: none; color: var(--chat-mut); cursor: pointer; transition: background .15s, color .15s; }
.ab:hover { background: var(--chat-hover); color: var(--chat-ink); }
.ab svg { width: 16px; height: 16px; }
@media (hover: none) { .acts { opacity: 1; } }

/* What the assistant does (memories, actions): a calm grey row with an icon, never a box */
.c-step { display: inline-flex; align-items: center; gap: 8px; width: auto !important; padding: 2px 0; border: 0; background: none; font-size: 14px; line-height: 1.4; color: var(--chat-mut); text-align: left; animation: c-in .25s ease-out both; }
.c-log > .c-step { width: 100% !important; }
.c-step svg { width: 16px; height: 16px; flex: none; }
.c-step b { font-weight: 500; color: var(--chat-ink); opacity: .82; }
.c-step .v { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
button.c-step { cursor: pointer; }
button.c-step:hover b { opacity: 1; text-decoration: underline; text-underline-offset: 3px; }

/* Thinking: the spark turns a quarter at a time, the label breathes (transform and opacity only) */
.c-think { display: inline-flex; align-items: center; gap: 10px; color: var(--chat-mut); font-size: 15px; }
.c-think .tt { animation: c-breathe 1.8s ease-in-out infinite; }
@keyframes c-breathe { 0%, 100% { opacity: .5; } 50% { opacity: 1; } }
.c-spark { width: 20px; height: 20px; flex: none; color: var(--sig-accent); }
.c-spark path { transform-box: view-box; transform-origin: 12px 12px; }
.c-think .c-spark path { animation: c-turn 1.9s cubic-bezier(.65,0,.25,1) infinite; }
@keyframes c-turn { 0% { transform: rotate(0) scale(1); } 38% { transform: rotate(90deg) scale(.8); } 58% { transform: rotate(90deg) scale(1.06); } 72%, 100% { transform: rotate(90deg) scale(1); } }

/* Composer: model picker, plus menu that opens ABOVE its button, the round field, the round send button */
.c-comp { flex: none; padding: 6px 20px 14px; }
.c-comp > * { max-width: 760px; margin-inline: auto; }
.c-pop { position: absolute; left: 0; bottom: calc(100% + 8px); z-index: 30; min-width: 250px; padding: 6px; border-radius: 22px; border: 1px solid var(--chat-line); background: var(--chat-field); box-shadow: 0 16px 40px -12px rgb(0 0 0 / .3); animation: c-in .15s ease-out both; }
.c-pop[hidden] { display: none; }
.c-pi { display: flex; align-items: center; gap: 11px; width: 100%; min-height: 40px; padding: 8px 12px; border: 0; border-radius: 16px; background: none; font-size: 15px; text-align: left; cursor: pointer; }
.c-pi:hover { background: var(--chat-hover); }
.c-pi svg { width: 18px; height: 18px; flex: none; color: var(--chat-mut); }
.c-pi .txt { flex: 1; display: flex; flex-direction: column; gap: 1px; }
.c-pi .txt b { font-size: 14.5px; font-weight: 600; } .c-pi .txt span { font-size: 13px; color: var(--chat-mut); }
.c-pi .tick { visibility: hidden; color: var(--sig-accent); } .c-pi[aria-checked="true"] .tick { visibility: visible; }
.c-sep { height: 1px; margin: 4px 8px; background: var(--chat-line); }
.c-model { position: relative; display: flex; margin-bottom: 8px; }
.c-model-btn { display: inline-flex; align-items: center; gap: 7px; height: 34px; padding: 0 12px 0 14px; border-radius: 999px; border: 1px solid var(--chat-line); background: none; font-size: 14px; font-weight: 600; cursor: pointer; transition: border-color .15s; }
.c-model-btn:hover, .c-model-btn[aria-expanded="true"] { border-color: var(--chat-line-strong); }
.c-model-btn svg { width: 13px; height: 13px; color: var(--chat-mut); transition: transform .18s; }
.c-model-btn[aria-expanded="true"] svg { transform: rotate(180deg); }
.c-hold { position: relative; }
.c-field { display: flex; align-items: flex-end; gap: 6px; padding: 8px; border: 1px solid var(--chat-line-strong); border-radius: 28px; background: var(--chat-field); transition: border-color .15s; }
.c-field:focus-within { border-color: color-mix(in srgb, var(--chat-ink) 45%, transparent); }
.c-field textarea { flex: 1; min-height: 38px; max-height: 180px; padding: 8px 4px; border: 0; outline: 0; background: none; color: var(--chat-ink); font: 16px/1.45 var(--chat-font); resize: none; }
.c-field textarea::placeholder { color: var(--chat-faint); }
.c-field textarea:focus-visible { outline: 0; }   /* the field itself shows focus */
.c-plus[aria-expanded="true"] { background: var(--chat-hover); color: var(--chat-ink); }
.c-plus svg { transition: transform .2s; } .c-plus[aria-expanded="true"] svg { transform: rotate(45deg); }
.c-send { width: 38px; height: 38px; flex: none; display: grid; place-items: center; cursor: pointer; }
.c-send svg { width: 18px; height: 18px; }
.c-send:disabled { opacity: .35; pointer-events: none; }
.c-note { margin-top: 8px; text-align: center; font-size: 13px; color: var(--chat-faint); }

/* Phone: the side menu slides in from the left over the chat */
@media (max-width: 860px) {
  .c-side { position: absolute; inset: 0 auto 0 0; width: min(300px, 86vw); transform: translate3d(-100%, 0, 0); transition: transform .42s cubic-bezier(.32,.72,0,1), box-shadow .42s ease; }
  .chat.side-open .c-side { transform: none; box-shadow: 16px 0 40px rgb(0 0 0 / .25); }
  .c-scrim { display: block; position: absolute; inset: 0; z-index: 15; background: rgb(0 0 0 / .35); opacity: 0; visibility: hidden; transition: opacity .42s ease, visibility 0s linear .42s; }
  .chat.side-open .c-scrim { opacity: 1; visibility: visible; transition: opacity .42s ease; }
  .c-open, .c-close { display: grid !important; }
  .c-head { height: 52px; padding: 0 10px; }
  .c-log { padding: 4px 16px 24px; }
  .c-comp { padding: 4px 12px 10px; }
  .c-msg.me .bubble { max-width: 88%; }
}
@media (prefers-reduced-motion: reduce) {
  .c-msg, .c-hero, .c-step, .c-pop { animation: none; }
  .c-think .tt, .c-think .c-spark path, .c-caret { animation: none; }
  .c-side, .c-scrim { transition: none !important; }
  .liq::before { border-radius: 0; bottom: 0; height: 100%; transition: transform .2s ease; }
  .liq:hover::after, .liq:focus-visible::after { transition: opacity 0s .2s; }
}
```

### HTML

```html
<div class="chat" id="chat">
  <aside class="c-side" aria-label="Conversations">
    <div class="c-brand">Assistant<span class="grow"></span>
      <button class="c-ib c-close" type="button" aria-label="Close menu"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M18 6 6 18M6 6l12 12"/></svg></button></div>
    <nav class="c-nav">
      <button class="c-item c-new" type="button"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"/><path d="M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>New chat</button>
      <label class="c-item c-search"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></svg><input type="search" placeholder="Search chats" autocomplete="off"></label>
      <button class="c-item c-mem" type="button"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5a3 3 0 0 0-5.9-.6A3 3 0 0 0 4 9.5a3 3 0 0 0 0 5A3 3 0 0 0 8 19a3 3 0 0 0 4 1 3 3 0 0 0 4-1 3 3 0 0 0 4-4.5 3 3 0 0 0 0-5A3 3 0 0 0 17.9 4.4 3 3 0 0 0 12 5Z"/><path d="M12 5v15"/></svg>Memories</button>
    </nav>
    <div class="c-list"></div>
  </aside>
  <div class="c-scrim"></div>
  <main class="c-main">
    <header class="c-head">
      <button class="c-ib c-open" type="button" aria-label="Show conversations"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round"><path d="M4 7h16M4 12h10M4 17h16"/></svg></button>
      <span class="t">Assistant<small class="c-title">Ask me anything</small></span>
    </header>
    <div class="c-log" aria-live="polite"></div>
    <div class="c-comp">
      <div class="c-model">
        <button class="c-model-btn" type="button" aria-haspopup="menu" aria-expanded="false"><span class="name"></span><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="m6 15 6-6 6 6"/></svg></button>
        <div class="c-pop c-model-menu" role="menu" hidden></div>
      </div>
      <div class="c-hold">
        <div class="c-pop c-plus-menu" role="menu" hidden>
          <button class="c-pi c-attach" type="button" role="menuitem"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><path d="M14 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V8Z"/><path d="M14 3v5h5"/></svg>Upload a file</button>
          <div class="c-sep"></div>
          <button class="c-pi c-new" type="button" role="menuitem"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"/><path d="M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>New chat</button>
        </div>
        <div class="c-field">
          <button class="c-ib c-plus" type="button" aria-label="Add files and more" aria-haspopup="menu" aria-expanded="false"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg></button>
          <textarea rows="1" placeholder="Ask anything" aria-label="Message"></textarea>
          <button class="liq c-send" type="button" aria-label="Send" disabled><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 19V5M5 12l7-7 7 7"/></svg></button>
        </div>
      </div>
      <div class="c-note">The assistant can be wrong. Never share passwords.</div>
    </div>
  </main>
</div>
```

### JavaScript

```js
/* ── Behaviour ── Wire `respond` to your backend. It gets the history and a callback for each piece of text,
   and resolves when the answer is complete. Everything else (layout, streaming, autoscroll, keys) is done here. */
const CONFIG = {
  name: "",                                  // the signed-in user's first name, or "" for "Hi!"
  storageKey: "chat-conversations",
  models: [
    { id: "fast", name: "Fast", about: "Quick answers" },
    { id: "smart", name: "Smart", about: "Best for hard questions" },
  ],
  suggestions: ["Explain this in plain words", "Help me write a reply", "What can you do?"],
  // Demo: streams a canned answer word by word. Replace with your API (see lavis.md section 7).
  async respond(messages, onText, { model, signal }) {
    const answer = "Here is a short answer.\n\n- It streams word by word\n- The view follows the text down\n- Scroll up and it stops following\n\nI saved that you like short answers. [[memory: Prefers short answers]]";
    for (const part of answer.split(/(\s+)/)) { if (signal.aborted) return; await new Promise((r) => setTimeout(r, 28)); onText(part); }
  },
};

(function (cfg) {
  const root = document.getElementById("chat"), $ = (s) => root.querySelector(s);
  const log = $(".c-log"), inp = $("textarea"), send = $(".c-send"), list = $(".c-list"), q = $(".c-search input");
  const icon = (d) => '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">' + d + "</svg>";
  const SPARK = '<svg class="c-spark" viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M12 2.5c.5 4.6 2.4 7 9.5 9.5-7.1 2.5-9 4.9-9.5 9.5-.5-4.6-2.4-7-9.5-9.5 7.1-2.5 9-4.9 9.5-9.5z"/></svg>';
  const I = {
    copy: icon('<rect x="8" y="8" width="12" height="12" rx="2"/><path d="M16 8V6a2 2 0 0 0-2-2H6a2 2 0 0 0-2 2v8a2 2 0 0 0 2 2h2"/>'),
    ok: icon('<path d="M5 12.5l4.5 4.5L19 7.5"/>'),
    edit: icon('<path d="M4 20h4L19 9a2.8 2.8 0 0 0-4-4L4 16v4Z"/><path d="M13.5 6.5l4 4"/>'),
    brain: icon('<path d="M12 5a3 3 0 0 0-5.9-.6A3 3 0 0 0 4 9.5a3 3 0 0 0 0 5A3 3 0 0 0 8 19a3 3 0 0 0 4 1 3 3 0 0 0 4-1 3 3 0 0 0 4-4.5 3 3 0 0 0 0-5A3 3 0 0 0 17.9 4.4 3 3 0 0 0 12 5Z"/>'),
    trash: icon('<path d="M3 6h18M8 6V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2m2 0v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6"/>'),
    tick: '<svg class="tick" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12.5 10 17 19 7"/></svg>',
  };
  const esc = (s) => String(s ?? "").replace(/[&<>"']/g, (c) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
  const inline = (t) => t.replace(/`([^`\n]+)`/g, "<code>$1</code>").replace(/\*\*([^*\n]+)\*\*/g, "<b>$1</b>")
    .replace(/\[([^\]\n]+)\]\((https?:\/\/[^\s)]+)\)/g, '<a href="$2" target="_blank" rel="noopener">$1</a>');
  function md(src) {   // paragraphs, lists, bold, code, https links; everything is escaped first
    let html = "", list = null, para = [];
    const fp = () => { if (para.length) { html += "<p>" + inline(para.join("<br>")) + "</p>"; para = []; } };
    const fl = () => { if (list) { html += "</" + list + ">"; list = null; } };
    for (const ln of esc(src).split("\n")) {
      const m = /^\s*(?:[-*]|(\d+)[.)])\s+(.*)$/.exec(ln);
      if (!ln.trim()) { fp(); fl(); }
      else if (m) { const t = m[1] ? "ol" : "ul"; fp(); if (list !== t) { fl(); html += "<" + t + ">"; list = t; } html += "<li>" + inline(m[2]) + "</li>"; }
      else { fl(); para.push(ln); }
    }
    fp(); fl(); return html;
  }

  /* Conversations live in localStorage: { list: [{ id, title, ts, messages: [{ role, content }] }], active } */
  let store = { list: [], active: null }, model = cfg.models[0].id, busy = false, ctrl = null;
  try { store = JSON.parse(localStorage.getItem(cfg.storageKey)) || store; } catch {}
  const save = () => { try { localStorage.setItem(cfg.storageKey, JSON.stringify({ list: store.list.slice(-50), active: store.active })); } catch {} renderSide(); };
  const current = () => store.list.find((c) => c.id === store.active);
  function newChat() { if (busy) stop(); store.active = null; render(); renderSide(); setTitle(); inp.focus(); }

  /* Autoscroll: follow the text down until the reader scrolls up, pick it up again at the bottom */
  let follow = true, lastTop = 0;
  log.addEventListener("wheel", (e) => { if (e.deltaY < 0) follow = false; }, { passive: true });
  log.addEventListener("touchmove", () => { follow = false; }, { passive: true });
  log.addEventListener("scroll", () => { if (log.scrollTop > lastTop && log.scrollHeight - log.scrollTop - log.clientHeight < 60) follow = true; lastTop = log.scrollTop; }, { passive: true });
  const toBottom = (force) => { if (force) follow = true; if (follow) log.scrollTop = log.scrollHeight; };

  function hero() {
    const h = document.createElement("div"); h.className = "c-hero";
    h.innerHTML = SPARK + "<h1>" + (cfg.name ? "Hi, " + esc(cfg.name) + "." : "Hi!") + "<span>What can I help you with?</span></h1>"
      + "<p>Ask a question, paste some text or upload a file.</p>"
      + '<div class="c-sugg">' + cfg.suggestions.map((s) => '<button type="button"><span aria-hidden="true">→</span>' + esc(s) + "</button>").join("") + "</div>";
    h.querySelectorAll(".c-sugg button").forEach((b, i) => b.addEventListener("click", () => { inp.value = cfg.suggestions[i]; grow(); inp.focus(); }));
    log.append(h);
  }
  function ab(svg, label, fn) { const b = document.createElement("button"); b.type = "button"; b.className = "ab"; b.title = label; b.setAttribute("aria-label", label); b.innerHTML = svg; b.onclick = () => fn(b); return b; }
  function copyBtn(get) { return ab(I.copy, "Copy", (b) => { navigator.clipboard?.writeText(get()); b.innerHTML = I.ok; setTimeout(() => (b.innerHTML = I.copy), 1400); }); }
  function bubble(m, idx) {
    log.querySelector(".c-hero")?.remove();
    const el = document.createElement("div"); el.className = "c-msg " + (m.role === "user" ? "me" : "ai");
    el.innerHTML = '<div class="bubble"></div><div class="acts"></div>';
    const b = el.querySelector(".bubble"), acts = el.querySelector(".acts");
    if (m.role === "user") { b.textContent = m.content; acts.append(ab(I.edit, "Edit", () => editFrom(idx)), copyBtn(() => m.content)); }
    else { b.innerHTML = md(m.content); acts.append(copyBtn(() => m.content)); }
    log.append(el); markLast(); toBottom(m.role === "user"); return el;
  }
  const markLast = () => { const all = log.querySelectorAll(".c-msg"); all.forEach((x, i) => x.classList.toggle("last", i === all.length - 1)); };
  // A grey row for what the assistant does. Clicking a memory row opens the memories.
  function step(svg, label, value, onClick) {
    const s = document.createElement(onClick ? "button" : "div"); s.className = "c-step";
    if (onClick) { s.type = "button"; s.onclick = onClick; }
    s.innerHTML = svg + "<b>" + esc(label) + "</b>" + (value ? '<span class="v">' + esc(value) + "</span>" : "");
    log.append(s); toBottom(); return s;
  }
  function render() {
    log.innerHTML = ""; follow = true;
    const c = current();
    if (!c || !c.messages.length) return hero();
    c.messages.forEach(bubble); toBottom(true);
  }
  function setTitle(t) { const c = current(); $(".c-title").textContent = t || (c ? c.title : "Ask anything"); }

  async function submit() {
    const text = inp.value.trim(); if (!text || busy) return;
    let c = current();
    if (!c) { c = { id: "c" + Date.now(), title: text.slice(0, 48), ts: Date.now(), messages: [] }; store.list.push(c); store.active = c.id; }
    c.messages.push({ role: "user", content: text }); c.ts = Date.now(); save();
    inp.value = ""; grow(); bubble(c.messages.at(-1), c.messages.length - 1);
    await answer(c);
  }
  async function answer(c) {
    busy = true; sync(); setTitle("Thinking");
    const think = document.createElement("div"); think.className = "c-think"; think.setAttribute("role", "status");
    think.innerHTML = SPARK + '<span class="tt">Thinking</span>'; log.append(think); toBottom();
    let text = "", el = null, b = null;
    const caret = '<span class="c-caret" aria-hidden="true"></span>';
    ctrl = new AbortController();
    try {
      await cfg.respond(c.messages.map(({ role, content }) => ({ role, content })), (piece) => {
        if (!el) { think.remove(); el = bubble({ role: "assistant", content: "" }); el.classList.add("streaming"); b = el.querySelector(".bubble"); }
        text += piece; b.innerHTML = md(text.replace(/\[\[memory:[^\]]*(\]\]|$)/g, ""));
        let tail = b.lastElementChild || b; if (tail.matches("ul, ol")) tail = tail.lastElementChild;
        tail.insertAdjacentHTML("beforeend", caret); toBottom();
      }, { model, signal: ctrl.signal });
    } catch (e) { if (!el) { think.remove(); el = bubble({ role: "assistant", content: "" }); b = el.querySelector(".bubble"); } text = text || "Something went wrong. Try again in a moment."; }
    think.remove();
    if (!el) { el = bubble({ role: "assistant", content: "" }); b = el.querySelector(".bubble"); }
    const memories = [...text.matchAll(/\[\[memory:\s*([^\]]+)\]\]/g)].map((m) => m[1].trim());
    text = text.replace(/\[\[memory:[^\]]*\]\]/g, "").trim();
    el.classList.remove("streaming"); b.innerHTML = md(text);
    c.messages.push({ role: "assistant", content: text }); save();
    el.querySelector(".acts").replaceChildren(copyBtn(() => text));
    memories.forEach((m) => step(I.brain, "Memory updated", m, () => alert("Open your memories panel here")));
    busy = false; ctrl = null; sync(); setTitle(); markLast(); toBottom();
  }
  function stop() { ctrl?.abort(); busy = false; sync(); }
  function editFrom(idx) { const c = current(); if (busy || !c) return; inp.value = c.messages[idx].content; c.messages.splice(idx); save(); render(); grow(); inp.focus(); }

  /* Composer: Enter sends, Shift+Enter is a new line, the field grows with the text */
  function grow() { inp.style.height = "auto"; inp.style.height = Math.min(inp.scrollHeight, 180) + "px"; sync(); }
  const sync = () => { send.disabled = busy || !inp.value.trim(); };
  inp.addEventListener("input", grow);
  inp.addEventListener("keydown", (e) => { if (e.key === "Enter" && !e.shiftKey && !e.isComposing) { e.preventDefault(); submit(); } });
  send.addEventListener("click", submit);

  /* Menus above the field: the plus menu and the model picker. One open at a time, Esc or a click outside closes. */
  const pops = [[$(".c-plus"), $(".c-plus-menu")], [$(".c-model-btn"), $(".c-model-menu")]];
  const closePops = () => pops.forEach(([b, m]) => { m.hidden = true; b.setAttribute("aria-expanded", "false"); });
  pops.forEach(([b, m]) => b.addEventListener("click", (e) => { e.stopPropagation(); const open = m.hidden; closePops(); m.hidden = !open; b.setAttribute("aria-expanded", String(open)); }));
  document.addEventListener("click", (e) => { if (!e.target.closest(".c-pop")) closePops(); });
  document.addEventListener("keydown", (e) => { if (e.key === "Escape") { closePops(); root.classList.remove("side-open"); } });
  root.querySelectorAll(".c-new").forEach((b) => b.addEventListener("click", () => { closePops(); newChat(); root.classList.remove("side-open"); }));
  $(".c-attach").addEventListener("click", () => { closePops(); /* open your file input here */ });
  function renderModels() {
    const m = cfg.models.find((x) => x.id === model); $(".c-model-btn .name").textContent = m.name;
    const menu = $(".c-model-menu"); menu.innerHTML = "";
    cfg.models.forEach((x) => {
      const b = document.createElement("button"); b.type = "button"; b.className = "c-pi"; b.setAttribute("role", "menuitemradio"); b.setAttribute("aria-checked", String(x.id === model));
      b.innerHTML = '<span class="txt"><b>' + esc(x.name) + "</b><span>" + esc(x.about) + "</span></span>" + I.tick;
      b.onclick = () => { model = x.id; renderModels(); closePops(); inp.focus(); }; menu.append(b);
    });
  }

  /* Side menu: grouped by day, searchable, delete on hover */
  function group(ts) { const d = new Date(ts), t = new Date(); t.setHours(0, 0, 0, 0); const n = (t - new Date(d.getFullYear(), d.getMonth(), d.getDate())) / 864e5; return n <= 0 ? "Today" : n === 1 ? "Yesterday" : n < 7 ? "Previous 7 days" : n < 30 ? "Previous 30 days" : "Older"; }
  function renderSide() {
    const term = q.value.trim().toLowerCase();
    const items = store.list.filter((c) => c.messages.length && (!term || c.title.toLowerCase().includes(term) || c.messages.some((m) => m.content.toLowerCase().includes(term)))).sort((a, b) => b.ts - a.ts);
    list.innerHTML = items.length ? "" : '<div class="c-none">' + (term ? "No chats match." : "Your chats will show up here.") + "</div>";
    let last = "";
    for (const c of items) {
      const g = group(c.ts); if (g !== last) { list.insertAdjacentHTML("beforeend", '<div class="c-lbl">' + g + "</div>"); last = g; }
      const b = document.createElement("button"); b.type = "button"; b.className = "c-conv" + (c.id === store.active ? " on" : "");
      b.innerHTML = "<span>" + esc(c.title) + '</span><i class="x" title="Delete chat">' + I.trash + "</i>";
      b.onclick = (e) => {
        if (busy) return;
        if (e.target.closest(".x")) { store.list = store.list.filter((x) => x !== c); if (store.active === c.id) store.active = null; save(); render(); setTitle(); return; }
        store.active = c.id; save(); render(); setTitle(); root.classList.remove("side-open");
      };
      list.append(b);
    }
  }
  q.addEventListener("input", renderSide);
  $(".c-open").addEventListener("click", () => root.classList.add("side-open"));
  $(".c-close").addEventListener("click", () => root.classList.remove("side-open"));
  $(".c-scrim").addEventListener("click", () => root.classList.remove("side-open"));
  $(".c-mem").addEventListener("click", () => alert("Open your memories panel here"));

  renderModels(); render(); renderSide(); setTitle(); inp.focus();
})(CONFIG);
```

**Rules for the chat box:**

- The send button is `.liq`, round. The **+**, the icon buttons and every row in the side menu and the menus are full round too. No square corners anywhere in the box except the field's 28 px and the menus' 22 px.
- No pill badges: the plan, the model and the counters are plain text. A model the person cannot use says so in its description line, not in a "PRO" tag.
- No accent-tinted boxes: notices, file chips and memories are grey rows. The accent is for the spark, the caret, the tick and the send button's fill.
- No avatars next to messages, no assistant name above answers, no timestamps on every line.
- Motion stays inside the forbidden list: messages enter with 4 px of travel in 0.2 s, the spark and the caret loop on `transform` and `opacity` only, and there is no scroll-linked animation, no 3D and no hover tilt.
- Copy has no dashes (no en or em dash); write two sentences or use a comma.

## Exceptions to general design-skill rules

Lavis is meant to sit on top of whatever design guidance you use. Where they disagree, these win:

- **The numbers 01, 02, 03 in the hamburger menu are allowed**, even if numbered labels are otherwise banned.
- **The liquid fill and the underlines count as motivated motion.** Both are feedback on hover and focus.
- **The menu is not replaced** by other menu patterns (gooey menus, mega menus and the like).
- **The FAQ roll is allowed** although it takes 0.45 s and moves more than 12 px: it is the answer to a click, not an entrance.
- **The chat box's thinking spark and streaming caret may loop** while an answer is on its way. They animate only `transform` and `opacity` and stop when the answer is done.
- **The side menu of the chat box is a slide-in drawer** on phones. That is the chat layout, not the site menu, which stays the circle reveal.
