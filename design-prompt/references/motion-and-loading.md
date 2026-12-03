# Motion: whether, what, how fast, and how to wire it

Read this when the design involves motion beyond a hover state, or when deciding what to
put in the dependency block. §0 decides whether a thing should animate at all, §10–§12 hold
the values that decide how it feels, §13 names the effects so the document can be short, and
§1–§9 cover the stack, the GSAP and ScrollTrigger recipes, and the loading strategy that
keeps a media-heavy page fast.

## Contents

0. [Should it animate at all](#0-should-it-animate-at-all)
1. [Choosing the animation stack](#1-choosing-the-animation-stack)
2. [Tailwind and GSAP — one owner per property](#2-one-owner-per-property)
3. [GSAP in React — the only correct setup](#3-gsap-in-react)
4. [ScrollTrigger recipes](#4-scrolltrigger-recipes)
5. [Text reveals with SplitText](#5-splittext)
6. [Smooth scrolling](#6-smooth-scrolling)
7. [Reduced motion, and a visitor-facing toggle](#7-reduced-motion)
8. [Lazy loading and load order](#8-lazy-loading)
9. [What is cheap to animate and what is not](#9-performance)
10. [The values: easing, duration, distance](#10-the-values)
11. [Physicality — springs, origins, and press feedback](#11-physicality)
12. [Interruptibility](#12-interruptibility)
13. [Naming the effect](#13-naming-the-effect)
14. [Gestures and drag](#14-gestures-and-drag)

---

## 0. Should it animate at all

Decide this before choosing a stack, because the honest answer is often no and a stack
chosen first tends to justify itself.

**The governing variable is how often the visitor sees it.** The more times a motion plays
in a session, the shorter and quieter it has to be, until it disappears.

| How often the visitor sees it | Decision |
|---|---|
| Every few seconds — a keyboard shortcut, a command palette, a tab switch in an app shell | **No animation at all.** |
| Many times a session — hover states, list navigation, filter chips | Reduce to a colour or opacity change under 150ms. No movement. |
| Occasionally — modals, drawers, toasts, accordions | Standard treatment. The values in §10. |
| Once per visit — a scroll reveal, a hero entrance, an onboarding step, a success state | Delight is legitimate here. This is where a landing page lives. |

**This is why a marketing page may animate more lavishly than an app, and it is not a double
standard.** A hero entrance plays once. A 900ms masked line reveal is correct there and would
be intolerable on a dropdown the user opens forty times an hour. Read §10's duration table
with that split in mind: interface response is capped hard, editorial motion is not.

**Never animate a keyboard-initiated action.** Someone using a shortcut is optimising for
speed, and motion in that path makes the interface feel slower than doing nothing at all.

**A motion needs a reason that is not "it looks good".** The defensible reasons: it orients
the visitor in space, it signals a state change, it explains a relationship, it acknowledges
an input, or it softens a change that would otherwise be jarring. Decoration is a valid
reason exactly once per page — the signature moment — and SKILL.md's MOTION dial is where
that budget is set.

**Motion has a personality and it must match the page's.** A page selling precision
instruments moves crisply and briefly; a page selling a music festival can overshoot and
bounce. Pick the character once, in the prompt, and state it in one clause — *crisp and
fast*, or *soft and weighted*, or *springy* — then let every value in §10 follow from it.
Mixed character reads as two people having built the page.

---

## 1. Choosing the animation stack

Do not put an animation library in every prompt. A single static hero with a fade-up on
load does not need 70 KB of JavaScript, and the dependency shows up in the bundle whether
it earns its place or not. Choose by what the design actually does:

| The design needs | Use | Add to deps |
|---|---|---|
| Hover states, focus rings, colour and shadow transitions | Tailwind `transition-*` | nothing |
| One-shot entrance on load, fixed delays | CSS `@keyframes` + a stagger ladder | nothing |
| Reveal when a block scrolls into view, fire once | CSS class toggled by `IntersectionObserver` | nothing |
| Anything tied to scroll *position* — scrubbed timelines, pinned sections, parallax layers, progress bars, horizontal scroll | **GSAP + ScrollTrigger** | `gsap`, `@gsap/react` |
| Per-character or per-word text reveals | GSAP **SplitText** | `gsap`, `@gsap/react` |
| Layout animation, shared element transitions, drag gestures, React-idiomatic variants | **`motion/react`** (Framer Motion) | `motion` |
| Page-level smooth scroll with scroll-linked motion | **ScrollSmoother** (ships with GSAP) or `lenis` | `gsap` or `lenis` |

**Licensing, since this used to be a real constraint:** GSAP is now 100% free for
commercial use, and that includes every plugin that used to be behind Club GSAP —
SplitText, MorphSVG, ScrollTrigger, ScrollSmoother, DrawSVG, and the rest. No licence
key, no membership, no auth token. Specify plugins freely; older advice about paid tiers
is out of date.

**Do not mix GSAP and Motion on the same element.** Both are legitimate; using both on one
component means two systems writing the same inline styles. Pick per project: GSAP when
scroll choreography is the centre of the design, Motion when the work is component state
and gestures.

## 2. One owner per property

GSAP writes inline styles, and inline styles beat Tailwind classes. So an element carrying
`transition-transform duration-700` that GSAP also animates will stutter — Tailwind's
transition fights GSAP's per-frame writes.

The rule: **each property has exactly one owner.** If GSAP animates `transform` and
`opacity` on an element, that element gets no `transition-transform`, no `transition-opacity`,
and no `animate-*` utility. Tailwind still owns everything static — layout, colour, type,
spacing, borders — and may own `transition-colors` on the same element, since GSAP is not
touching colour.

State this explicitly in the prompt when both are present. It is not obvious, and the
resulting jitter reads as a performance problem rather than a specificity conflict.

## 3. GSAP in React

There is one correct setup and several that leak. Specify this shape:

```tsx
import { useRef } from "react";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { useGSAP } from "@gsap/react";

gsap.registerPlugin(ScrollTrigger, useGSAP);

export function Section() {
  const root = useRef<HTMLDivElement>(null);

  useGSAP(() => {
    gsap.from(".reveal", {
      y: 28, opacity: 0, duration: 0.8, ease: "power3.out",
      stagger: 0.08,
      scrollTrigger: { trigger: root.current, start: "top 78%", once: true },
    });
  }, { scope: root });

  return <div ref={root}>…</div>;
}
```

Four things this gets right, all of which are worth stating in the prompt because a
builder left to improvise usually gets at least one wrong:

**`useGSAP()` from `@gsap/react`, never a bare `useEffect`.** Every animation,
ScrollTrigger and SplitText instance created inside the hook is collected and reverted
automatically when the component unmounts. Hand-rolled `useEffect` setups leak
ScrollTriggers that keep firing against detached nodes.

**It survives Strict Mode.** React 18 mounts twice in development. `useEffect` without
cleanup produces two sets of triggers and animations that visibly double up; `useGSAP`
handles the teardown.

**`{ scope: root }`** makes every selector string inside the hook resolve within that
ref rather than the whole document. Without it, `".reveal"` matches every `.reveal` on the
page and one component animates another's children.

**`contextSafe`** wraps any animation created in an event handler rather than on mount, so
it is tracked for cleanup too: `const onClick = contextSafe(() => gsap.to(...))`.

Register plugins once, at module scope, not inside the component.

**The plain `IntersectionObserver` reveal path needs the same teardown, and it is the one to get right — it is the default for below-fold reveals (§1), and a single reusable wrapper usually carries every section on the page.** The observer is created in a `useEffect`, and React 18 mounts every component twice in development, which is the mode Lovable's and AI Studio's preview panes run in. Two mounts with no cleanup leaves two observers watching the same nodes, so each section plays its entrance and then plays it again — the double-load that reads as a stutter or glitch, and it shows on *every* section at once because they share the wrapper. Return the disconnect from the effect, and `unobserve` each element once it has revealed so it is neither held for the life of the page nor able to re-fire:

```tsx
useEffect(() => {
  const io = new IntersectionObserver((entries) => {
    entries.forEach((e) => {
      if (!e.isIntersecting) return;
      e.target.classList.add("in");
      io.unobserve(e.target);          // revealed once — stop watching it
    });
  }, { threshold: 0.15, rootMargin: "0px 0px -10% 0px" });
  const els = document.querySelectorAll("[data-reveal]");
  els.forEach((el) => io.observe(el));
  return () => io.disconnect();          // the missing line that double-fires in dev
}, []);
```

This is the non-GSAP mirror of the double-up `useGSAP` prevents above — the only difference is that here the teardown is written by hand rather than handled by the hook.

## 4. ScrollTrigger recipes

Specify these with real values. `start` and `end` use the syntax
`"<trigger position> <viewport position>"`, so `"top 78%"` means "when the top of the
trigger reaches 78% down the viewport".

**Reveal on enter, once.** The workhorse. Prefer this over an `IntersectionObserver` when
GSAP is already present.

```js
scrollTrigger: { trigger: el, start: "top 78%", once: true }
```

`once: true` matters — without it the element re-animates every time it re-enters, which
reads as a glitch on a long page.

**Scrubbed to scroll position.** Motion follows the scrollbar instead of playing on a
timer. `scrub: 1` adds a one-second catch-up so it feels weighted rather than glued.

```js
scrollTrigger: { trigger: el, start: "top bottom", end: "bottom top", scrub: 1 }
```

**Pin a section while its content advances.** The signature editorial move.

```js
scrollTrigger: { trigger: section, start: "top top", end: "+=180%", pin: true, scrub: 0.6 }
```

State the `end` distance explicitly — it decides how long the reader is held. `+=100%` is
one extra viewport of scrolling.

**A pin, and every `position: sticky`, resolves against the nearest scroll container — so
check no ancestor accidentally became one.** `overflow-x: hidden` on a wrapper (very often
`#root`, from the habitual global reset) makes that wrapper the scroll container, and since
it is not itself scrollable the pin and every sticky element quietly stop working with no
error. Use `overflow-x: clip` instead, which creates no scroll container. Also give each
sticky element its own explicit offset (`sticky top-[88px]`) rather than `top-0` when a
fixed nav sits above it. effects-and-type §2.13.

**Parallax layers.** Different `yPercent` per layer, scrubbed. Keep the range small;
beyond about 25% the layers visibly detach.

```js
gsap.to(".layer-back",  { yPercent: -18, ease: "none", scrollTrigger: { trigger: s, scrub: true } });
gsap.to(".layer-front", { yPercent:  -6, ease: "none", scrollTrigger: { trigger: s, scrub: true } });
```

Pre-scale any parallaxed image `scale-[1.15]` so its edges never enter the frame.

**Scroll-scrubbed video.** Map scroll progress to `video.currentTime`. Requires
`preload="auto"`, no `autoPlay`, no `loop`, and a `!video.seeking` guard so seeks do not
flood.

**Progress bar.** `scrollTrigger: { trigger: document.body, start: "top top", end: "bottom bottom", scrub: true }` driving `scaleX` from 0 to 1 with `transform-origin: left`.

**Horizontal scroll section.** Pin the section, then `xPercent: -100 * (panels - 1)` on the
track with `scrub` and `end: () => "+=" + track.offsetWidth`.

Always include `ScrollTrigger.refresh()` after fonts load or images change layout height,
and `invalidateOnRefresh: true` on triggers whose measurements depend on viewport size.
Stale measurements are the most common ScrollTrigger bug.

## 5. SplitText

Now free, and the cleanest way to do per-line or per-character reveals.

```js
const split = SplitText.create(headingRef.current, { type: "lines", mask: "lines" });
gsap.from(split.lines, { yPercent: 110, opacity: 0, duration: 0.9, ease: "power4.out", stagger: 0.09 });
```

`mask: "lines"` wraps each line in an overflow-hidden container, which is what produces the
"rising out from behind a mask" effect rather than a plain fade.

Two cautions: split after webfonts have loaded or the line breaks are computed against the
fallback face and re-wrap visibly; and `useGSAP` reverts the split automatically on
unmount, which matters because SplitText rewrites the DOM.

## 6. Smooth scrolling

Optional, and a real commitment — it takes over the scroll behaviour of the whole page.

Use `ScrollSmoother` when GSAP is already present, or `lenis` when it is not. Either way,
state `smooth: 1` to `1.5` and no more; heavier smoothing feels laggy rather than smooth,
and it fights users who scroll by keyboard or trackpad flick.

Skip it entirely on content-heavy or accessibility-sensitive pages. Hijacked scrolling is
a common complaint and it breaks find-in-page jumping.

## 7. Reduced motion

A JS library needs this handled in JS — the CSS media query alone will not stop GSAP.

```js
ScrollTrigger.matchMedia({
  "(prefers-reduced-motion: no-preference)": () => { /* full choreography here */ },
  "(prefers-reduced-motion: reduce)": () => {
    gsap.set(".reveal", { clearProps: "transform" }); // drop leftover y / scale / skew
    gsap.set(".reveal", { opacity: 1, y: 0 });        // then pin the visible resting state
  },
});
```

**Two calls, in that order, and never `clearProps: "all"` in the same `set` as the resting
values.** `clearProps` is processed last within a tween, so a single call deletes the
`opacity: 1` written a moment earlier and hands the element back to whatever the stylesheet
says. Where the resting state is authored as hidden — `initial: { opacity: 0 }` on a
`motion/react` element, or an `opacity-0` class — the reduced-motion branch then becomes the
thing that blanks the page, which is the exact failure it was added to prevent.

Or `gsap.matchMedia()` for non-scroll animations. The rule is the same as for CSS: reduced
motion keeps a short opacity fade and drops every translate, scale, parallax, pin and
scrub. It does not mean the content becomes invisible — set the resting state to visible in
the reduced branch explicitly.

Do not gate scroll-triggered *reveals* behind motion preference without a fallback. If the
reveal is the only thing setting `opacity: 1`, reduced-motion users get a blank page.

**Gate hover motion on the input device, which is a separate query.** A tap on a touchscreen
fires a hover, so an ungated `hover:scale-105` card leaves a phone visitor holding a
zoomed-in card until they tap elsewhere. Movement on hover needs both conditions:

```css
@media (hover: hover) and (pointer: fine) {
  .card:hover { transform: scale(1.03); }
}
```

Colour and shadow hovers are fine ungated — Tailwind's `hover:bg-*` needs no wrapper. It is
specifically transform and position changes that misbehave on touch.

### 7.1 A visitor-facing motion toggle

A different thing from the section above, and only worth building at MOTION 8 or above. The
operating-system preference is automatic and invisible; a toggle is a control the visitor
operates on the page. Ship both, with this precedence: **a stored visitor choice wins, and the
OS preference is what the control initialises to.**

```tsx
const stored = localStorage.getItem("motion");                              // "on" | "off" | null
const os = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
const [motionOn, setMotionOn] = useState(stored ? stored === "on" : !os);
```

**Hold it in one place and pass it down.** The corpus boundary excludes Context providers and
state libraries (prompt-anatomy), so keep the boolean in `App` and drill it as a prop — on a page
with eight sections that is eight props and no machinery. Mirror it to the root as
`<html data-motion="off">` so CSS-side transitions can answer the same switch.

**Key the animation setup on the value; do not merely wrap it in a class.** GSAP writes inline
styles and will not stop because an attribute changed, so a toggle that flips `data-motion` and
nothing else leaves every ScrollTrigger running behind a page that claims to be still.

```tsx
useGSAP(() => {
  if (!motionOn) {
    gsap.set(".reveal", { opacity: 1, y: 0 });   // assert the visible resting state, always
    return;                                      // revertOnUpdate has already undone the rest
  }
  /* full choreography */
}, { scope: root, dependencies: [motionOn], revertOnUpdate: true });
```

`revertOnUpdate` is what makes the off branch cheap: it reverts the animations and triggers the
hook created last time, per scope, so there is no need to reach for
`ScrollTrigger.getAll().forEach(t => t.kill())` — keep that only for a setup that escaped
`useGSAP`, since it kills every trigger on the page including another component's.

Four things the prompt states or the control is not built: **where it lives** (the footer's
utility row — not the nav, where it competes with the primary CTA), **its label in words**
(`Reduce motion`, never an icon alone), **its pressed state** (`aria-pressed`, plus a visible
change that is not carried by colour alone), and **that the choice persists** across navigation.

Two failure modes worth naming explicitly. Turning motion off must never remove content — the
off branch asserts visible resting states, it does not skip the code that would have revealed
them. And the toggle does not replace the OS branch: a visitor who never touches the control
still gets reduced motion if their system asks for it.

## 8. Lazy loading

Specify load behaviour per asset, because the defaults are wrong in both directions —
below-fold images load too eagerly and the hero loads too late.

**The hero image or video is the LCP element. Never lazy-load it.**

```html
<img src={HERO} alt="" fetchpriority="high" decoding="async"
     className="absolute inset-0 w-full h-full object-cover" />
```

Add `<link rel="preload" as="image" href={HERO} />` in `index.html` for a hero still. For
hero video, preload the poster instead of the video — the poster is the LCP element and the
video arrives behind it.

**Everything below the fold gets `loading="lazy" decoding="async"`.** Product cards,
avatars, logo strips, editorial stills, footer visuals.

**Reserve the space or the page will jump.** Every lazy image needs either explicit
`width`/`height` attributes or a wrapper with a fixed `aspect-[4/5]`. Without it the image
arriving pushes content down, which is a layout shift the reader feels as the page fighting
them.

**Below-fold video should not download until it is near.** Set `preload="none"` with a
poster, then start loading on an `IntersectionObserver` at `rootMargin: "200px"`. Pause it
when it leaves the viewport — an off-screen playing video costs battery for nothing.

**Split routes only when a route carries weight of its own.** `React.lazy` per route inside a
`<Suspense>` keeps the first paint to one page's worth of code — which is worth having when a
route pulls in a chart library, a map, a rich-text editor or a 3D scene, and worth nothing on
a marketing site whose pages are text and images. There the entire page bundle is smaller than
one hero photograph, and splitting buys no first-paint win while adding a network round trip
to every navigation. The visitor sees the Suspense fallback where the page should be.

```tsx
const Analytics = lazy(() => import("./pages/Analytics"));   // pulls in a chart library
```

If routes are split, the `<Suspense fallback>` must be specified, and it must be the arriving
page's own shell — the nav plus a skeleton at the right dimensions — not a spinner and not
`null`. A fallback nobody specified renders as a blank body under a nav, which is
indistinguishable from a broken build.

**Every `React.lazy` boundary needs an error boundary as well as a `Suspense` one, and this is
the one place error handling is not ceremony.** `Suspense` catches the *pending* state; it does
not catch a rejected dynamic import. A chunk that 404s — a stale hash after a redeploy, a CDN
hiccup, a bad `scene.splinecode` URL — throws during render, and an uncaught throw unmounts the
whole tree. So the single failure a lazy boundary exists to isolate is the one that takes the
entire page down instead.

```tsx
<ErrorBoundary fallback={<HeroStill />}>      {/* the static visual, never an apology screen */}
  <Suspense fallback={<HeroStill />}>
    <SplineScene />
  </Suspense>
</ErrorBoundary>
```

Three rules make it useful rather than decorative. **Wrap the island, not the application** — a
single boundary at the root converts one failed 3D scene into a blank site, which is the
opposite of the point. **The fallback is the design's own static visual** — the poster, the
gradient, the token block already specified for that slot — so a failure degrades to the
still-good version of the page rather than to a message. **Never a bare "Something went wrong"**
on a marketing page: there is no action the visitor can take, and the rest of the page was fine.

**Nothing in the first viewport waits on an `IntersectionObserver`.** An observer is created in
an effect, so it cannot fire until after the first paint. Anything it gates therefore starts at
`opacity: 0` for at least one frame — invisible on load, and invisible again on every route
change, where it is the whole reason a new page appears blank before it appears. Above the fold,
animate on mount with CSS, or do not animate:

```css
.hero-content { animation: rise 600ms var(--ease-out) both; }   /* plays on mount */
```

Reserve the observer for content the visitor scrolls to, which is the only place a scroll
trigger means anything. This also removes the need for the no-JS fallback in §7 for the hero,
since a CSS animation with `both` has its resting state in the stylesheet either way.

Say what the fallback looks like. An unstyled spinner appearing between every route is
worse than a brief blank.

**Fonts:** `preconnect` to the font host, `display=swap` in the Google Fonts URL, and
subset to the weights actually used. Every unused weight is a blocking download.

## 9. Performance

**Animate `transform` and `opacity` only.** These are composited on the GPU. Animating
`width`, `height`, `top`, `left`, `margin` or `padding` forces layout on every frame and
will drop frames on a mid-range phone. Use `x`/`y`/`scale`/`rotation` in GSAP, which map to
`transform`.

**`filter` and `backdrop-filter` are expensive.** Animating blur is the single most common
cause of a janky hero. Animate opacity on a pre-blurred layer instead.

**`will-change` is a promise, not a fix.** Add it only to elements that are about to
animate, and remove it after. Leaving it on many elements costs memory and can make things
slower.

**Read then write.** Interleaving measurement (`offsetHeight`, `getBoundingClientRect`) with
style writes in a loop causes forced synchronous layout. GSAP's ticker batches this
correctly; hand-rolled scroll handlers usually do not.

**Cap the concurrent motion.** More than about three simultaneous scroll-linked
animations on a page rarely reads as intentional and reliably costs frames.

**`motion/react`'s `x`, `y` and `scale` props are not hardware-accelerated.** They are
animated on the main thread and drop frames under load. Animate the full transform string
instead:

```jsx
<motion.div animate={{ x: 100 }} />                          // main thread, drops frames
<motion.div animate={{ transform: "translateX(100px)" }} />  // composited
```

This applies to `motion/react` only. GSAP's `x`, `y`, `scale` and `rotation` are a different
thing that happens to share the names — GSAP compiles them into a `transform` string, so the
guidance above still stands for it.

**Do not drive child transforms from a variable on the parent.** Setting a custom property
on a container recalculates style for every descendant, every frame. Write `transform` on the
element that moves.

```js
container.style.setProperty("--swipe", `${d}px`);  // recalcs all children
el.style.transform = `translateY(${d}px)`;         // touches one element
```

**Under load, CSS beats JavaScript.** CSS animations and transitions run off the main thread,
so they hold up while the page is still parsing, fetching and painting — which is exactly when
an entrance animation plays. Use CSS for motion whose values are known in advance, and JS for
motion that has to respond to a gesture or be interrupted. For programmatic control at CSS
performance, `element.animate()` is composited, interruptible, and needs no library.

---

## 10. The values

Motion is a set of numbers, and a prompt that says *"smooth animations"* has specified none of
them. State the curve, the duration and the distance.

### 10.1 Easing

Pick by what the element is doing:

| The element is | Curve | Why |
|---|---|---|
| Entering or leaving | **ease-out** | Starts fast, so it feels like a response rather than a delay |
| Moving or resizing while already on screen | **ease-in-out** | Symmetrical, reads as one deliberate movement |
| Changing colour, or a hover state | **ease** | Too short for the curve to be legible; do not overthink it |
| In constant motion — marquee, spinner, progress | **linear** | Any curve makes a loop visibly pulse at the seam |
| Anything else | **ease-out** | |

**Never use ease-in on an interface element.** It starts slow, which delays the one instant
the visitor is actually watching. An ease-out at 200ms feels quicker than an ease-in at 200ms
even though they take the same time.

**The built-in CSS keywords are too weak to read as designed.** Declare stronger curves as
tokens alongside the colour tokens in effects-and-type §5:

```css
--ease-out:   cubic-bezier(0.23, 1, 0.32, 1);
--ease-inout: cubic-bezier(0.77, 0, 0.175, 1);
--ease-panel: cubic-bezier(0.32, 0.72, 0, 1);   /* drawers and sheets */
```

**In GSAP the equivalents are named, not written as beziers** — this file's recipes use
`power3.out` and `power4.out`, which are that same strong ease-out. Do not hand a GSAP prompt
a `cubic-bezier()` string; use the named eases, and reserve the custom properties above for
Tailwind and plain CSS transitions. `ease: "none"` is GSAP's `linear` and is required on
anything scrubbed, since the scrollbar is already supplying the pacing.

### 10.2 Duration

Two ladders, because §0's frequency split decides which applies.

**Interface response — hard ceiling 300ms.** These are the things a visitor triggers and
waits on:

| Element | Duration |
|---|---|
| Button or card press feedback | 100–160ms |
| Tooltip, small popover | 125–200ms |
| Dropdown, select, menu | 150–250ms |
| Modal, drawer, sheet | 200–500ms — the one permitted exception, because it travels further |

A 180ms dropdown feels more responsive than a 400ms one, and nobody has ever complained that
a menu opened too quickly. If a spinner must be shown, spin it faster than feels natural; the
load takes the same time and reads as shorter.

**Editorial motion — not capped.** Scroll reveals, hero entrances, pinned sequences and text
reveals are seen once per visit, so they are paced for reading rather than for response.
600–900ms is normal and this file's recipes sit there deliberately. The failure at this end is
not slowness, it is a reveal so slow the visitor scrolls past the element before it finishes:
keep any single reveal under about 1.2s, and never make content wait on a decoration.

### 10.3 Distance

Entrance movement should be small enough that it reads as arrival rather than travel.
`y: 16–28px` for a block, `y: 8–12px` for a small item in a group. Anything past ~40px looks
like the element was in the wrong place. Prefer percentage translates for elements sized by
their content — `translateY(100%)` moves an element exactly its own height regardless of
what that turns out to be, which is why it is the right tool for a drawer or a toast.

### 10.4 Stagger

**30–80ms between items in a group.** Below 30 they arrive together and the cascade is
wasted; above 80 the last card in a row of four is visibly late. Cap the total: a nine-item
grid at 80ms takes 640ms before the last item starts, so tighten the step as the count grows
rather than keeping it constant.

Per-line text reveals are the exception and run slower — up to about 100ms, which is where
§5's `stagger: 0.09` comes from. A stagger of lines reads as a sentence unfolding, and the
pace that suits a list of cards makes a paragraph feel hurried.

**Stagger is decoration and must never gate interaction.** Buttons inside a staggered group
are clickable from the first frame.

### 10.5 Asymmetric timing

Exit faster than entrance. An element arriving is information and earns its time; an element
leaving is finished, and holding it there makes the interface feel slow to obey. A modal that
opens in 300ms should close in about 200ms.

The same asymmetry the other way round is what makes a hold-to-confirm interaction feel
weighted — slow while the visitor is deciding, immediate when they let go:

```css
.fill              { transition: clip-path 200ms ease-out; }  /* release: instant */
button:active .fill { transition: clip-path 1.6s linear; }    /* hold: deliberate */
```

---

## 11. Physicality

Motion reads as physical when it obeys two rules borrowed from objects: things do not appear
out of nothing, and things move from where they are.

**Never scale from zero.** `scale(0)` has no counterpart in the physical world and reads as a
glitch. Enter from `scale(0.94)` with `opacity: 0` — small enough to sense, large enough to
have been there.

**Popovers, menus and tooltips grow from their trigger, not from their own centre.** A menu
that expands from the middle of itself is the CSS default and it is why unstyled dropdowns
feel cheap. Set the origin to the trigger edge — `origin-top-left` on a menu anchored below
a left-aligned button. Modals are the exception: they belong to the viewport rather than to
any element, so they stay centred.

**Every pressable thing responds to the press.** `active:scale-[0.97]` with a 120ms ease-out.
Applies to buttons, cards that navigate, icon buttons and list rows — anything with a cursor
pointer. Keep it between 0.95 and 0.98; below that it reads as the element collapsing.

**Springs instead of durations, for anything the visitor is dragging or may reverse.** A
spring has no fixed duration; it settles, and it carries velocity through an interruption
where a duration-based tween restarts from a standstill. That property is the whole reason to
use one:

```js
{ type: "spring", duration: 0.5, bounce: 0.2 }   // reason about it this way
{ type: "spring", stiffness: 100, damping: 10, mass: 1 }  // or this, for finer control
```

Keep `bounce` between 0.1 and 0.3, and default to no bounce at all. Overshoot suits
drag-to-dismiss, a playful brand, and elements meant to feel alive; it does not suit a
dropdown, and a bouncing modal looks like a mistake. For mouse-following decoration,
interpolate toward the cursor with a spring rather than binding position directly to it —
direct binding has no momentum and reads as mechanical.

**A crossfade that shows both states at once can be masked with a held blur.** When two
overlapping images or panels refuse to blend however the timing is tuned, apply a static
`blur(2px)` for the duration of the transition and remove it after; the eye merges the two
into one transformation. This is a blur that is *held*, not animated — §9's warning is about
animating the blur value itself, which is the expensive operation. Stay well under 20px.

---

## 12. Interruptibility

A visitor who opens a menu and immediately closes it should see it turn around from wherever
it got to, not jump to the end and start over.

**CSS transitions can be retargeted mid-flight; `@keyframes` restart from zero.** For
anything triggerable in rapid succession — toasts, toggles, hover states, a drawer being
flicked — use transitions.

```css
.toast { transition: transform 400ms var(--ease-out), opacity 400ms var(--ease-out); }
```

Keyframes remain correct for what they are good at: looping ambient motion, and one-shot
entrances that cannot be interrupted because nothing can retrigger them.

**`@starting-style` gives an entrance animation with no JavaScript**, which matters for
anything rendered conditionally:

```css
.panel {
  opacity: 1; transform: translateY(0);
  transition: opacity 300ms var(--ease-out), transform 300ms var(--ease-out);
  @starting-style { opacity: 0; transform: translateY(8px); }
}
```

Where that is not available, the fallback is a `data-mounted` attribute set in an effect on
first render — worth naming in the prompt, because the improvised version is usually a
`setTimeout`.

---

## 13. Naming the effect

A named effect is the most compact instruction in the document. *"The panel grows out of the
button that opened it"* takes a sentence and can still be misread; **origin-aware** cannot.
Use the term and give the values beside it.

These are the ones worth naming, because each has a specific meaning a builder will otherwise
approximate:

| Term | What it means |
|---|---|
| **Pop in** | Enters with a slight overshoot past its final size, then settles |
| **Scale in** | Grows to full size without overshoot, usually with a fade |
| **Reveal** | Uncovered by an animating `clip-path` or mask, rather than faded |
| **Origin-aware** | Animates out of its trigger instead of its own centre |
| **Crossfade** | Two elements exchange opacity in the same position |
| **Shared element transition** | One element travels and reshapes into another position |
| **Layout animation** | Position or size changes animate instead of snapping |
| **Direction-aware** | Forward and back slide opposite ways, so navigation has an axis |
| **Continuity transition** | Before and after stay visually connected so the visitor keeps their place |
| **Morph** | One shape becomes another shape |
| **Stagger** | A group enters one item after another |
| **Orchestration** | Several animations timed to read as a single coordinated motion |
| **Scroll reveal** | Enters once as it comes into the viewport |
| **Scroll-driven** | Progress tied to scroll position rather than to a clock |
| **Parallax** | Layers move at different rates to imply depth |
| **Press feedback** | Scales down slightly while held |
| **Rubber-banding** | Resists and springs back when dragged past a boundary |
| **Swipe to dismiss** | Dragged off-screen to close |
| **Marquee** | Content looping continuously in one direction |
| **Float** | A slow continuous drift that keeps a static element alive |
| **Pulse** | A repeating scale or opacity change for attention |
| **Line drawing** | An SVG path drawing itself in, as if traced |
| **Number ticker** | Digits counting up to a value — always with `tabular-nums`, or the width jitters |
| **Text morph** | Characters animating as a value changes |
| **Typewriter** | Text arriving one character at a time |
| **Skeleton / shimmer** | A placeholder with a travelling sheen during load |
| **Follow-through** | Secondary parts settle slightly after the main motion stops |
| **Anticipation** | A small wind-up against the direction of travel before the move |

Two pairs are worth disambiguating in the document, because they are routinely confused and
cost different amounts to build: **clip-path** has hard edges and **mask** can fade, so a
soft-edged reveal needs the second; and a **shared element transition** moves one element
between two places, while a **layout animation** simply animates a change in place.

`clip-path: inset()` deserves a specific mention because one property covers several effects
the corpus asks for by name — a wipe reveal on scroll (`inset(0 0 100% 0)` → `inset(0 0 0 0)`),
a hold-to-confirm fill, a before/after comparison slider, and a tab indicator whose label
changes colour exactly at the moving edge, done by duplicating the label and clipping the top
copy.

---

## 14. Gestures and drag

Only relevant when the brief includes a drawer, a sheet, a carousel the visitor drags, or any
product surface behind a login — site-blueprints §5. A marketing page rarely needs this
section, and specifying gesture physics for one is a sign the scope was misread.

**Dismiss on velocity, not distance.** Requiring the visitor to drag a sheet past a fixed
threshold makes a confident flick fail. Measure speed — distance over elapsed time — and
dismiss above roughly `0.11` px/ms regardless of how far it travelled, while still dismissing
a slow drag that crosses halfway.

**Project where the gesture was going.** On release, animate to the position implied by the
remaining velocity rather than to the nearest snap point from where the finger stopped. This
is the difference between a sheet that follows the hand and one that recaptures it.

**Damp at the boundaries.** Past a natural edge the element keeps moving but less per pixel
of input, so resistance rises the further it goes and it springs back on release. A hard stop
at the edge feels like a bug; rubber-banding feels like the edge is real.

**Track one-to-one while the finger is down.** During a drag the element matches the pointer
exactly — no easing, no smoothing, no lag. Easing belongs after release.

**Take pointer capture when the drag starts**, so it continues if the pointer leaves the
element, and ignore additional touch points once dragging — a second finger landing mid-drag
otherwise makes the element jump.

**Hint in the gesture's direction.** A sheet that can be dismissed downward should move a few
pixels down when pressed, not up. The hint teaches the gesture without a tooltip.
