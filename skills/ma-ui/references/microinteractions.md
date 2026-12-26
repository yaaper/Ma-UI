# Microinteractions: a menu, not a checklist

This is a **catalogue to choose from**. A good site uses *some* of these, chosen for its real moments, and leaves the rest alone. **Never apply them all,** and never add one without a named moment it serves. How each one moves (easing, durations, choreography, gestures) is governed by `motion.md`.

## How to choose (do this every project)

1. **List the real moments.** From the routes, components and data, write down what people actually *do* and what the system does back:
   - save, submit, delete, undo
   - sort, filter, search
   - open a card or detail, step through a wizard, switch tabs
   - add to cart or collection, toggle, like
   - load, error, empty, success, first visit
2. **Tag each moment:**
   - **frequency:** 100+/day, tens/day, occasional, rare
   - **surface:** Operate (tools, dashboards), Read (content), Persuade (landing, marketing), Experience (immersive)
   - **stakes:** reversible or not
   - **wait:** instant, under 400ms, or seconds
3. **Find candidates** whose *Moment* line matches. Most moments have 0–2 candidates.
4. **Filter:**
   - **Frequency:** the frequency gate (`motion.md` §1). 100+/day and keyboard actions get nothing, or press feedback at most.
   - **Surface:** each entry says where it belongs. Playful and attention devices don't go in Operate tools.
   - **Stakes:** no optimistic UI for payments or irreversible actions.
   - **Budget, per screen:** at most **one attention device** (stage the focus, a highlighted option, a shake) and at most **one delight moment**, which lives at the rare tier.
   - **Peak-end:** spend the richest motion on the **success and ending moments** (finishing a task, a first win, a completed flow), not on navigation.
5. **Translate each pick into the concept.**
   - **Smart board:** the success pulse becomes a marker tick; fly-to-target becomes a magnet snapping onto the board.
   - **Ledger:** the check draws like a pencil stroke.
   - **Flight:** undo becomes "returned to gate".

   A recipe in the concept's language reads as design; a stock recipe reads as a library.
6. **Write the motion plan** and show it to the user, inside the Round A pitch or the Evolve upgrade list. They can strike anything.

```
| Moment                  | Freq / surface    | Pick                         | In the concept's language       | Why                                   | Reduced motion        |
|-------------------------|-------------------|------------------------------|---------------------------------|---------------------------------------|-----------------------|
| Save profile (≈800ms)   | occasional / Op.  | Morph button → spinner → ✓   | marker draws the tick           | wait > 400ms; shows it worked         | spinner → ✓, no draw  |
| Sort leaderboard        | tens/day / Op.    | Animated reorder (FLIP)      | names rewritten into new slots  | people track who moved                | instant reorder       |
| Open command menu (⌘K)  | 100+/day / Op.    | none                         |                                 | frequency gate                        |                       |
```

Typical sizes: a dashboard ends up with **~5–10 picks**, a landing page with **~6–12**. If the plan grows past that, it's decoration; cut it.

---

## The catalogue

Each entry has: **Moment** (when it fits) · **Skip** (when not) · **Where** (allowed tiers and surfaces) · **Recipe**.

### A. Feedback and perceived speed

**Press feedback**
- **Moment:** any button or pressable card.
- **Skip:** never; it's the baseline.
- **Where:** all tiers and surfaces.
- **Recipe:** `:active` `scale(.97–.99)`, 100–160ms, spring back. On touch it's the only hover-equivalent.

**Morph: button → spinner → check**
- **Moment:** a submit or save whose response takes **more than ~400ms**.
- **Skip:** instant actions (it would just flash), and high-frequency actions.
- **Where:** occasional; all surfaces.
- **Recipe:** the same button morphs (width to a circle, label to a spinner, then a ✓). Never swap in a separate spinner. Keep the button's footprint, so the layout doesn't jump. Return to rest after ~1.2s.

**Success pulse / the check draws**
- **Moment:** completing meaningful work (saved a document, finished a step, sent a message).
- **Skip:** autosave, toggles, anything 100+/day.
- **Where:** occasional or rare; all surfaces.
- **Recipe:** the ✓ path draws (`stroke-dashoffset`, ~300ms) plus one soft pulse (`scale 1 → 1.04 → 1`, or a ring that fades out). One pulse, never a loop.

**Optimistic update (Doherty threshold: respond in under 400ms)**
- **Moment:** small reversible writes: like, star, toggle, rename, reorder.
- **Skip:** payments, deletes without undo, anything the server often rejects.
- **Where:** any tier; Operate and Read.
- **Recipe:** update the UI immediately (`128 → 129` and the filled heart). On failure, roll back and say so in a toast. Never show a spinner for these.

**Labour illusion**
- **Moment:** real work that takes **2–10s** (search across sources, generation, price comparison, imports).
- **Skip:** fast operations. **Never fake a delay to look busy.**
- **Where:** occasional; all surfaces.
- **Recipe:** show the actual steps or sources as they progress ("Checking 6 airlines… 4/6"), with partial results as soon as possible.

**Skeleton screen**
- **Moment:** content loading for **more than ~300ms** whose layout is known.
- **Skip:** loads under 300ms (it flashes; show nothing, or keep the old content); unknown shapes (use a small inline progress indicator instead).
- **Where:** all tiers.
- **Recipe:** the skeleton **matches the real layout exactly**, so nothing shifts when content arrives. A subtle shimmer at most, and none under reduced motion.

**Rolling digits / count-up**
- **Moment:** a number that **changes because of an action or a data refresh** (a balance, a total, a KPI after a filter).
- **Skip:** every mount or re-render; tables full of numbers; 100+/day views.
- **Where:** occasional; Operate and Persuade.
- **Recipe:** only the changed digits roll, in the direction of change, over 400–800ms, with `font-variant-numeric: tabular-nums` so the width never jiggles.

### B. Continuity (keep people oriented)

**Same-element expansion (shared element)**
- **Moment:** a card that opens into its detail, a thumbnail into a viewer, a list item into a page.
- **Skip:** unrelated navigation; very long lists (measuring every item is too costly).
- **Where:** occasional; all surfaces.
- **Recipe:** the tapped element itself grows into the next view, keeping the same image and title, using FLIP, the View Transitions API, or a shared `layoutId`. Closing returns it to the same spot.

**Slide direction**
- **Moment:** steppers, wizards, carousels, back and forward within a flow.
- **Skip:** top-level navigation that has no order.
- **Where:** occasional; all surfaces.
- **Recipe:** forward enters from the inline-end side (right in LTR), back from the start side (`motion.md` §4; `rtl.md` mirrors it).

**Sliding tab / segment indicator**
- **Moment:** tab bars and segmented controls switched with the pointer.
- **Skip:** keyboard switching should be instant; skip it on tabs switched 100+/day.
- **Where:** tens/day; all surfaces.
- **Recipe:** one indicator element animates **position and width together**, 150–250ms, ease-out. Never fade between two separate highlights.

**Animated reorder (FLIP)**
- **Moment:** sorting, filtering, ranking changes, items moving between groups.
- **Skip:** virtualized or very long lists (more than ~50 visible rows: crossfade instead); keyboard-triggered sorts in power tools.
- **Where:** tens/day or occasional; Operate.
- **Recipe:** record positions, reorder, then animate the differences (200–300ms). Entering and leaving rows fade.

**Drag reflow**
- **Moment:** user-reorderable lists, boards and grids.
- **Skip:** never, when drag exists at all.
- **Where:** all.
- **Recipe:** **other items move out of the way while dragging** (not after the drop). The dragged item follows the pointer 1:1 and settles with a spring (`motion.md` §5).

**Animated undo**
- **Moment:** a delete or archive with undo.
- **Skip:** irreversible actions (use a confirmation instead).
- **Where:** occasional; Operate.
- **Recipe:** the item leaves (collapsing its height, siblings closing the gap), a toast offers Undo, and undo brings it **back to the same spot** with the reverse motion.

**Fly to target (change blindness)**
- **Moment:** add to cart, save to a collection, bookmark, send to a queue, where the destination's counter is far from the action.
- **Skip:** when the destination is right next to the button; high-frequency actions.
- **Where:** occasional; Persuade and Read (shops, content).
- **Recipe:** a small copy of the item travels along an arc to the destination (~400–600ms), and the destination's badge bumps once. A quiet change in a corner otherwise goes unseen.

### C. Attention (at most one of these per screen)

**Stage the focus**
- **Moment:** a modal, a focused edit, a critical confirmation, an onboarding step.
- **Skip:** non-blocking popovers and toasts.
- **Where:** occasional; all surfaces.
- **Recipe:** the background steps back (dims, plus a slight blur or desaturation) while the focused element stays crisp. This replaces "everything is loud".

**Von Restorff (one stands out)**
- **Moment:** a recommended plan, the primary choice in a set, the one new item.
- **Skip:** when everything "stands out", which means nothing does.
- **Where:** all surfaces; one per view.
- **Recipe:** one element differs in one or two properties (colour, size, a badge, the frame), and the rest stay quiet.

**Exaggeration (error shake)**
- **Moment:** a wrong password or PIN, an invalid entry that needs a second look.
- **Skip:** validation shown while typing; repeated errors (shake once).
- **Where:** occasional; all surfaces.
- **Recipe:** a short horizontal shake (3–4 oscillations, ±6px, ~300ms) on the field or lock, plus a clear message. Under reduced motion, colour and text only.

**Anticipation (a small wind-up)**
- **Moment:** signature interactions and playful moments: launching something, sending, a big reveal.
- **Skip:** Operate tools, anything frequent.
- **Where:** rare; Persuade and Experience.
- **Recipe:** a 60–120ms counter-move (pull back 2–4px, or scale .97) before the main move.

**Squash and stretch**
- **Moment:** playful brands: toggles, segmented pills, bouncing counters, mascots.
- **Skip:** serious or enterprise tools; anything carrying data.
- **Where:** rare to occasional; Persuade and Experience.
- **Recipe:** a slight scale along the motion axis while moving (≤8%), with volume roughly preserved; a little squash on impact.

### D. Craft details

**Icon crossfade with scale + blur**
- **Moment:** icon state changes (copy → copied, like → liked, play → pause).
- **Skip:** none, if the icon changes at all.
- **Where:** all.
- **Recipe:** the outgoing icon scales to ~.8, blurs 2–4px and fades as the incoming one does the reverse (~200ms). A hard swap looks like a glitch; a blur reads as a morph.

**Icon morph (shape into shape)**
- **Moment:** hamburger ↔ close, plus ↔ minus, play ↔ pause.
- **Skip:** complex icons (use a crossfade instead).
- **Where:** all.
- **Recipe:** animate the strokes themselves, e.g. two bars rotating ±45° into an ✕, 200–300ms.

**Masked reveal**
- **Moment:** hero media, a feature image arriving, a section's key visual on landing pages.
- **Skip:** product UI; repeated reveals on every section.
- **Where:** once per view; Persuade and Experience.
- **Recipe:** reveal with a moving mask (`clip-path: inset()` wipe, or a shape) plus a slight scale settle, instead of a plain fade.

**Magnetic button**
- **Moment:** 1–2 primary CTAs on marketing pages.
- **Skip:** dense UI, lists, anything on touch.
- **Where:** Persuade and Experience; desktop with a fine pointer only.
- **Recipe:** the button leans toward the cursor with a spring, **max offset ~10px**, and returns on leave.

**Cursor spotlight / glow**
- **Moment:** hero cards, feature panels and primary CTAs on marketing pages.
- **Skip:** data tables, forms, dense UI.
- **Where:** Persuade and Experience.
- **Recipe:** `craft.md` §4.2 (lerped radial glow).

**Expanding icon button**
- **Moment:** icon-only actions with room to grow (`+` → `+ New project`).
- **Skip:** toolbars where neighbours would jump.
- **Where:** all.
- **Recipe:** the label expands on **hover *and* `:focus-visible`** (keyboard users need it too), 150–200ms, width and opacity.

**Gesture set: rubber band · fling · scroll snap**
- **Moment:** sheets, carousels, drawers, swipeable cards.
- **Where:** wherever the gesture exists.
- **Recipe:** `motion.md` §5. A flicked carousel lands on a whole card; a quick flick dismisses even with little distance; dragging past the end resists, then springs back.

**Stagger**
- **Moment:** a group entering for the first time (a hero, onboarding, first load of a dashboard's cards).
- **Skip:** frequent views, menus, rows.
- **Where:** occasional or rare.
- **Recipe:** `motion.md` §4 (importance-weighted, non-uniform, ≤300ms total in product UI).

**Interruptible everything**
- Not a pick, but a property of every pick: anything that animates **retargets from its current state** when the user changes their mind (`motion.md` §3).

### E. Decision principles (they shape choices, not animations)
- **Fitts's law:** frequent and important targets are big and close; small far targets are for rare or destructive actions. The gate checks the 44px minimum.
- **Hick's law:** cut choices. A menu of 8 becomes 3 plus "More"; progressive disclosure over walls of options.
- **Peak-end rule:** people remember the best moment and the ending. Invest in success states, completion and the last screen of a flow.
- **The frequency rule:** the more often something is used, the less it should animate (`motion.md` §1).

---

## Component vocabulary (name things exactly)

Use exact names in plans, pitches and code; vague names produce vague UI. Choose the component **for its job**. AI tools overuse modals, toasts, carousels and badges, and use hamburger menus on desktop.

| Component | Job | Don't use it for |
|---|---|---|
| **Bottom sheet** | Contextual detail or actions rising from the bottom (mobile) | Desktop primary content |
| **Drawer** | A side panel for navigation, filters or details, keeping the page behind | Critical confirmations |
| **Modal dialog** | A blocking decision or focused task over a dimmed page | Information that could be inline |
| **Toast** | A brief, non-blocking status ("Copied", "Saved", plus Undo) | Errors that need action |
| **Mega menu** | Large navigation with many grouped links | Small sites |
| **Popover** | A small panel anchored to a trigger, on click | Long content |
| **Tooltip** | A short label on hover or focus | Essential information (unreachable on touch) |
| **Hamburger menu** | Collapsed navigation on small screens | Desktop with room for real nav |
| **Accordion** | Show or hide sections (FAQs, settings groups) | Content everyone needs |
| **Stepper** | ± a count, or progress through ordered steps | Unordered choices |
| **Segmented control** | Switch between 2–5 views or modes | Many options (use tabs or a select) |
| **Toggle switch** | An on/off setting that applies immediately | Choices that need a Save |
| **Carousel** | Browsing a few related items sideways | Hiding important content |
| **Range slider** | Picking a value or min–max range (best with a histogram) | Precise numbers (add an input) |
| **Chips** | Filters, tags, quick choices | Primary actions |
| **Breadcrumbs** | The path back up a hierarchy | Flat sites |
| **Skeleton screen** | A loading placeholder shaped like the content | Unknown layouts |
| **Pagination** | Numbered pages for long result sets | Feeds (use incremental loading) |
| **Badge** | A count or status on an icon or item | Decoration |
| **Empty state** | What to do when there's nothing yet, with one action | A blank area |
