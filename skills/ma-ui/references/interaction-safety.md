# Interaction safety: forms, focus, drags, long text, charts

The concept makes people want to use the page; this file makes sure they **can**. Read it in Phase 6 before building any form, dialog, live value, drag interaction or chart, and again as a checklist in Phase 7.

It adds to the finish standard in `ux-foundations.md` (labels, validate on blur, tap targets, focus ring, button states) and doesn't repeat it. Style everything here in the concept's language, but never drop the behaviour to protect the look.

## 1. Forms and errors

**When to complain**
- Check a field when the user has **typed something and left it**. Not on focus, not on the first keystrokes, not when an untouched field loses focus.
- Rules people need while typing (password requirements, a character limit) show live.
- **Once a field shows an error, re-check it on every input** and clear the message, the styling and `aria-invalid` the moment it's right.
- Empty required fields are reported on submit.

**The submit button**
- **Never disabled because the form is incomplete.** A dead button doesn't say what's missing. Let people press it, then show what to fix.
- Disabled only while the request is in flight (the morph in `microinteractions.md`). Guard the server too: a double click creates one record.

**The errors**
- Each message sits under its field and is tied to it. It says what to do, in the label's words: "Enter the 16-digit number on the front of your card", not "Invalid".
- **Several errors after a submit:** show a summary at the top, move focus to it, and link each line to its field. Keep the messages under the fields too. One error: focus that field.
- **A failed submit keeps everything that was typed** (passwords may be emptied). Never `form.reset()` on an error.
- **A failed save, payment or validation stays on the page** until it's fixed or dismissed. A toast that disappears is only enough for a small action that was rolled back, like a like.

```html
<div role="alert" tabindex="-1" class="error-summary">   <!-- focus this after a failed submit -->
  <h2>Two things to fix</h2>
  <ul><li><a href="#email">Enter an email address</a></li> …</ul>
</div>
<label for="email">Email</label>
<input id="email" type="email" autocomplete="email" aria-invalid="true" aria-describedby="email-error">
<p id="email-error">Enter an email address, like name@example.com</p>
```

**Be forgiving**
- Trim spaces. Accept spaces, hyphens and brackets in phone numbers, cards and codes, and accents, hyphens and apostrophes in names.
- **Never block paste**, least of all in password, confirmation and one-time-code fields (`autocomplete="one-time-code"`).
- Don't ask twice for something already given in the same flow.

**Don't lose work**
- With unsaved edits, ask before leaving, closing or cancelling, and name the choices: "Discard changes" / "Keep editing". Use the router's guard inside the app and `beforeunload` for closing the tab. Never ask when nothing changed.
- **Reversible actions happen at once, with Undo.** Confirm only what can't be undone, and name the thing: "Delete 'Q3 report'?" with "Delete report" / "Keep it", not "Are you sure?" with "Yes" / "No".

**Enter to send** (chat, search, comments): people typing Japanese, Chinese or Korean press Enter to pick a word. Ignore Enter while `event.isComposing`, keep Shift+Enter for a new line, and always have a visible send button.

## 2. Keyboard and screen readers

- **Every control has a name.** Icon-only buttons and links need an `aria-label` that says what they do ("Close", "Open menu"). `×`, `›` and `☰` are drawings, not names. An icon beside visible text gets `aria-hidden="true"`. The gate fails nameless controls (`control-name`).
- **Skip link:** the first Tab stop on any page with a nav: `<a class="skip" href="#main">Skip to content</a>`, off screen until focused.
- **Dialogs, drawers and sheets that block the page:**
  1. focus moves inside when it opens
  2. Tab stays inside, and the page behind can't be reached
  3. Escape closes it (after the unsaved-changes check)
  4. focus returns to the control that opened it, or its nearest neighbour if that's gone

  Native `<dialog>` with `showModal()` does most of this for free. Use it unless the project's component library already has a tested dialog. A concept dialog (a drawer that slides out of a desk, a card that flips open) follows the same four rules.
- **Sticky headers, bars and pinned stages must not cover the focused element.** Set `scroll-padding-top` to the header's height (and `scroll-padding-bottom` for a bottom bar), then Tab through the page and watch.
- **In-app page changes:** move focus to the new page's heading or main area, and update the title.
- **Changes nobody sees happen:** announce them in a `role="status"` element that is already in the page before its text changes. Say a whole phrase, "3 items in cart", not "3". Use `role="alert"` for errors only.
- **Rolling digits** (`craft.md` §5) are strips of 0–9, which a screen reader reads as noise. Put `aria-hidden="true"` on the strips and the real value in visually hidden text beside them.
- **The life layer stays silent.** Idle beats and ambient events are never announced or focusable.

## 3. Every drag has another way

Ma-UI's signature interactions are often physical: drag, swipe, peel, stamp, scrub. Some people can't drag (a tremor, a switch, a head pointer, a trackpad in a moving train). So **anything a drag does must also work with a plain click or tap, and from the keyboard.** These are two separate needs: arrow keys alone don't help someone using only a pointer.

| The interaction | Click or tap | Keyboard |
|---|---|---|
| Drag to reorder | "Move up" / "Move down", or a menu with "Move to…" | The same buttons |
| Drag a card between columns | "Move to…" menu on the card | The same menu |
| Swipe or drag to enter, unlock, confirm | A real button with the result as its label ("Enter", "Check in") | Enter or Space |
| Peel, flip, tear, stamp, open | Click plays the whole motion | Enter or Space |
| Press and hold | A click, then a confirm step | The same |
| Scrub, dial, tune | Click on the track, or − / + buttons | Arrow keys on a real `<input type="range">` |
| Swipe between cards | Previous / Next buttons | The same buttons |
| Swipe to dismiss a sheet | A close button | Escape |

- The other way is **visible**, or appears on focus and on hover. It isn't a hidden shortcut.
- It gives the same result and the same payoff. The click version plays the concept's motion too; it isn't a second-class path.
- If the drag is only play (the badge swings, the paper bends) and nothing depends on it, it needs no alternative.

## 4. Text that doesn't fit

- **Long unbroken strings** (URLs, emails, IDs, hashes, file names) wrap instead of pushing the layout: `overflow-wrap: anywhere` on the text and `min-width: 0` on its flex or grid parent. Never `word-break: break-all` on normal prose.
- **Don't cut off what people need:** names, prices, errors, statuses, button labels. Let them wrap and let the box grow; no fixed heights around text.
- **If you must cut**, the full text is one click, tap or Tab away. A hover-only tooltip doesn't count; phones have no hover.
- **Chips and tags:** the row wraps before the chips shrink. "+4" is a button that shows the other four.
- **Test with:** a 40-character name, a 64-character ID, an email as a heading, a label translated into German, text at 200% zoom.

## 5. Which chart

Choose the chart by **the question it answers**, not by how it looks in the concept. Colours come from the tokens (`craft.md` §1).

| The question | Use | Don't use it when |
|---|---|---|
| How does it change over time? | **Line** | Fewer than about 4 points (show the numbers), or more than about 6 lines (small multiples) |
| Which is bigger? | **Bar**, sorted; horizontal for long labels | More than about 15 bars (use a sortable table) |
| What is it made of? | **Stacked bar**; a donut for 2–5 parts | Parts are close in size, or exact values matter |
| Are we on target? | **Bullet bar**, or the number beside its target | There's no real target. A gauge suits one number, never a row of them |
| Do these two things move together? | **Scatter** | Fewer than about 20 points |
| When or where is it busiest? | **Heatmap** | People need exact values |
| How is it spread out? | **Histogram**; box plot for expert readers | A small sample (show every point) |
| Where do people drop off? | **Funnel** (bars in step order) | The steps aren't a sequence |
| How did we get from A to B? | **Waterfall** | More than about 12 steps |
| What's the exact value? | **A table** | Never wrong; often better than the chart |

- **One number is not a chart.** Make it a big number with its change and its period.
- Avoid 3D charts, word clouds, two different y-axes, and radar charts for people who don't already read them.
- **Bars start at zero.** Lines may not, but then label the axis clearly.
- Label lines and slices directly when there are few; use a legend only when labels don't fit. Name the unit and the period.
- **Colour is never the only difference:** add labels, line styles or shapes.
- Values shown on hover also show on tap and on keyboard focus.
- **Every chart has a sentence and a table:** one line saying what it shows ("Submissions doubled in March"), and the data as a table, visible or one click away.
- Design the **no data, loading and failed** states. An empty axis frame is none of these; a failed chart offers "Try again".
- A concept chart (progress as ink, a leaderboard as magnets) must still pass this section. If it reads slower than a bar, use the bar and put the concept in the frame around it.

## 6. Checklist (Phase 7)

The gate only measures names, labels, tap sizes, contrast and visible focus. Try the rest by hand:

- [ ] Submit each form empty, then with two mistakes: the button works, focus goes to the summary, its links reach the fields, the input is kept, and errors clear as they're fixed
- [ ] Paste into every field, including codes and passwords
- [ ] Leave a half-filled form: it asks. Leave an untouched one: it doesn't
- [ ] Open and close every dialog from the keyboard: focus goes in, stays in, comes back
- [ ] Tab through the whole page: skip link first, nothing focused is hidden behind a sticky bar
- [ ] Do every drag, swipe and hold with single clicks only, then with the keyboard only
- [ ] Put in the long strings from §4 at 390px and 768px
- [ ] Each chart answers a question you can say aloud, and has its sentence, its table and its empty state
