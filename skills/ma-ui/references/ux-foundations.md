# UX foundations and the finish standard

A distinctive look must never cost the basics. People need to **feel safe, understand what they see, and get their task done**, and only then enjoy the beauty. Ma-UI is bold in art direction, type, layout and motion, and **conventional in controls, icons, labels and navigation**.

## Before designing: quality line and structure
- **Write one line that defines quality for this project.** Examples:
  - "a host in a busy market can see what things cost and send the list on WhatsApp in a minute, one-handed"
  - "a principal can see the whole college's progress in five seconds on the staff-room screen"

  Use it to settle every trade-off, and repeat it in the final report.
- **Every section has one job.** List what the site must do and who visits. Cut, merge and rename until each section has one job. A pretty draft can hide a broken structure.
- **Real content first.** Real prices, real numbers, real names, the brand's own photos. "Three icon cards" usually hides the fact that nobody wrote what people actually choose between.

## The principles

| Principle | What it means in practice |
|---|---|
| **Wayfinding** | Every page answers: Where am I? What can I do? Where can I go? What will I find there? How do I get back? Page titles name the place; the current nav item is marked (`aria-current`); the way back is always visible |
| **Navigation** | Nav goes to *places*; actions get their own buttons. Every extra item is one more decision. Labels say where they lead. Familiar icons for familiar ideas |
| **Content** | Separate content types into titled sections. Show the useful 20% first and keep the rest one step away, but never hide what people would pick if they knew it existed. Choose list, grid or table by the content. **Test it with the longest title, two items and two hundred** |
| **Hierarchy** | Decide what matters most and make it the visual anchor. **Squint test:** blur a screenshot; the eye should land on that first |
| **Feedback** | Show status, confirm completion, warn before loss, prevent errors, and explain errors next to the problem with how to fix them |
| **Consistency** | Same thing, same look, same word, same place |
| **Affordance** | Things that are clickable look clickable; things that aren't, don't. No cards that look like links and go nowhere |
| **Craft** | Nothing random: every value is a decision you could defend. The 404, empty states, footer and social share image get the same care as the hero |

## Finish standard
**Type**
- Body ≥16px (17–18px reads better). Nothing people must read under 12px.
- Line height tightens as size grows: body 1.45–1.5, headings 1.05–1.2, display ~1.0. (RTL scripts: `rtl.md`.)
- Body measure 45–75 characters (`max-width: 65ch`). `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs.
- Two weights per screen is plenty. `tabular-nums` where digits line up.
- **Real quotes and apostrophes** (“ ” ‘ ’), not straight ones.

**Spacing and layout**
- One spacing scale (4, 8, 12, 16, 24, 32, 48, 64, 96, 128, 160).
- **Space inside a group is clearly smaller than space between groups.**
- Everything aligns to a shared edge, a deliberate centre, or a grid.
- At least a 16px side gutter on phones.

**Colour**
- Tokens named by job (`--text`, `--text-muted`, `--bg`, `--surface`, `--line`, `--accent`, `--danger`); no raw hex inside components.
- **Never carry meaning with colour alone** (add an icon, a label or a pattern).
- Contrast is **calculated**, not eyeballed: 4.5:1 body, 3:1 large text, UI parts and focus rings.
- **The accent marks the one action or idea that matters on a screen.** Headings, icons, borders and links are not all the accent; count where it's used.
- **Dark mode is designed, not inverted:** raised surfaces get lighter than the base, not darker.

**Shape**
- About three radius sizes plus a full pill, or square corners everywhere.
- Nested corners are concentric: inner radius = outer radius − padding.

**Controls and forms**
- Every control has **default, hover, pressed, focus-visible, disabled and loading** states. The focus ring is visible on every background. `cursor: pointer` on everything clickable. Tap targets ≥44×44px.
- Labels sit above fields and stay visible; placeholders show format only.
- Correct `type`, `inputmode` and `autocomplete`.
- **Validate on blur** and keep what was typed. Put the error next to the field and say how to fix it.
- **A submitting button shows progress** ("Sending…" or a morph, see `microinteractions.md`), **keeps its width**, and **can't be pressed twice**. Success is confirmed.

**Copy**
- Short, concrete, in the brand's voice. **Buttons name the result** ("Book a table", "Send the list"), never "Submit" or "Click here".
- No "Oops"; no exclamation marks outside a real celebration.
- One capitalisation style per element type (sentence case by default).
- **Show quality, never claim it:** a number or a fact beats "premium" or "world-class".

**Images and icons**
- One treatment for all images (palette, crop, style).
- `width`/`height` or `aspect-ratio` on every image, so nothing jumps. Modern formats.
- One icon family, with stroke weight matched to the text beside it.

**Finishing touches**
- favicon, `theme-color`, `::selection` colour
- a styled `:focus-visible` ring
- **a social share image**: designed like the hero, and the idea must still read at thumbnail size (check it at ~160px wide)
- a designed 404
- no horizontal scroll at 390px; readable at 200% zoom
- reduced motion respected

## The final report (Phase 7) includes
- the **quality line**, and how the build meets it
- the **fonts and why** (one line each)
- the **colour tokens with their calculated contrast ratios**
- **what was removed or fixed** (slop tells, gate findings)
- the **motion plan** (moments → picks), and anything you assumed
