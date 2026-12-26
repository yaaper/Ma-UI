# Slop audit

Use this in Phase 1. List what you find on each screen.

**Before flagging anything, check it against the identity assets.** A deliberate ornament, frame, handwriting font or unusual colour that carries the project's idea is **not slop**, even if it looks like something on this list.

- In **Keep/Evolve**, flag only items that are not identity assets.
- In **Reimagine**, flag everything, and still tell the user which assets might be worth carrying over.

## Colour and surface
- Purple-to-blue (or rainbow) gradients on backgrounds, buttons and text, with no reason from the concept.
- Pure `#000` / `#fff`, or neutral grey with no hue.
- Grey or black drop shadows on everything; glassmorphism cards stacked on glassmorphism.
- Neon glows, pulsing rings, glossy blobs, or "aurora" backgrounds that mean nothing.
- Dark mode with neon accents that nobody asked for; dark mode made by inverting colours (raised surfaces should get lighter, not darker).
- Big soft shadows on everything; `rounded-2xl` on every box.
- The accent colour on headings, icons, borders and links all at once, when it should mark the one action or idea that matters.
- Light grey text on white that "looks calm" and fails contrast (calculate it).
- Every colour is a raw hex value; no system, no mixing.

## Type
- An AI-default family as the identity font (Inter, Geist, Roboto, Poppins, Montserrat… see `fonts.md`).
- Bold (700) for every heading, with default letter-spacing.
- Too many sizes and weights; random line-heights.
- An UPPERCASE TRACKED EYEBROW above every section.
- Gradient text on many words.
- Emphasis that's just bold, a coloured word or a yellow marker. The highlight should come from the concept (a proofreader's mark, a hand-drawn circle, a change of typeface, an annotation), one idea per site (`craft.md` §4.6).
- Straight quotes and apostrophes in headings and quotes (`"` `'` instead of “ ” ’).

## Layout and components
- Hero → 3-column feature grid of identical cards with icons in rounded squares → testimonials → pricing → link-farm footer.
- Everything centred, every radius large and identical, uneven or random spacing.
- Emoji used as icons, "✨ New" badges, tilted dashboard screenshots floating in space.
- Several CTAs with equal weight.
- **Middot pills:** `Fast · Reliable · Premium` chips, or badge rows joined with `·` / `•`. Metadata goes in a sentence, a caption or a table.
- **Thick coloured left borders** (3–6px) on cards, quotes, alerts or list items. Separate with space and type; quotes get typographic treatment (size, face, hanging quotation marks), plus a real name and a real detail.
- **A line between every section** or list item (`<hr>`, border-bottom). Space, type size and background changes separate; keep lines only where they do a job (tables, forms, ledgers).
- **Decorative numbering:** `01 / 02 / 03` on sections, cards or features that aren't a real sequence.
- **The template furniture:** a "trusted by industry leaders" logo row of made-up names, a testimonial from "Happy Customer", a "Most popular" badge, a testimonial carousel.
- Cards that look clickable and go nowhere; links all pointing to `#`.
- Decoration with no job: floating blobs, random shapes, stock illustrations unrelated to the subject.
- Dashboards: KPI tiles with no hierarchy, generic chart colours, tables with no rhythm.
- Table rows where header, hover, selected and focused states look the same (or nearly the same).
- Buttons with a different corner radius from the inputs and cards around them (square buttons on a rounded UI, or the reverse).

## Right to left
- On Arabic, Persian, Urdu or Hebrew screens, also check every tell in `rtl.md` → "RTL slop tells". A left-to-right layout with the words swapped is the most common RTL slop.

## Motion
- The same fade-up on every element during scroll, with identical timing.
- `transition: all 300ms ease` everywhere, `hover:scale-105` on cards, bouncing arrows, infinite pulses.
- Nothing moves at rest, or everything moves at once.
- No reduced-motion handling.

## Copy
- "Supercharge", "Unlock", "Seamless", "Revolutionize", "Next-gen", "Elevate", "All-in-one".
- Headlines that could belong to any product.
- Template phrases: "In today's fast-paced world", "Whether you're X or Y", "Look no further", "We've got you covered", "Trusted by thousands".
- Three-part slogans ("Fast. Simple. Secure."), sentences stitched together with em dashes.
- Self-praise ("premium", "world-class", "cutting-edge", "best-in-class"). Show quality with a number or a fact; never claim it.
- Buttons that say "Submit", "Click here", "Learn more" instead of naming the result ("Book a table", "Send the list").
- Robotic labels and empty states ("No data available").

## Engineering tells
- Huge hero assets with no poster or still image; layout shifts while fonts and images load (images without `width`/`height` or `aspect-ratio`).
- Animation loops running off screen; canvases at full device pixel ratio; WebGL on low-end phones.

## Measured, not guessed
`scripts/gate.mjs` detects many of these on the rendered page: eyebrow labels, middot pills, thick side borders, decorative numbering, stray section lines, unsized images, straight quotes, template phrases, three-part slogans, hype words, AI-default fonts, contrast, `transition: all`. Run it on the current page in Phase 1, then judge each finding against the identity assets.

## Output format
```
Screen: <name>
  Identity assets (protect): …
  Slop: …  → proposed fix (only after the mode is chosen)
```
