# Scroll moments (when the scroll itself performs the concept)

Sometimes the best signature interaction is **scrolling**: a camera moves through the scene, layers part, a route inks itself, a reel slides past. This file covers building that well.

## When to use one (and when not)
- **Only where people arrive to be shown something:** landing, portfolio, product story, launch, the first-visit side of a site (Persuade and Experience surfaces). **Never** in daily-use tools, dashboards, forms or settings (`motion.md` §1, the frequency gate).
- **One scroll moment per page,** named in one sentence before building ("scrolling flies the camera from the classroom door to the board"). If you can't name it, the page doesn't have one. A second heavy stage needs ordinary sections between them, never in the same viewport.
- **The scroll moment *is* the signature interaction.** It must come from the concept (`concepts.md`), not be bolted on. The rest of the page stays quiet so it reads.
- **The visitor stays in control.** No scroll-jacking (never take over or lock the wheel), everything readable at every checkpoint, and content never locked behind the animation.

## The engine (every pattern sits on this)
**One `requestAnimationFrame` loop for the whole page.** Each scroll-driven section computes its own 0–1 progress and writes styles straight to its elements, so nothing goes through framework state while scrolling.

```js
// scroll.js
export const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
export const lerp = (a, b, t) => a + (b - a) * t;
export const range = (v, a, b) => clamp((v - a) / (b - a));            // where v sits inside a window, 0–1
export const easeOut = (t) => 1 - (1 - t) ** 3;
export const smooth = (t) => t * t * (3 - 2 * t);

/** Progress through a tall section whose child is position: sticky. 0 = pin starts, 1 = pin ends. */
export function pinProgress(el) {
  const r = el.getBoundingClientRect(), vh = innerHeight;
  return { p: clamp(-r.top / Math.max(1, r.height - vh)), r, vh };
}

const subs = new Set(); let raf = 0, smoother = null;
export function startScroll({ smoothing } = {}) {                      // call once at app start
  const reduced = matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (smoothing && !reduced) smoother = smoothing();                   // optional, e.g. () => new Lenis({ lerp: 0.09 })
  const loop = (t) => { smoother?.raf(t); subs.forEach((f) => f(t)); raf = requestAnimationFrame(loop); };
  raf = requestAnimationFrame(loop);
  return () => { cancelAnimationFrame(raf); smoother?.destroy?.(); smoother = null; subs.clear(); };
}
/** Run render(p) for one stage, only while it's on screen and only when its progress moved. */
export function drive(section, render) {
  let last = -1;
  const f = () => {
    const { p, r, vh } = pinProgress(section);
    if (r.bottom < 0 || r.top > vh || Math.abs(p - last) < 0.00005) return;
    last = p; render(p, r, vh);
  };
  subs.add(f); return () => subs.delete(f);
}
```
```html
<section class="stage" id="moment" style="height: 440svh" aria-label="…">
  <div class="stage__pin"><!-- everything the scroll moves --></div>
</section>
```
```css
.stage { position: relative; }
.stage__pin { position: sticky; top: 0; height: 100svh; overflow: hidden; }
html, body { overflow-x: clip; }   /* stops sideways scroll WITHOUT creating a scroll container */
```

**Write the choreography as windows of progress**, listed once at the top with one line per beat:
```js
// 0.00–0.18  dust clears   · 0.04–0.50  subject rises   · 0.10–0.50  title resolves   · 0.70–1.00  scene lifts away
const BEATS = { dust: [0, 0.18], rise: [0.04, 0.5], title: [0.1, 0.5], exit: [0.7, 1] };
drive(stage, (p) => { const t = easeOut(range(p, ...BEATS.title)); title.style.opacity = String(t); /* … */ });
```
- **Discrete changes** (a step label, a chapter number) update the DOM only **when the index changes**, never every frame.
- **Smoothing** (Lenis or similar) is optional; turn it off under reduced motion.
- **In-page links** go through the same smoother so they glide.

**Stage lengths:**
- a single pinned beat: **200–450svh**
- a full scroll film: **~600svh**
- use `svh`, not `vh`, so mobile browser bars don't resize the stage mid-scroll

**Pitfalls:**
- Any ancestor with `overflow: hidden | auto | scroll` becomes the scroll container, and the pin stops pinning. Use `overflow-x: clip` on `html, body`.
- A `transform` on an ancestor changes what `sticky` and `fixed` attach to.
- Read every rect first, then write every style, within a frame.
- **Never** put a CSS `transition` on a property the loop writes; the two fight and the motion lags.
- **React/Next:** start the loop once in a top-level effect (a client component); each section subscribes in its own effect via refs; framework state only for discrete steps.

## Pattern 1: the scroll film (a camera move played by the scrollbar)
**Frames, not video.** Seeking a `<video>` on every scroll tick drops under fast scrolling; a decoded frame is just an array index and one `drawImage`.

1. **Make the frames.** 12–20s at 24fps gives **290–480 frames**, at 15–40KB each as WebP.
   - a landscape set ~1600 wide, plus a **portrait set** for phones (a 9:16 crop around the subject, or a second render)
   - `ffmpeg -i move.mp4 -vf "fps=24,scale=1600:-2" -c:v libwebp -quality 72 frames/d/f%03d.webp`
   - **Sources:**
     - a camera path rendered in Blender through our baked scene (`scenes-3d.md`), which looks best
     - a generated video clip (`assets.md`), converted to frames
     - a real filmed move
2. **Load coarse to fine:**
   - the resting frame first
   - then every 32nd, 16th, 8th… frame, about 6 at a time, so a fast scroller always has a neighbour
   - keep `HTMLImageElement`s, not `ImageBitmap`s (480 decoded bitmaps will crash a phone)
3. **Paint the nearest loaded frame** onto a canvas with an object-fit:cover crop that keeps a **focal point** in view. Cap the canvas DPR at 2.
4. **Speed ramps:** map progress → film seconds through `[progress, seconds]` beats with a **monotone cubic** (Fritsch–Carlson), so it never runs backwards.
   - Flat pairs (`[0.25, 10], [0.39, 10]`) are **holds**: the film stops while copy or a card sits on screen.
   - Steep stretches travel.
5. **A poster frame** is the first paint and the reduced-motion and low-end fallback.

## Pattern 2: the layered stage (depth from stills)
**One render cut into transparent layers** that all share the same canvas size, so they stay aligned at every viewport.
- Order far → near: backdrop, subject, midground, foreground, figure, ground. Provide portrait and landscape sets. Near layers carry the detail; the far layer can be small and lossy.
- **One shared crop** (`object-fit: cover` with the same `object-position` on every layer), or they drift apart.
- **Put the title *in* the stack,** between the mid and near layers, so the foreground passes in front of it. That's most of what makes it read as space.
- **Far moves slowly, near moves fast.** Exit multipliers grow from far to near (e.g. 12 → 26 → 44 → 78vh), so the scene tilts away instead of sliding off as one sheet.
- **A title that resolves:** tracking closes from `0.6em` to `0.24em` and blur from 10px to 0 over a window like `[0.08, 0.24]`. Clear `filter` at 0 so the browser stops compositing it.
- **Layer plates** come from check-in 4 (`assets.md`: "layers via edits", plus extra margin so movement never shows an edge).

## Pattern 3: the drawn path (a route, timeline or process that inks itself)
- Each leg is its own `<path pathLength="1" stroke-dasharray="1 1" stroke-dashoffset="1">`, so every leg dashes in the same 0–1 units. A faint dashed "ghost" of the whole route sits underneath.
- `u = range(p, 0.06, 0.92) * legs`; each leg draws in its own slice (`dashoffset = 1 - easeOut(clamp(u - i))`).
- **A marker rides the active leg** at `path.getPointAtLength(path.getTotalLength() * k)`.
- **A counter ticks beside it** (distance, days, solved problems), tied to the leg it belongs to so the number and the line always agree. Use `tabular-nums` and `aria-live="off"`; the step caption uses `aria-live="polite"`.
- **Great for data as life:** a student's learning path, a delivery route, a project's history, a signature being signed.

## Pattern 4: the sideways reel (3–6 items in order)
- Vertical scroll slides a row of cards sideways while pinned (`translate3d(-k * travel)`, with `travel` from the track's layout width, which stays stable while it moves).
- **A focus line** (e.g. 62% of the width): the card nearest it is sharp and full size; others dim (`opacity 1 → ~0.45`) and shrink slightly by distance. Each picture drifts gently against its frame.
- **A counter** (`01 / 04`) plus a thin progress bar in the accent colour.
- **On phones it stacks:** intro above, a narrower track.

## Hand-offs, reveals and big type
- **The apron:** a pinned stage's last (nearest) layer carries a solid block of **the next section's colour** below it (`top: 100%; height: 110vh`), so the stage climbs off with no seam.
- **Set the page ground on `html, body` in the first CSS rule,** so a dark page never flashes white before it paints.
- **Reveals for the sections around a stage must never leave content hidden:**
  - hide only after script runs: `<script>document.documentElement.classList.add('js')</script>` first in `<head>`, and `.js [data-reveal]` hidden
  - reveal once with an IntersectionObserver (`rootMargin: 0 0 -10% 0`); no IntersectionObserver means show everything
  - watch for late-mounted sections with a MutationObserver
  - reduced motion means visible immediately
  - keep entrances short (`motion.md`): 0.5–0.7s ease-out, importance-weighted staggers, and **not on every section**
- **A wordmark that fits exactly** (an edge-to-edge closing word): measure at a probe size and scale to the container. Never guess with `vw`; advance widths differ per font.
  ```js
  function fitText(el) {            // el: inline-block, white-space: nowrap
    const fit = () => { el.style.fontSize = '100px'; const box = el.parentElement, cs = getComputedStyle(box);
      const avail = box.clientWidth - parseFloat(cs.paddingLeft) - parseFloat(cs.paddingRight);
      if (el.offsetWidth) el.style.fontSize = `${(100 * avail) / el.offsetWidth}px`; };
    fit(); document.fonts?.ready.then(fit); new ResizeObserver(fit).observe(el.parentElement);
  }
  ```
  For a tracked wordmark, add `margin-right: -<tracking>` so it looks centred.

## Reduced motion, mobile, performance
- **Reduced motion keeps the mapping:** the visitor drives it with the scrollbar, so it may still move. But **no smoothing, no ambient drift, no blur entrances**; staggers and reveals collapse; film holds still show their copy. If the moment is purely decorative, show the poster or still layers instead.
- **Mobile:** portrait frame and layer sets; check the subject stays in frame (focal points, `object-position`); shorter stages are fine.
- **Performance:**
  - `will-change: transform` on the moving layers only
  - the film canvas DPR at most 2
  - the frame budget lives with the life layer's (`life-and-physics.md` §3)
  - nothing runs while the stage is off screen (`drive` already skips it)

## Check it down the whole scroll
Run the finish gate with scroll checkpoints (`finish-gate.md`):
```bash
node <skill>/scripts/gate.mjs http://localhost:5173/ --stops 0,25,50,75,100     # add stops inside long stages: 30,33,36…
```
It screenshots every checkpoint on desktop and phone and flags a **stuck stage** (a pinned section showing an identical picture at neighbouring checkpoints). **Look at every checkpoint:**
- Did something change?
- Is the subject in frame on the phone?
- Can every line be read over the media?
- Does each hold catch its copy fully in?
- Does the stage hand off with no blank band or seam?
