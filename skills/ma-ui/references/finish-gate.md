# Finish gate (automated checks before showing the user)

The self-check list in `SKILL.md` is judgement; this gate is **measurement**. `scripts/gate.mjs` opens the page in headless Chrome, scrolls through it so lazy content and reveals mount, and checks what eyes miss. It counts rounds, so fixing loops for real but still ends.

## Run it
```bash
# once, if the project doesn't have it: npm i -D puppeteer-core  (or install it in a scratch folder and run from there)
node <skill>/scripts/gate.mjs <page.html | http://localhost:PORT/path>          # desktop 1440x900 + tablet 768x1024 + phone 390x844 (+ a 320 walk)
node <skill>/scripts/gate.mjs http://localhost:5173/ --login .ma-ui/login.json  # pages behind a login
node <skill>/scripts/gate.mjs … --stops 0,10,20,…,100 --wait 900   # more scroll checkpoints (long films / several stages)
node <skill>/scripts/gate.mjs … --reset      # start counting rounds again (a new build)
node <skill>/scripts/gate.mjs … --json       # machine-readable
```
- **Local only:** a file, or `localhost` / `127.0.0.1` / `*.localhost` / `*.test`. It never opens a public site.
- **Login file:** a JSON list of steps: `[{"goto":"http://localhost:5288/#/login"},{"type":["input[type=text]","admin"]},{"type":["input[type=password]","demo12345"]},{"key":"Enter"},{"wait":2000}]`. Never commit real credentials.
- **Outputs:**
  - screenshots in `.ma-ui/gate/`: the top of the page at each width, plus **scroll checkpoints** (`1440-000.png … 1440-100.png`, `768-000.png …`, `390-000.png …`; default 0/25/50/75/100%). **Look at them in order**: the gate measures, but it doesn't judge beauty, and a page can look perfect at the top and be broken three screens down.
  - the round state in `.ma-ui/gate.json`
- **Exit codes:**
  - `0`: no FAIL
  - `2`: FAILs left with rounds remaining; fix them and run again
  - `3`: rounds used up (default 3); report what's left to the user instead of looping
  - `1`: error

## What it checks

The tablet width checks layout only (overflow, collisions, control names, stuck stages, screenshots); the document, contrast, motion, copy and keyboard checks run once, at desktop width.

| Id | Level | What |
|---|---|---|
| `overflow`, `overflow-320` | FAIL | Page wider than the screen at 768, 390 or 320px (names the culprits) |
| `tap-size` | FAIL | Phone targets under 44×44px (inline links in running text are exempt) |
| `collide` | FAIL | Interactive targets overlapping on the phone or tablet |
| `control-name` | FAIL | Buttons and links with no accessible name (an icon button without `aria-label`, a link around an image with empty alt). Checked at every width, so a phone-only menu button counts too (`interaction-safety.md` §2) |
| `lang`, `viewport-meta`, `h1` | FAIL | Document basics |
| `img-alt`, `img-broken`, `label` | FAIL | Images without alt, broken images, form fields without labels |
| `contrast` | FAIL | Text below WCAG AA on solid backgrounds (text over images or gradients is skipped; check it by eye) |
| `transition-all` | FAIL | `transition: all` anywhere (`motion.md` §2) |
| `copy-slop`, `copy-emoji` | FAIL | Hype words or emoji in headings and buttons |
| `console-error` | FAIL | JS errors, failed resources |
| `reduced-motion-loops` | FAIL | Infinite CSS animations still running under `prefers-reduced-motion` |
| `tab-invisible` | FAIL | Keyboard stops landing on invisible elements |
| `rtl-dir`, `rtl-tracking` | FAIL | RTL page without `dir`, or letter-spacing on Arabic/Hebrew (`rtl.md`) |
| `stuck-stage` | FAIL | A pinned (sticky) stage looks identical at neighbouring scroll checkpoints: not pinning, loop not running, or frames not loaded (`scroll-moments.md`) |
| `font-fallback` | FAIL | The h1 or body font is declared with `@font-face` but never loaded, so text falls back to a system font |
| `first-paint-flash` | FAIL | A dark page whose `html`/`body` have no dark ground, so it flashes white before painting |
| `video-broken` | FAIL | A visible video that failed to load |
| `font-not-loaded` | WARN | The h1 or body font has no `@font-face` at all (only shows if the visitor has it installed) |
| `video-not-ready` | WARN | A visible video still not playable after scrolling through |
| `hotlinked` | WARN | Images, videos or fonts loaded from other sites (common font CDNs excepted); download them into the project before shipping |
| `copy-tells`, `copy-slogan` | WARN | Template phrases ("In today's fast-paced world", "Whether you're X or Y"…) and three-part slogans ("Fast. Simple. Secure.") |
| `eyebrow` | WARN | Small uppercase tracked labels sitting above headings (2 or more) |
| `middot-pills` | WARN | "Label · Label · Label" rows |
| `side-border` | WARN | Thick (3–9px) coloured left borders on cards, quotes or alerts |
| `decor-numbers` | WARN | "01 / 02 / 03" labels outside a real ordered list |
| `stray-lines` | WARN | Lines between sections (`<hr>`, section borders) used as scaffolding |
| `img-unsized` | WARN | Images without `width`/`height` or `aspect-ratio` (layout shift) |
| `straight-quotes` | WARN | Straight quotes in headings and quotes (use “ ” ‘ ’) |
| `title`, `heading-skip` | WARN | Empty title, heading levels skipped |
| `scale-0` | WARN | `@keyframes` entrance from `scale(0)` |
| `loop-on-control` | WARN | An infinite animation on a button, link, input or table cell (loops belong to the life layer) |
| `ai-default-font` | WARN | Display font is an AI default (fine only if the user chose it at check-in 3) |
| `copy-slop-body` | WARN | Hype words in body copy |
| `empty-area` | WARN | A section that is more than 80% nothing (airy is fine; empty is not) |
| `hidden-at-rest` | WARN | Text still invisible after scrolling through (a reveal that never fired, or a closed menu) |
| `focus-style` | WARN | Keyboard stops with no visible outline or ring |
| `reduced-motion-raf` | WARN | A requestAnimationFrame loop still running under reduced motion (fine only if it renders a still scene on demand) |
| `no-js` | WARN | Under 30% of the text renders without JavaScript (normal for apps, a problem for landing pages) |

## How to use the result
1. Fix every FAIL that's a real problem, then run again. Don't "fix" a FAIL by hiding things from the checker.
2. Read every WARN. Fix the true ones; for intentional ones (the user chose that font; a scene canvas renders on demand), say so in the report.
3. Open the screenshots and compare them with the self-check in `SKILL.md`: identity assets, concept reach, life, legibility.
4. **Out of rounds?** Stop and list the remaining FAILs for the user with a one-line reason each.

The gate doesn't replace looking. It can't see whether the concept works, whether a stagger reads as a wave, or whether a 3D scene hits its frame budget (use the `scenes-3d.md` testing loop for that).
