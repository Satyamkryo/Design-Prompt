# Effects and Type — copy-pasteable recipes

Every value below is verbatim from the corpus (88 prompt files). Frequencies are file counts out of 88. Paste the values; do not paraphrase them into adjectives.

## Contents

1. [How to choose](#1-how-to-choose) — [1.1 generate against contrast](#11-generate-the-palette-against-contrast-not-after-it)
2. [The effect cookbook](#2-the-effect-cookbook) — [2.1 liquid-glass (≈27)](#21-liquid-glass--the-signature-27) · [2.2 Tailwind glass (≈25)](#22-tailwind-native-glass-25) · [2.3 staggered fade-up (≈80)](#23-staggered-fade-up--blur-fade-up-entrance-80) · [2.4 mobile menu (≈35)](#24-mobile-menu-three-shapes-35) · [2.5 pill navbar (≈20)](#25-sticky--floating-pill-navbar-20) · [2.6 hamburger morph (≈20)](#26-hamburger--x-morph-20) · [2.7 no-scroll hero (≈15)](#27-h-screen-no-scroll-hero-15) · [2.8 char/word reveal (≈14)](#28-per-character--per-word-text-reveal-14) · [2.9 marquee (≈12)](#29-marquee--infinite-ticker-12) · [2.10 buttons (≈12+)](#210-button-treatments-12) · [2.11 gradient text (≈10)](#211-gradient-clipped-text-10) · [2.12 parallax lerp (≈10)](#212-scroll-linked-parallax-with-lerp-10) · [2.13 reset (≈10)](#213-global-reset--smoothing-10) · [2.13.1 scrollbar treatment](#2131-scrollbar-treatment--pick-one-state-it-never-hide-and-replace) · [2.14 grain/noise (≈7)](#214-grain--noise--grid-overlays-7) · [2.15 glows/ellipses (≈6)](#215-gradient-glows-and-blurred-ellipses-6) · [2.16 sticky rigs (≈6)](#216-sticky--pinned-scroll-rigs-6) · [2.17 bento (≈10)](#217-bento-and-card-media-grids-10) · [2.18 two-tone headline (≈6)](#218-two-tone-dimmed-headline-6) · [2.19 auto-advance (≈6)](#219-auto-advancing-content-6) · [2.20 chips + fake submit (≈6)](#220-chips--fake-async-submit-6) · [2.21 structural lines (≈6)](#221-decorative-structural-lines-6) · [2.22 pulsing dot (≈5)](#222-pulsing-dot-micro-motion-5) · [2.23 section overlap (≈5)](#223-section-overlap--negative-margin-5) · [2.24 cursor spotlight (3)](#224-cursor-spotlight-reveal-3) · [2.25 splash (3)](#225-splash--loading-screen-3)
3. [Motion](#3-motion) — durations, easing table, stagger ladders, reduced motion
4. [Typography](#4-typography) — formula, pairings by mood, loading, size ramps, cross-cutting rules
5. [Compact token starter](#5-compact-token-starter)

---

## 1. How to choose

Pick **one dominant material idea** and let every effect follow from it. Mixing three material ideas is what makes a design look generated.

| Material idea | Effects that belong | Effects that break it |
|---|---|---|
| **Glass** (dark video + translucent chrome) | `.liquid-glass` pills/cards, blur-fade-up entrances, radial washes under 4%, gradient-clipped headline | flat drop shadows, brutalist borders, warm paper texture |
| **Flat editorial** (cream/black, type-led) | oversized display type, negative tracking, hairline rules, marquee wordmark, no transitions except colour | glass, glow, gradient text, cards |
| **Dark cinematic** | full-bleed video, scroll-driven reveals, grain overlay, opacity-only hierarchy, giant watermark type | light glass, playful springs, bright accent gradients |
| **Warm organic** | cream/olive palette, serif italic accents, soft 6-layer shadows, gentle 0.6s eases | neon glow, grain, monospace labels |
| **Brutalist** | single grotesk, hard `3px` offset shadows, clip-path cuts, no radius, no blur | backdrop-filter, gradients, springs |

**One caution on `Warm organic`, and only for premium-consumer briefs.** *(Authored, not from the corpus — [anti-slop.md](anti-slop.md).)* Warm organic is a legitimate material idea and stays. What is not legitimate is reaching for one specific execution of it every time the brief is cookware, wellness, artisan food, heritage craft, candles, ceramics, or DTC home goods. That execution is warm cream paper plus a brass or clay accent plus warm near-black text, and it is what an unconstrained model produces for all of those briefs, so the brand becomes invisible. The hex families to recognise:

- Backgrounds: `#f5f1ea` · `#f7f5f1` · `#fbf8f1` · `#efeae0` · `#ece6db` · `#faf7f1` · `#e8dfcb`
- Accents: `#b08947` · `#b6553a` · `#9a2436` · `#9c6e2a` · `#bc7c3a` · `#7d5621`
- Text: `#1a1714` · `#1a1814` · `#1b1814`

The families below are texture, not a substitute for §1.1's method — they say which
*hue family* fits which mood, and §1.1 is what turns a hue family into an actual set of
values that hold contrast at every pairing the page needs. Rotate to a different family
instead of reaching for beige-and-brass by reflex: **cold luxury** (silver-grey, chrome,
smoke) · **forest** (deep green, bone, one amber accent) · **black and tan** (true
off-black against warm tan, hard contrast, no beige) · **cobalt and cream** (one saturated
blue against a single neutral) · **terracotta and slate** (warm rust against cool grey) ·
**olive and brick** · **monochrome plus one saturated pop** (off-white, off-black, and a
single electric accent). Avoid repeating a family for the same user two prompts running;
where you cannot know what came before, the rule that still binds is the one below — be
able to say why this palette fits this brand.

The beige-and-brass family is correct when the user's brand already owns those colours, or
when the identity is genuinely vintage or warm-craft and you can say in one sentence why
this palette fits *this* brand. Reaching for it because the brief mentions cookware is the
failure.

### 1.1 Generate the palette against contrast, not after it

**Picking a hue family answers what a palette should feel like. It does not answer
whether the palette actually works, and this corpus's own colour choices are not a safe
default on that question.** No file in the source corpus discusses contrast ratios or
WCAG, and several of its designs are deliberately contrast-hostile — low-alpha text over
video, grey-on-grey labels, an accent used as a text-bearing fill with no verified
on-accent colour. That gap is exactly where "the colour palette could be better" comes
from at scale: a palette can honour its named family perfectly and still fail the
pairings the page actually needs, because nothing in the selection step checked.

**Work in OKLCH, and solve lightness per role against the contrast floor before the palette
is final — not as a check run afterward on values already chosen.** OKLCH is a perceptually
uniform space: moving lightness by a fixed amount produces a consistent contrast change
regardless of hue, which flat HSL or hand-picked hex does not — two hues at the same HSL
lightness can differ by several contrast-ratio points against the same background. This is
the same target-ratio approach systems like Adobe Leonardo and Radix Colors use, and it
turns "pick a nice-looking accent" into "solve for the lightness that clears the floor,
in this hue."

**The roles and their floors, checked as pairings, not as isolated swatches:**

| Pairing | Floor | Why it is checked here and not assumed |
|---|---|---|
| `text` on `background` | ≥ 4.5:1 (body text) | The base reading pairing. Fails silently on a dark-cinematic brief where `foreground` was lightened for mood before contrast was checked. |
| Large/heading text on `background` | ≥ 3:1 (24px+, or 18.66px+ bold) | The relaxed floor — real, but only for text that size. A 16px label does not get it. |
| `on-primary` on `primary` (button label on button fill) | ≥ 4.5:1 | The single most common failure in generated palettes: a fill colour gets chosen for brand fit, and the label colour is assumed to be white without ever being checked against that specific fill. |
| `accent` on `background`, as a UI element (border, icon, focus ring) | ≥ 3:1 | UI-safe floor, lower than text-safe. An accent that clears this but not 4.5:1 is fine as a border and wrong as a text colour on the same background. |
| `border` on `surface`/`background` | ≥ 3:1 (if the border carries meaning, e.g. an input's resting state) | Decorative dividers are exempt; a border that has to be seen to register a state (error, focus, disabled) is not. |

**The generation order that makes this hold by construction:**

1. Pick a base hue and a harmony rule (analogous, complementary, triadic, split-complementary, or monochrome) from the mood — this is where §1's material-idea table and hex families feed in, as a starting hue, not a starting hex.
2. For each semantic role — `background`, `foreground`, `surface`, `primary`, `on-primary`, `accent`, `border` — solve for the lightness in that role's hue that clears the floor for every pairing that role participates in, per the table above. Chroma stays close to the mood's target chroma; lightness is the variable being solved, because lightness is what contrast responds to.
3. Record the resulting pairings as a **contrast contract**, not just a list of hexes: which pairings are text-safe (≥4.5:1), which are UI-safe (≥3:1 only), and which are decorative (no floor, never used to carry text or state). This is what later sections check new colour usage against — a badge fill introduced in section seven either reuses a pairing already in the contract or gets checked before it ships, the same discipline anti-slop §6 already asks for on theme/accent/radius.
4. State the contract once, in the token block, the same place the compact starter in §5 lives — not re-derived per section.

**When a pairing the brief actually wants fails the floor, work through this order — don't
loop on the same failing value hoping a re-check changes the arithmetic:**

1. **Reuse a pairing already in the contract for that purpose.** The fastest fix is almost
   always already solved — check the contract before inventing a new value.
2. **Nudge lightness within the same hue**, never the hue itself — shifting lightness
   preserves the palette's character, shifting hue does not. Move it until the pairing
   clears its floor, then re-record the contract entry.
3. **If nudging would visibly break the colour's intended role** (a brand-fixed accent that
   cannot move, a hue chosen deliberately for the mood), fall back to a known-safe neutral
   already in the contract — `foreground` or `on-primary` — for that specific pairing
   instead of forcing the original colour to carry text it cannot carry legibly.
4. **If none of those apply** — a hard external constraint, such as a client's fixed brand
   hex that genuinely cannot clear the floor for its intended use — say so to the user
   rather than shipping the failing pairing or silently substituting something they did not
   ask for. This is the one place where the honest answer is a flagged conflict, not a
   quiet workaround.

**Semantic state colours — success, warning, danger, info, disabled — are roles with the
same obligation, and the corpus gives no guidance on them because it rarely uses them.**
Each gets solved the same way: a hue conventionally associated with the state (green,
amber, red, blue — or the palette's own equivalents, if the brief is colour-restrained and
uses shape or label instead of hue to carry state), with lightness solved against
whichever background it actually renders on, text-safe where it carries a label and
UI-safe where it is a border or icon only. A red that reads as "danger" but fails 3:1
against its own chip background is a colour choice that looks right and tests wrong — flag
it the same way any other role would be flagged, don't give state colours a pass because
they are conventional.

Rules that hold regardless of choice:

- **Hierarchy by opacity, not colour**: `text-white` → `/90` → `/80` → `/70` → `/60` → `/50` → `/45` → `/40` → `/35`. Opacity steps still have to be checked against the floor table above at the steps used for body text — `/60` and below on a light background is a real risk, not a style choice, and belongs in the contrast contract like any other pairing.
- **Any glass recipe gets a solid-fill fallback.** *(Beyond the corpus; no corpus file states this.)* `backdrop-filter` is the mechanism behind §2.1 and §2.2, which together account for roughly half the corpus, and it is exactly what `prefers-reduced-transparency: reduce` asks the page to stop doing. Add one block per glass surface: an opaque background at the surface token, `backdrop-filter: none`, and an explicit `1px` edge — `.liquid-glass` declares `border: none` and paints its edge through a masked pseudo-element, so the fallback has to state the border rather than inherit one. Two or three lines, and without them the setting produces unreadable low-alpha text instead of a plainer panel. Give it a `## Done means` line too, since nothing else surfaces it: with reduced transparency set, every glass panel shows an opaque background and a visible edge.
- **Decide the scrim explicitly.** Either give overlay values or state `No overlay.` Silence here is the one gap the corpus treats as an error.
- **Every decorative layer gets `pointer-events-none`**, re-enabled with `pointer-events-auto` on interactive children. Write out WebKit prefixes: `-webkit-mask`, `-webkit-mask-composite`, `-webkit-mask-image`, `-webkit-backdrop-filter`, `-webkit-background-clip`.
- Two to four effects per page is the corpus norm. Never stack glass + glow + grain + gradient text + spotlight on one hero.

---

## 2. The effect cookbook

### 2.1 `.liquid-glass` — the signature (≈27)

Byte-identical in almost all 27 files. If the brief involves glass, paste this block unchanged.

```css
.liquid-glass {
  background: rgba(255, 255, 255, 0.01);
  background-blend-mode: luminosity;
  backdrop-filter: blur(4px);
  -webkit-backdrop-filter: blur(4px);
  border: none;
  box-shadow: inset 0 1px 1px rgba(255, 255, 255, 0.1);
  position: relative;
  overflow: hidden;
}
.liquid-glass::before {
  content: ''; position: absolute; inset: 0;
  border-radius: inherit; padding: 1.4px;
  background: linear-gradient(180deg,
    rgba(255,255,255,0.45) 0%, rgba(255,255,255,0.15) 20%,
    rgba(255,255,255,0) 40%, rgba(255,255,255,0) 60%,
    rgba(255,255,255,0.15) 80%, rgba(255,255,255,0.45) 100%);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}
```

Why: the fill is 1% alpha so it reads as pure blur; the "border" is a `1.4px` padding ring XOR-masked so only the padding band paints — a hairline bright top and bottom, invisible at the sides, like light catching a bevel. State it as *"so the gradient only shows as a border"*.

**Variants (all real):**

- `.liquid-glass-strong`: `backdrop-filter: blur(50px)`, `box-shadow: 4px 4px 4px rgba(0,0,0,0.05), inset 0 1px 1px rgba(255,255,255,0.15)`, stroke alphas raised to `0.5 / 0.2 / 0 / 0 / 0.2 / 0.5`. Shorthand version: *"Same but blur(50px), no pseudo-element."*
- Black fill for light video: fill `rgba(0,0,0,0.4)`, stroke alphas halved to `0.3/0.1/0/0/0.1/0.3`.
- States: `:hover { background: rgba(255,255,255,0.04); box-shadow: inset 0 1px 2px rgba(255,255,255,0.15) }`, `:active { transform: scale(0.98) }`.
- `.glass-pill`: `rgba(255,255,255,0.04)`, `backdrop-filter: blur(16px) saturate(180%)`, `border-radius: 9999px`, `box-shadow: none !important`.
- `.mobile-menu-glass`: `rgba(10,10,10,0.7)` + `blur(20px)` + `1px solid rgba(255,255,255,0.08)` + `0 8px 32px rgba(0,0,0,0.4), inset 0 1px 0 rgba(255,255,255,0.1)`.

Applied to: nav pills, circular social buttons (`rounded-full p-4`), email-input pills (`rounded-full pl-6 pr-2 py-2`), badges, cards (`rounded-2xl` / `rounded-3xl` / `rounded-[32px]`), CTAs, nested icon squares (`44×44`). Pair with `No border classes anywhere — glass effect handles all borders via ::before.`

**Gotcha 1 — narrow, and dangerous if over-applied.** This rule exists *only* for elements that animate and contain a `.liquid-glass` child. It is not general advice about entrances.
> **CRITICAL, for animated glass only:** use `animation-fill-mode: backwards` rather than `both` or `forwards`. `both` and `forwards` leave a `transform` on the element after the animation ends, and that transform breaks `backdrop-filter` on any child using `.liquid-glass`. `backwards` applies the "from" state before the animation starts but releases all properties when it finishes, so the glass blur keeps working.

**`backwards` and `forwards` are mutually exclusive — never write both.** The `animation`
shorthand accepts exactly one fill-mode, so `animation: riseIn 0.8s ease backwards forwards`
fails to parse and the entire declaration is discarded. When the element rests at
`opacity: 0`, discarding that declaration leaves the content permanently invisible with no
error reported anywhere. For an ordinary entrance on an element with no glass child, use
`forwards` (or `both`) and nothing else.

**Gotcha 2:** `.liquid-glass` forces `position: relative` onto the element, so absolutely-positioned children need the Tailwind important modifier: *"Dropdown elements need `!absolute` to override the `position: relative` from `.liquid-glass`."*

### 2.2 Tailwind-native glass (≈25)

Cheaper dialect; use when `.liquid-glass` is overkill or the page is light.

- Dark: `bg-black/25 backdrop-blur-md rounded-xl` · `bg-black/20 backdrop-blur-md rounded-2xl border border-white/10` · `bg-neutral-900/90 backdrop-blur rounded-full pl-4 pr-6 py-3` · `bg-black/30 backdrop-blur-xl` (mobile) · `bg-black/40 backdrop-blur-md` (menu bar) · `bg-[#0e1014]/90 backdrop-blur-2xl` (cards) · `bg-black/95 backdrop-blur-sm` · `bg-black/98 backdrop-blur-xl` · `rgba(17,17,17,0.95)` + `blur(26px)`.
- Light: `bg-white/70 backdrop-blur-md rounded-xl px-4 md:px-6 py-3 shadow-sm` · `bg-white/60 backdrop-blur-md ring-1 ring-gray-200` · `bg-white/80 backdrop-blur-xl ring-1 ring-gray-200` (dropdown) · `bg-white/90 backdrop-blur-2xl px-1.5 py-1.5 rounded-full shadow-[0_12px_40px_rgba(0,0,0,0.08)] border border-slate-200/40` · `bg-white/70 backdrop-blur-md rounded-full pl-6 pr-1 py-1 shadow-sm border border-white/60` · `bg-white/20 backdrop-blur-md border border-white/30 rounded-full` · `bg-white/[0.06] border-[3px] border-white rounded-[44px] backdrop-blur-[20px]` · `backdrop-filter: blur(14px) brightness(0.91)`. Active/inactive pair: `bg-white/20 backdrop-blur-xl` (inactive) vs `bg-white/90 backdrop-blur-md` (active).
- **Generalised recipe:** translucent fill 15–90% → `backdrop-blur-md`/`xl`/`2xl` → `border-white/10`–`/60` or `ring-1 ring-gray-200` → `rounded-2xl` / `rounded-full`.

### 2.3 Staggered fade-up / blur-fade-up entrance (≈80)

Effectively universal. Always tabulate the delay ladder.

```css
@keyframes fadeUp    { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
@keyframes fade-rise { from { opacity: 0; transform: translateY(24px); } to { opacity: 1; transform: translateY(0); } }
@keyframes blurFadeUp {
  from { opacity: 0; filter: blur(20px); transform: translateY(40px); }
  to   { opacity: 1; filter: blur(0);    transform: translateY(0); }
}
```

Durations/easings actually used: `0.8s ease-out` · `0.8s cubic-bezier(0.16,1,0.3,1) forwards` · `0.7s cubic-bezier(0.16,1,0.3,1) forwards` (blur variant) · `0.9s cubic-bezier(0.22,1,0.36,1) both` · `1s ease-out forwards` · `0.6s ease-out forwards` · `0.7s cubic-bezier(0.22,1,0.36,1) backwards`.

Delay ladders, verbatim: `0.2s` increments `.animate-fade-up-delay-1…4` · `.delay-200`…`.delay-1100` in 0.1s steps · `.delay-100`…`.delay-1200` · `0.1s → 1s` in 0.1s steps · `0/100/150/200/250/300/350/400/500/600/700/800/900ms` inline · `100/220/340/460/620ms` via `[animation-delay:Xms]` · `.delay-1` 0.1s … `.delay-5` 0.75s · `animate-[fadeSlideUp_0.8s_ease_0.2s_both]` … `_0.4s_`, `_0.7s_`, `_0.9s_` · `style={{ animationDelay: "Xs" }}` at 0.2/0.4/0.55/0.7/0.85 · `index*120ms`.

Framer Motion factory:

```js
const fadeUp = (delay) => ({
  initial: { opacity: 0, y: 20 }, whileInView: { opacity: 1, y: 0 },
  viewport: { once: true, margin: "-100px" },
  transition: { duration: 0.6, delay, ease: "easeOut" }
});
```

Variants: `hidden: {opacity:0, y:28}` / `visible: (i) => ({ ..., delay: i * 0.15, duration: 0.6, ease: [0.22,1,0.36,1] })` · `viewport={{ once: true, margin: "50px", amount: 0 }}` with ease `[0.25,0.1,0.25,1]`, duration 0.7, y 30 · blur premium tell `{ filter: 'blur(10px)', opacity: 0, y: 20 } → { filter: 'blur(0px)', opacity: 1, y: 0 }`, 0.8s easeOut, delays `0.4/0.8/1.1/1.3/1.4` · `staggerChildren: 0.05 / 0.06 / 0.08 / 0.1 / 0.15`.

IntersectionObserver route: threshold `0.15` (or `0.1`, or `0.6` when the same observer also drives an active nav state), fires once, hidden `translate-y-8 opacity-0` → `translate-y-0 opacity-100`, `all 700ms ease-out`, per-element delays `100 + i*100` or `300 + i*110`. Say *"Once revealed, stays visible."* Build it as one reusable wrapper rather than per section, and hold that wrapper to three things or every section inherits the same defect at once: its `useEffect` must `return () => observer.disconnect()` and `unobserve` each element the instant it reveals, or React 18's development double-mount replays every entrance in dev previews (Lovable, AI Studio) — the double-load that reads as a stutter; `will-change: transform` is added only for the span of the transition and removed when the block settles, never left on for the life of the page (a card grid that keeps it on is the long-page scroll-jank in motion-and-loading §9); and no `filter: blur()` in this transition on a below-fold grid, since animating blur every frame is §9's top jank cause. The observer setup and its teardown are specified in motion-and-loading §3.

GSAP route: `ease: "power3.out"`; `.blur-in` opacity 0→1 with `filter blur(10px)→blur(0px)`, y 20→0, 1s, `stagger 0.1`, delay 0.3.

### 2.4 Mobile menu, three shapes (≈35)

1. **Fullscreen overlay** — `fixed inset-0 z-50 bg-black/95 backdrop-blur-sm` · `bg-black/98 backdrop-blur-xl` toggling `h-screen opacity-100` ↔ `h-0 opacity-0 pointer-events-none`, `duration-500 ease-[cubic-bezier(0.16,1,0.3,1)]` · `bg-white/95 backdrop-blur-sm` with `opacity` + `pointerEvents` toggling.
2. **Right-edge sheet** — `w-[80%] max-w-sm bg-[#141414]` · `width: min(88vw, 360px)`, `height: 100dvh`, `x: '100%' → 0`, ease `[0.22,1,0.36,1]`, `0.45s`, shadow `-12px 0 48px rgba(25,40,55,0.18)` · `w-[85%] max-w-sm bg-white/95 backdrop-blur-xl translate-x-full → translate-x-0` · `translateX(100%) → 0` with `cubic-bezier(0.77, 0, 0.175, 1)`.
3. **Bottom sheet** — `rounded-2xl mx-3 mb-3`, `translate-y-full → translate-y-0`, `cubic-bezier(0.32,0.72,0,1)`.

Staggered link entry is universal: per-item delay incrementing **50–75ms** — `150 + i * 60`ms opening / `0ms` closing · `150 + i*70`ms · `100/150/200/250/300ms` · *"75ms between each, starting at 150ms"*. CTA gets **450ms**. Lock scroll with `document.body.style.overflow = 'hidden'`. Height-auto trick: `grid-rows-[0fr]` → `grid-rows-[1fr]` over 420ms.

### 2.5 Sticky / floating pill navbar (≈20)

- Centred floating pill: `hidden md:flex absolute left-1/2 -translate-x-1/2 bg-white/20 backdrop-blur-md border border-white/30 rounded-full px-2 py-2 items-center gap-1` · `liquid-glass rounded-full px-1.5 py-1.5` · `bg-white rounded-full shadow-sm border border-neutral-200 pl-2 pr-2 py-2 w-full max-w-[760px]` inside `flex justify-center pt-4 sm:pt-6` · `sticky top-[30px] w-fit rounded-[16px]`.
- Overlay-safe wrapper: `fixed top-6 left-1/2 -translate-x-1/2 w-[95%] max-w-5xl z-50 pointer-events-none` with `pointer-events-auto` on the `<nav>`. Scroll state: gains `shadow-md shadow-black/10` past `scrollY > 100`.
- Three separate pills (brand / links / CTA) is the alternative; one variant animates its menu pill width `48px → 290px` on open, spring `stiffness 350, damping 28`. Optical centring: an equal-size spacer div opposite the logo, or `flex-1` spacers either side of the `<ul>`.
- Links are consistently `text-sm font-medium` at `text-white/70`–`/80` hovering to `text-white`; `hidden` below `md` in every file.
- **Not sticky is the default.** Write `Navigation (top, not fixed/sticky)` or `Navbar (absolute, transparent over hero)` unless stickiness is wanted.

### 2.6 Hamburger → X morph (≈20)

House choreography: three `w-6 h-[2px] bg-black` bars with `gap-[5px]`; top `rotate-45 translate-y-[7px]`, middle `opacity-0`, bottom `-rotate-45 -translate-y-[7px]`, all `transition-all duration-300`.

Variants: ±45° over `500ms cubic-bezier(0.76, 0, 0.24, 1)` with the middle bar fading over 300ms · deliberately unequal `w-6 h-0.5`, `w-6 h-0.5`, `w-4 h-0.5` with `space-y-1.5` · 3 spans `absolute h-0.5 w-6 bg-black rounded-full`, `duration-300 ease-[cubic-bezier(0.76,0,0.24,1)]`, no icon library · two lines only `w-8 h-[1.5px]`, hover shrinks one to `w-6` and grows the other to `w-10` · spring `stiffness 300, damping 20` at 18×12px desktop / 15×10px mobile, bar height 1.5px / 1.2px. Lucide crossfade alternative: `rotate-90 scale-0 opacity-0` ↔ `rotate-0 scale-100 opacity-100` over 300ms, or `rotate-180` + `scale-50` over `duration-500 ease-out`; add `active:scale-90`.

### 2.7 `h-screen` no-scroll hero (≈15)

Say it flatly: *"The entire page is `h-screen flex flex-col bg-background overflow-hidden` — the Navbar + Hero fill exactly 100vh with no scroll."* **This is the one sanctioned use of a fixed height** — the page genuinely must not scroll, so nothing can be clipped by a fold that does not exist. Every other full-height section is `min-h-[100dvh]`; name this exception in the spec so it is not read as the bug it otherwise resembles. Layout is `flex flex-col` with a `shrink-0` navbar and `flex-1` content. Hardcoded remainders: `h-[calc(100vh-80px)]` · `calc(100vh - 96px)` · `h-[calc(100vh-24px)] sm:h-[calc(100vh-32px)]` · `min-h-[calc(100vh-24px)] sm:min-h-[calc(100vh-32px)] md:min-h-[calc(100vh-48px)] lg:h-[calc(100vh-48px)]`. Bottom-align content with a flex spacer: `flex-1` spacer above the bottom row, or two `flex-1 min-h-8 sm:min-h-12 lg:min-h-16 shrink-0` spacers. Use `100dvh` / `min-h-svh` / `supports-[height:100svh]:min-h-[100svh]` so mobile chrome does not clip.

### 2.8 Per-character / per-word text reveal (≈14)

- **Per-char:** `opacity 0 → 1` + `translateX(-18px) → 0`, delay `(lineIndex * lineLength * charDelay) + (charIndex * charDelay)` with `charDelay = 30ms`, 200ms initial, spaces as `\u00A0`. Framer version: `<motion.span>` per char, `0.07s` stagger, `useInView({ once: true })`.
- **Per-word pull-up:** split on spaces, each word `y:20 → 0`, stagger `0.08s`. Bouncy variant: `translateY(60px) scale(0.7) rotate(-4deg) blur(8px)` → overshoot → settle, `0.9s cubic-bezier(0.34, 1.56, 0.64, 1)`, each word `inline-block`.
- **`BlurText`:** 3-step keyframes `blur(10px)/opacity 0/y 50` → `blur(5px)/0.5/y -5` → `blur(0)/1/y 0`, `duration 0.7` (`stepDuration 0.35 × 2`), `times: [0, 0.5, 1]`, stagger `(i * 100)/1000`s, each word `inline-block` with **`marginRight: 0.28em`** *(not non-breaking-space — letter-spacing -4px eats nbsp)*. Container `display:flex; flexWrap:wrap; justifyContent:center; rowGap:0.1em`.
- **Clip-reveal words:** each word in its own `overflow-hidden` wrapper sliding `y: "110%"` → `0`, delay `0.4 + i * 0.14`, duration `0.7`, ease `[0.22,1,0.36,1]`. **Scroll-linked opacity:** `useScroll` with `offset: ['start 0.8', 'end 0.2']`; per-char opacity `0.2 → 1` with `charProgress = index / totalChars`, range `[charProgress - 0.1, charProgress + 0.05]`. Word version: range `[i/total, (i+1)/total]` → `opacity: [0.2, 1]`, `color: ["hsl(0 0% 35%)", "hsl(0 0% 100%)"]`.
- **Typewriter:** `useTypewriter(text, speed = 38, startDelay = 600)` returning `{ displayed, done }`; cursor `inline-block w-[2px] h-[1.1em] bg-black align-middle ml-[2px]` with `@keyframes blink { 0%,100%{opacity:1} 50%{opacity:0} }` / `animation: blink 1s step-end infinite`. Other speeds: 35ms/char after 400ms; 60ms/char on a `placeholder` attribute, resetting after 4s. **Scramble:** charset `ABC…xyz0123456789!@#$%^&*()_+~|}{[]:;?><`, 25ms interval, 0.5 chars/frame with up to 3 random chars ahead of the cursor.

### 2.9 Marquee / infinite ticker (≈12)

`translateX(-50%)` on a `w-max` track resolves against the track's own width, so two
identical copies do make `-50%` land on a seam — the arithmetic is never the problem. The
problem is that a track narrower than its container has nowhere to scroll from: the content
drifts left, trailing dead space, and snaps back. A short sequence (a wordmark, three
words) is maybe 25% of a desktop viewport, so "duplicate twice" produces a block of text
sliding about, not a marquee.

The obvious patch — `min-w-full` on each copy inside the `w-max` track — does not work, and
knowing why saves an hour: a percentage `min-width` resolves against its containing block,
the containing block here is the `max-content` track, and a percentage against an
indefinite size is treated as `auto` while that track is being intrinsically sized. The
constraint contributes nothing, then resolves circularly.

**Drop the `w-max` track. Make the container a plain flex row with a definite width, put
`min-w-full shrink-0` on each group, and animate each group by `-100%` of its own width.**
Now the percentage resolves against something definite, and `-100%` is a resolved length.

```jsx
<div className="flex overflow-hidden [mask-image:linear-gradient(90deg,transparent,black_10%,black_90%,transparent)] [-webkit-mask-image:linear-gradient(90deg,transparent,black_10%,black_90%,transparent)]">
  <div className="marquee-group flex min-w-full shrink-0 items-center justify-around gap-16 md:gap-24">…items…</div>
  <div className="marquee-group flex min-w-full shrink-0 items-center justify-around gap-16 md:gap-24" aria-hidden="true">…items…</div>
</div>
```

```css
@keyframes marquee { from { transform: translateX(0) } to { transform: translateX(-100%) } }
.marquee-group { animation: marquee var(--marquee-duration) linear infinite; will-change: transform }
```

Why it is seamless at any content length: each group is at least the container width, so
the pair always overflows. At the end of the cycle group 1 has moved exactly its own width
to the left, which puts group 2 precisely where group 1 started — and the two are identical,
so the frame at the end matches the frame at the start. `justify-around` absorbs the slack
when a short group is stretched to `min-w-full`; a long group ignores it and uses the `gap`.

- **Duration is derived from distance, never shared between marquees.** Pick a speed —
  `60px/s` reads as calm, `100px/s` as urgent — and give each marquee its own duration:
  `duration ≈ group-width / speed`, where group width is the greater of the content width
  and the container width. A footer wordmark (~520px per copy) and a 10-item keyword ticker
  (~2500px per copy) handed the same `36s` run at a 5× speed difference, and the slow one
  looks broken. State the per-marquee number in the spec; do not write one duration into a
  global motion block and reuse it.
- **The separator must trail each item, not sit between items.** `A · B · C` repeated gives
  `…C` followed by `A…` with no separator at the wrap, which renders as `CEDARJASMINE`.
  Make the `·` (or the dot, slash, brand mark) the last child of every item so the seam
  keeps it.
- **Mark the duplicate `aria-hidden="true"`.** Otherwise a screen reader announces the
  whole list twice.
- Gaps in `gap-*` or px, **not `vw`** — `vw` units measure the viewport including the
  scrollbar and feed horizontal overflow (see §2.13). Optional
  `hover:[animation-play-state:paused]` on both groups.
- Reduced motion: stop animating and let the groups sit static. Do not rely on
  `animation-play-state: paused` alone — a global `animation-duration: 0.01ms !important`
  in the reduced-motion block will snap the groups to their end state first and freeze them
  shifted, leaving a permanent gap on screen.
- Scroll-driven variant: arrays tripled, row 1 `translateX(offset - 200)` / row 2
  `translateX(-(offset - 200))`, `offset = (scrollY - sectionTop + innerHeight) * 0.3`,
  `willChange:'transform'`, passive listener.
- GSAP form: `gsap.to(".marquee-group", { xPercent: -100, ease: "none", repeat: -1, duration })`,
  same `min-w-full` requirement.
- **Check it at 1920px, not just at the width you designed at.** A marquee that tiles at
  1280px can fall short of the container at 1920px, which is where this fails most often.

### 2.10 Button treatments (≈12+)

- **Pill with a circled arrow:** `inline-flex items-center gap-3 bg-black text-white pl-8 pr-2 py-2 rounded-full` with the arrow in its own `bg-white rounded-full p-2` circle. Sizing variant: `height 56px, padding 18px 30px, 15px/600`, hover `translateY(-1px)` + `box-shadow 0 4px 20px rgba(0,0,0,0.12)`.
- **Expanding pill:** an `h-9 w-9` circle grows to `w-[148px]` on group hover, `transition-all duration-300 ease-in-out`, label `opacity-0 → opacity-100 delay-100`. **Text-roll hover:** label duplicated inside `flex-col overflow-hidden h-[20px]`; on group hover the stack translates `-50%` over `duration-500 ease-[cubic-bezier(0.25,0.1,0.25,1)]` while the arrow rotates `-45deg → 0`.
- **Clip-path octagon:** `.btn-cut` = `polygon(12px 0%, calc(100% - 12px) 0%, 100% 12px, 100% calc(100% - 12px), calc(100% - 12px) 100%, 12px 100%, 0% calc(100% - 12px), 0% 12px)`; fake the outline with a `::before` at `inset: 1px; background: black` and the same polygon at 11px.
- **Rotating conic border:** `::before`, `inset: -3px`, `padding: 3px`, mask-composite for border-only, `conic-gradient(from var(--border-angle), #A068FF, #070319, #A068FF, #070319, #A068FF)`, `@property --border-angle` animating `0deg → 360deg` in `3s linear infinite`.
- **Fake specular highlight:** `inset 0px 4px 4px 0px rgba(255,255,255,0.25)` (navbar) / `0.35` (CTA) · `shadow-[inset_0_-4px_4px_rgba(255,255,255,0.39)]` plus a literal glint: `w-[80%] h-4 left-[10%] top-[1px] bg-gradient-to-b from-[#DEF0FC] to-transparent rounded-[12px]`, `group-hover:scale-x-105`.
- **Glow-on-hover:** `hover:shadow-[0_0_16px_2px_rgba(255,255,255,0.12)]` · `hover:shadow-[0_0_24px_4px_rgba(255,255,255,0.25)]` · `hover:shadow-[inset_0_1px_1px_rgba(255,255,255,0.2),0_0_20px_2px_rgba(255,255,255,0.07)]`.
- **Universal scale conventions:** `hover:scale-[1.03] active:scale-95` · `hover:scale-105 active:scale-95 transition-transform duration-200` · `hover:scale-[1.02]` / `active:scale-[0.97]` · `hover:-translate-y-0.5 transition-all duration-200` · framer `whileHover={{scale:1.02}} whileTap={{scale:0.97}}`.

### 2.11 Gradient-clipped text (≈10)

`bg-clip-text text-transparent` (+ `-webkit-background-clip: text`) over a gradient:

- `linear-gradient(to left, #6366f1, #a855f7, #fcd34d)` on one word · `bg-gradient-to-r from-black via-gray-500 to-gray-400` · `bg-gradient-to-b from-white via-white to-[#b4c0ff]` · `bg-gradient-to-b from-white via-white/95 to-white/70`
- `linear-gradient(90deg, #F5C344, #F28482, #B567C2)` (badge) · `linear-gradient(90deg, #FFB347, #E5A1F5)` (inline bold phrases) · `radial-gradient(circle, rgba(142,127,148,0) 0%, #8E7F94 70%)` (watermark) · `linear-gradient(247.3282658084845deg, rgb(255,255,255) 2.5334%, rgba(255,255,255,0.4) 93.612%)`

**Animated shine:** `linear-gradient(to right, #091020 0%, #0B2551 12.5%, #A4F4FD 32.5%, #00d2ff 50%, #0B2551 67.5%, #091020 87.5%, #091020 100%)` at `backgroundSize: '200% auto'` with `@keyframes shiny { 0% { background-position: -200% center } 100% { background-position: 200% center } }`, `6s linear infinite`. Simpler spec: base `#64CEFB`, shine `#ffffff`, `Animation speed: 3 seconds`, `Gradient spread: 100 degrees`, sweeping left to right continuously.

### 2.12 Scroll-linked parallax with lerp (≈10)

Shape: a rAF loop, a normalised progress value, and `current += (target - current) * factor`.

- **Lerp factors:** `0.06` (grid, layered PNGs, GSAP mouse) · `0.04` (slow drift) · `0.1` (cursor) · `0.12` (scroll scrub). **Progress formula:** `progress = clamp(0, 1, (windowHeight - rect.top) / (windowHeight + rect.height))`.
- **Mouse parallax:** `strength = 20`; `targetX = ((clientX - cx)/cx) * strength`; per frame `currentX += (target - current) * 0.06`; `gsap.set(el, { x: currentX, y: currentY })`.
- **Framer:** `useScroll({ target: sectionRef, offset: ["start start", "end start"] })` driving hero `y: [0,-200]` / `opacity: [1,0]` and a mockup at `y: [0,-250]`. Smoothed variant: `useSpring({ stiffness: 15, damping: 32, mass: 1.8 })` → `useTransform` → `useMotionTemplate` building `rotateX(24deg) translateY(${y}px) translateZ(15px)` inside `perspective: 400px`, y `60 → -120`.
- Always `translate3d` + `will-change-transform`, **rAF over scroll events**: *"No visible scroll bar interaction — entirely RAF-driven position tracking."*

### 2.13 Global reset + smoothing (≈10)

```css
* { margin: 0; padding: 0; box-sizing: border-box; }
html { overflow-x: clip; }
body { -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; }
```
Reason to quote: *"Apply -webkit-font-smoothing: antialiased for the sharpest typography."*

**Never write `overflow-x: hidden` on `html`, `body` and `#root` together.** It is the
single most common reset in this corpus and it produces a double scrollbar. `hidden` is a
*scrollable value*, and per CSS Overflow 3 "if the other axis specifies a scrollable
value, a specified value of `visible` computes to `auto`" — so every element you write it
on silently becomes `overflow-y: auto`, a scroll container. Because `html`'s overflow is
then no longer `visible` in both axes, the propagation rule that normally hands `body`'s
overflow to the viewport is disabled and `html`'s own values go to the viewport instead,
so the viewport scrolls *and* the `html` box scrolls. Two tracks, side by side.

`clip` is a non-scrollable value: `overflow-y` stays `visible`, no scroll container is
created, and the box is not a scroll container at all. Three further reasons to prefer it:

- **`position: sticky` survives.** A sticky element sticks to its nearest scroll
  container. `overflow-x: hidden` on `#root` makes `#root` that container, and since
  `#root` is not itself scrollable every sticky nav, filter bar, sticky column and
  ScrollTrigger pin on the site quietly stops working. `clip` creates no scroll
  container, so sticky still resolves against the viewport.
- **Programmatic scrolling is forbidden, not merely hidden.** `overflow: hidden` still
  allows `scrollLeft` to be set by script (spec: "the content must still be scrollable
  programmatically"). Full-page screenshot tools do exactly that, which is why an
  overflowing page captures as shifted-left with content clipped at x=0. `clip` blocks
  it entirely.
- It cannot mask a real bug for as long. Which matters, because —

**`overflow-x` on the root is not a fix for horizontal overflow. It is a bandage over
one.** Find the source. In this corpus it is almost always a `100vw` / `w-screen`
full-bleed element: `vw` units measure the viewport *including* the classic scrollbar, so
`w-screen` on a page that scrolls vertically is ~15px wider than the content box and
every such section overflows.

**Define full-bleed once, structurally, and no `vw` unit is needed.** Sections are full
width by default; the max-width container goes **inside** each section, around its
content:

```jsx
<section className="w-full bg-[color:var(--paper)]">
  <div className="mx-auto max-w-[1340px] px-5 sm:px-8 md:px-12 lg:px-16">…</div>
</section>
```

**This is the body of the `<Section>` and `<Container>` primitives, not a pattern to inline
per section.** Written out at each call site it survives about six sections before a builder
starts approximating it, and the approximation is usually to drop it. Both strings live in
one file each; every block on every page is a `<Section>` wrapping a `<Container>`.
prompt-anatomy §3.4, and give the closing block the occurrence counts that make an omission
countable — self-verification §4.

A full-bleed section is then just the same `<section>` with its content not wrapped, or
wrapped only in part. Nothing breaks out of anything, so nothing can overflow. Avoid the
`w-screen` + `margin-left: calc(-50vw + 50%)` breakout pattern entirely — it is the
scrollbar-width overflow in one line. If a nested element genuinely must escape a
container it cannot be moved out of, use `margin-inline: calc(50% - 50vw)` **with
`overflow-x: clip` on an ancestor** to absorb the scrollbar difference, and say so
explicitly in the spec.

### 2.13.1 Scrollbar treatment — pick one, state it, never hide-and-replace

The check above stops a *second* scroll container from appearing. It says nothing about
what the one real scrollbar looks like, and that is a separate decision the corpus mostly
skips — which is exactly why an unconstrained builder reaches for the fragile version.

**Three legitimate treatments, and the brief decides which:**

| Treatment | What it is | When it's the right call |
|---|---|---|
| **Native default** | No scrollbar CSS at all. | The default for anything trust-first, document-like, or where the brand has no opinion on chrome — public sector, regulated, long-form editorial, product UI behind a login. Most pages. |
| **Slim native** | `scrollbar-width: thin` only, no colour change. | A denser or more app-like surface (DENSITY 6+) where the default track's width reads as heavy, but the design has no accent worth carrying onto browser chrome. |
| **Themed native** | `scrollbar-color` recoloured to the token set, `scrollbar-width: thin`. | Only when the material idea is dark cinematic, glass, or another direction where a light-grey default track visibly breaks the surface, or the brief explicitly asks for one. Not the default for every project — most briefs neither need nor benefit from a coloured scrollbar. |

**State the choice once, in the shell spec, the same way the scrim decision gets stated
once — silence here defaults to native.** A theme note that never mentions the scrollbar
is read correctly as "leave it alone"; a design that changes the page's whole palette and
says nothing about the one browser-drawn element left standing is not wrong, only
incomplete, so name it either way rather than leaving it implied.

**The only sanctioned mechanism is the standard `scrollbar-color` / `scrollbar-width`
properties, feature-queried, styling the real scrollbar:**

```css
@supports (scrollbar-color: auto) {
  html {
    scrollbar-color: color-mix(in oklab, var(--ink) 30%, transparent) transparent;
    scrollbar-width: thin;
  }
}
```

This recolours the browser's own track and thumb. Nothing is hidden, nothing is replaced,
and there is exactly one scrollbar at every point because there was only ever one to begin
with.

**Never hide the native scrollbar and draw a custom one over it.** The pattern —
`::-webkit-scrollbar { display: none }` on the real scroll container, plus an absolutely
positioned `<div>` styled to look like a track and thumb, driven by scroll position in JS —
is the actual mechanism behind "it built two scrollbars." `::-webkit-scrollbar` is a
non-standard WebKit pseudo-element; Firefox ignores it outright, so the "hidden" native
track comes back full-width the instant the page opens in Firefox while the fake div is
still mounted beside it. Even inside Chromium, the display:none selector routinely targets
the wrong ancestor — `body` instead of the actual overflow container, or vice versa on a
page with more than one scrolling region — so the real track reappears while the
JS-driven one keeps running. Two visible tracks is not a bug in that approach; it is the
approach's normal failure mode the moment either condition is not met exactly.

If a themed scrollbar is specified and the visual bar is genuinely more elaborate than
`scrollbar-color` can express — a gradient thumb, a shape no browser renders — say plainly
in the spec that this is a deliberate trade-off being made, name the fallback for
browsers that ignore the styling (which is native default, never a broken hidden track),
and never let the fallback be silence.

### 2.14 Grain / noise / grid overlays (≈7)

- **`feTurbulence` data URI (default):** `.noise-overlay` at `baseFrequency: 0.85, numOctaves: 3`, `opacity-[0.7] mix-blend-overlay pointer-events-none`; `.bg-noise` at `0.9 / 4`, `opacity-[0.15]`. Alternative: `fractalNoise`, `baseFrequency=0.9`, `numOctaves=4`, inner `opacity 0.08`, container `opacity: 0.4`, `backgroundSize: 200px 200px`, repeating, `zIndex 50`.
- **`filter: url(#id)` route:** `feTurbulence fractalNoise baseFrequency="0.9" numOctaves="2" stitchTiles="stitch"` → `feColorMatrix` alpha `0.35` → `feComposite operator="in"` → `feBlend mode="multiply"`. Watermark grain: `baseFrequency="0.5"` → `feComponentTransfer/feFuncA slope="0.075"` → `feBlend mode="overlay"`.
- **Raster texture:** fixed full-screen `/texture.png`, `z-50 pointer-events-none`, `mix-blend-mode: lighten`, `opacity: 0.6`, `background-size: cover`. **Dot grid:** `radial-gradient(#ffffff 1px, transparent 1px)`, `24x24px`, `opacity 0.05`.
- **Graph paper:** two `linear-gradient(rgba(255,255,255,0.8) 1px, transparent 1px)` layers (0deg + 90deg), `background-size: 16px 16px`, faded with `mask-image: radial-gradient(circle at center top, black 0%, transparent 80%)`. **Grid SVG:** 48px cells, path `M 48 0 L 0 0 0 48`, stroke `#64748b`, `strokeWidth 0.6`, `opacity 0.1`, cursor-parallaxed by `offset = cursor-relative-to-center × 16`, lerp `0.06`.
- **Gotchas:** always `pointer-events-none`; keep opacity `0.05`–`0.4` or legibility dies; omit `stitchTiles` and tile seams show; the `-webkit-mask-image` prefix is required.

### 2.15 Gradient glows and blurred ellipses (≈6)

- **Blurred div blob:** `w-[984px] h-[527px] opacity-90 bg-gray-950 blur-[82px] absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 pointer-events-none`. **Critical:** the section must be `overflow-visible` *"so the blur is not clipped."*
- **Two screen-blended orbs:** top-left `top-[-20%] left-[20%]`, `600x600px`, `bg-blue-900/20`, `blur-[120px]`, `mix-blend-screen`; bottom-right `bottom-[-10%] right-[20%]`, `500x500px`, `bg-indigo-900/20`, `blur-[120px]`, `mix-blend-screen`.
- **Sub-4% radial wash (the restrained option):** `bg-[radial-gradient(ellipse_at_top,_rgba(255,255,255,0.03)_0%,_transparent_70%)]` and `bg-[radial-gradient(ellipse_at_center,_rgba(255,255,255,0.02)_0%,_transparent_60%)]`.
- **SVG ellipse glow:** *"a large horizontal SVG ellipse glow in the center-top area with a cyan/dark green hue, using a 25px Gaussian blur filter."* Layered variant: *"blurred ellipses in light blue #60B1FF and #319AFF"* top-left. **Progressive blur strip:** full-width, `height 178px`, transparent → `rgba(255,255,255,0.4)` at 40% → solid white, pinned to the hero bottom. **Text glow:** `text-shadow: 0 0 40px rgba(255,255,255,0.4), 0 0 80px rgba(255,255,255,0.2), 0 0 120px rgba(255,255,255,0.1)`.
- **Gotchas:** clipped by an `overflow-hidden` ancestor; large blur radii tank paint; a coloured blob shifts brand hue on light backgrounds — screen-blend or drop to `0.02`–`0.2`.

### 2.16 Sticky / pinned scroll rigs (≈6)

- **Card stacking:** each card `sticky top-24 md:top-32` in an `h-[85vh]` container, `targetScale = 1 - (totalCards - 1 - index) * 0.03`, offset `top: ${index * 28}px`.
- **Sticky column + scrolling cards:** `grid grid-cols-[400px_1fr]` (`xl:[460px_1fr]`), left column `lg:sticky lg:top-0 lg:h-screen lg:flex lg:flex-col lg:justify-between lg:py-32`, `gap-24 / xl:gap-48`.
- **GSAP pin:** `ScrollTrigger.create({ pin: contentRef, pinSpacing: false })` on an `h-screen` layer inside a `min-h-[300vh]` section. **Vanilla stage:** `.cinema-scroll { height: calc(100vh + 3700px) }` + `.stage { position: sticky; top: 0; height: 100vh; overflow: hidden; isolation: isolate }`.
- A bare `div h-[80vh]` spacer as scroll fuel, marked *"critical for scroll video length"* and repeated in the Do-not list.

### 2.17 Bento and card-media grids (≈10)

- Bento: `grid grid-cols-1 md:grid-cols-12 gap-5 md:gap-6` with spans `7/5/5/7`. 4-col: `grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4` with `min-h-80` cards.
- Video in a card: `<div className="aspect-video rounded-2xl overflow-hidden bg-black/30">` + `<video className="w-full h-full object-cover" autoPlay muted loop playsInline>`. Load-time fallback colours on the container: `bg-[#1a1d2e]`, `bg-[#6b6b6b]`.
- Hover: `transition-transform duration-700 group-hover:scale-105` (or `group-hover:scale-[1.03]`) plus `bg-gradient-to-t from-black/60 via-transparent to-transparent`. Bento cell garnish: halftone `radial-gradient(circle, #000 1px, transparent 1px)` at `4×4px`, `opacity-20 mix-blend-multiply`; hover `bg-bg/70 opacity-0→1 + backdrop-blur-lg`.
- **Gotchas:** no `overflow-hidden` → `scale-105` breaks the radius; no fallback bg → cards flash; forgetting the gradient → overlaid text dies on a bright frame.

### 2.18 Two-tone dimmed headline (≈6)

The second clause drops to a muted colour: `#1a1a1a` → `#8e8e8e` · `#336443` → `#85AB8B` · white line 1 → `rgba(255,255,255,0.55)` line 2 · `text-white/45` on dimmed words · `#000000` main with `#6F6F6F` for italic emphasis.

### 2.19 Auto-advancing content (≈6)

4-card carousel cycling every **3500ms**; active `opacity-100 translate-y-0`, inactive `opacity-0 translate-y-4 absolute`; progress bars `h-0.5 flex-1 rounded-full`. Arrow-driven variant uses a **650ms** `isAnimating` lock. Count-ups: `useCountUp` 0→20 over **2s easeOutCubic** after a 1.2s delay. Image swaps run inside `AnimatePresence mode="wait"`.

### 2.20 Chips + fake async submit (≈6)

Chips: active `bg-gray-100 text-black border-black`, or `bg-[#1C2E1E] text-white shadow-md shadow-emerald-950/5` with a spring-in `Check` (`stiffness: 300, damping: 20`); static form `text-xs text-white/70 px-3 py-1.5 rounded-full border border-white/10 bg-white/[0.03]`. Submit: `sending=true` → `await new Promise(r => setTimeout(r, 1000))` → replace the form with a 48×48 green check pill plus `"You're all set!"` / `"Expect a reply within 24 hours."` Button→form morph: `flex items-center gap-2 pl-5 pr-1.5 py-1.5 text-[14px] font-medium border border-white/20 rounded-full bg-white/[0.02] backdrop-blur-sm w-full max-w-[320px] focus-within:border-white/40 transition-colors duration-300`.

**Wire the state change, do not only draw it.** Every rule above is visual, and a form is the
one place on a marketing page where the visual half alone leaves a user stuck: the invalid
field carries `aria-invalid="true"` plus `aria-describedby` pointing at the error node's `id`,
and the error node itself is `role="alert"` so it is read at the moment it appears. The success
block that replaces the form is `role="status"` with `aria-live="polite"` — without it a form
that vanishes and is swapped in place announces nothing at all, and the sender cannot tell
whether it sent. The submit button keeps an accessible name while pending (`Sending…`, not a
bare spinner) and carries `aria-busy` for the duration of the fake request. Four attributes,
and they are the difference between a form that reports its own state and one that reports it
only to people who can see it.

### 2.21 Decorative structural lines (≈6)

Fixed container hairlines: `hidden md:block pointer-events-none fixed inset-y-0 left-1/2 -translate-x-[calc(50%+36rem)] w-px bg-white/10 z-[5]` (mirror for the right edge). Diagonal dividers `h-px w-24 bg-white/40 rotate-[20deg]` / `rotate-[-20deg]`. Section rules `h-[1px] bg-gray-800`, indicators `w-16 h-[1.5px] bg-black/20`. Faked dashed rule on a `::after`: `background-image: linear-gradient(to right, rgba(0,0,0,0.08) 2px, transparent 2px); background-size: 6px 1px`. Scroll line `w-px h-10 bg-stroke`, eyebrow rule `w-8 h-px`.

### 2.22 Pulsing dot micro-motion (≈5)

```css
@keyframes dotPulse { 0%,100% { opacity: 1; transform: scale(1) } 50% { opacity: 0.45; transform: scale(1.45) } }
```
7px dot with a glow shadow at `1.6s infinite`; or `w-2 h-2 rounded-full bg-green-400` / `rgb(29, 204, 93)` at 8px next to `"Available for projects"`. Decorative glyph drift: `floatSlow` at 5s / 0.3s delay and 4.5s / 1s delay. `ChevronDown` rotates 180° on open.

### 2.23 Section overlap / negative margin (≈5)

Hero `mb-[-25px]`; the next section gets `rounded-t-[25px] relative z-10` so it lifts over the video by exactly the corner radius. Also `rounded-b-[32px]` on a hero clipping its own video; `margin-bottom: -180px sm:-220px` on a product image *"(overlaps panels below)"*; `-mt-80` with `margin-top: -12px` for a pulled-up heading.

### 2.24 Cursor spotlight reveal (3)

Fully portable, identical numbers in all three files. Two full-bleed layers: a **base** at `z-10` and a **reveal** layer at `z-30`/`z-25`, both `bg-center bg-cover bg-no-repeat` / `object-cover`, reveal layer `pointer-events-none`. A hidden `<canvas>` (`absolute inset-0 pointer-events-none`, `style={{display:'none'}}`), sized to `window.innerWidth/Height` on mount + resize, draws a radial gradient at the cursor and is exported via `canvas.toDataURL()` into `maskImage` / `-webkit-mask-image` with `maskSize: '100% 100%'`.

- `SPOTLIGHT_R = 260`; gradient stops `0 → rgba(255,255,255,1)`, `0.4 → 1`, `0.6 → 0.75`, `0.75 → 0.4`, `0.88 → 0.12`, `1 → 0`. Cursor smoothing in rAF: `smooth.x += (mouse.x - smooth.x) * 0.1`.
- **Gotchas:** regenerate the data URL once per frame only; re-size the canvas on resize or the mask stops covering; without the lerp the spotlight snaps; the WebKit mask prefix is mandatory.

### 2.25 Splash / loading screen (3)

`fixed inset-0 z-[9999] bg-bg`; rAF counter `000→100` over **2700ms** as `String(count).padStart(3,"0")` at `text-6xl md:text-8xl lg:text-9xl` with `tabular-nums`; rotating words `["Design","Create","Inspire"]` every 900ms via `AnimatePresence mode="wait"`; `h-[3px]` bar scaled by `scaleX(count/100)` with `box-shadow: 0 0 8px rgba(137,170,204,0.35)`; 400ms delay → `onComplete`. Tighter variant: 0→100 over exactly **2000ms** (20ms × 100), 200ms hold, `duration-700` fade, `onComplete()` at 900ms. Panel variant: ten `.splash-box` divs (`width: 20%; height: 100%`), top row `-100%`, bottom row `+100%`, staggered `0s / 0.05s / 0.1s / 0.15s / 0.2s`, then `splashHide 0.3s ease forwards` at `1.35s`.

---

## 3. Motion

**Durations.** Entrances `0.6s`–`1s` (0.8s is the mode). Hover/state changes `200ms`–`300ms`. Menus and sheets `420ms`–`500ms`. Marquees `10s`–`40s`. Video crossfades `500ms` in / `550ms` out triggered at `0.55s` remaining, `100ms` gap before restart.

**Easing curves — use one of these, named:**

| Curve | Where it is used |
|---|---|
| `cubic-bezier(0.22, 1, 0.36, 1)` | the house curve — entrances, sheets, carousels |
| `cubic-bezier(0.16, 1, 0.3, 1)` | the co-house curve — reveals, overlays, `--ease-spring` |
| `cubic-bezier(0.76, 0, 0.24, 1)` | hamburger morph, symmetric in/out |
| `cubic-bezier(0.4, 0, 0.2, 1)` · `cubic-bezier(0.25, 0.1, 0.25, 1)` | plain UI transitions · text-roll hover |
| `cubic-bezier(0.77, 0, 0.175, 1)` · `cubic-bezier(0.32, 0.72, 0, 1)` | slide-in panel · bottom sheet |
| `cubic-bezier(0.34, 1.56, 0.64, 1)` | deliberate overshoot |
| GSAP `power3.out`, `ease: "none"` | timelines, marquees |
| framer `[0.22,1,0.36,1]`, `[0.16,1,0.3,1]`, `[0.25,0.1,0.25,1]`, `"easeOut"` | variants |
| springs | `stiffness 300–350, damping 20–28`; smoothed scroll `stiffness 15, damping 32, mass 1.8` |

**Stagger conventions.** Hero blocks: `0.1s` steps up to `1s`, or the tabulated ladder `100/220/340/460/620ms`, or `0.4/0.8/1.1/1.3/1.4s` for a slow cinematic open. Lists and grids: `index * 120ms`, `staggerChildren: 0.05–0.15`, or `100 + i*100`. Mobile menu links: `150 + i*60`ms with the CTA at `450ms`. Words: `0.08s`; characters: `30ms` or `0.07s`. Always write the ladder out as explicit values — one delay per element.
### Reduced motion (author this into every motion spec)

The corpus staggers heavily and only 9 of 88 files mention `prefers-reduced-motion`. Treat it as required output, not a garnish. Ship this block with any prompt that specifies an entrance:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 150ms !important;
    scroll-behavior: auto !important;
  }
  .animate-fade-up, .blur-in, [class*="animate-"] {
    animation: none !important;
    opacity: 1 !important;
    transform: none !important;
    filter: none !important;
  }
}
```

**The rule:** reduced motion means *opacity-only transitions with transforms removed*, not motion deleted entirely. Keep a `150ms` opacity fade so state changes stay legible; strip `translate`, `scale`, `rotate`, `blur`, parallax, marquee auto-scroll (or set `animation-play-state: paused`), and scroll-linked scrubbing. Force any parallax custom properties to zero (`--mx: 0; --my: 0`) and drop `will-change` back to `auto`. Corpus-attested phrasings you can reuse: *"collapses every entrance to ~0.01ms / 0 delay"*, *"Respect prefers-reduced-motion: reduce by disabling all three animations"*, `.animate-fade-up { animation: none; }`.

---

## 4. Typography

### 4.1 The formula

**One display/accent face + one neutral grotesk for everything else** — the whole system in ~55 of 88 files. The accent face is frequently used for *exactly one word*. Inter is the default body face (~45 files); Instrument Serif is the default accent (~20 files, usually loaded italic-only).

**Rotate the defaults rather than reaching for them.** *(Authored, not from the corpus — see [anti-slop.md](anti-slop.md) §8.1–8.3 for the full argument and why the corpus wins on the substance.)* Inter and Instrument Serif are the house faces and they work; that is what 45 and 20 files mean. But the same pair arriving for every brief is itself a tell, and Instrument Serif in particular is one of the two display serifs an unconstrained model reaches for by default. Three habits keep the default from becoming a reflex:

1. **Pick from §4.2's mood row first, then fall back to the default** — not the reverse. If the brief is premium consumer, agency, or anything with a distinct voice, the mood table almost always has a better-fitting pair.
2. **Do not ship the same accent face twice in a row for the same user.** If the last prompt you wrote for them used Instrument Serif, use a different accent this time. **When you cannot know** — no memory of an earlier session, nothing in the working directory — do not guess and do not silently drop the rule. Its enforceable half is habit 1: pick from the mood row and be able to say in one sentence why that face fits this brand. A face you can justify is fine even if you used it last week; a face you reached for by reflex is the problem whether or not it repeats.
3. **The accent word has to deserve the accent.** `Get Inspired with Us` puts the serif on the load-bearing word. A serif dropped on an arbitrary word for visual interest is the real failure here, and a second accent face appearing later on the same page is always wrong.

**Italic descenders clip at house leading, and this skill's default output sits on the bug.** The signature move here is an italic serif accent word, and rule 2 in §4.5 pairs display type with negative tracking and sub-1 line-height — `leading-[0.9]` and tighter are house values. Any italic word containing `y g j p q` at that leading loses its descender with no error anywhere. Whenever an italic accent word contains a descender, specify `leading-[1.1]` minimum on the heading plus `pb-1` on the wrapping element, and check it at 1280px.

### 4.2 Pairings by mood

| Mood the brief asks for | Pairing | How it is used |
|---|---|---|
| Premium editorial default (safe for any SaaS/agency) | **Inter + Instrument Serif** | serif loaded `ital@0;1` or `ital@1`, applied to one accent word |
| Same, more contemporary | Instrument Sans + Instrument Serif | variable `0,400..700;1,400..700` |
| Dark cinematic | Instrument Serif + Barlow (`font-heading` / `font-body`), serif *"always italic in use"*; add Dirtyline for a graffiti display layer | |
| Cinematic, colder | Anton SC + Space Mono (all Tailwind `sans/serif/mono` keys overridden to `"Space Mono", monospace`; Anton SC strictly for a watermark) | |
| Luxury / fashion serif | Inter + Playfair Display italic (`ital,wght@1,400;1,500;1,600`) · Inter + DM Serif Display (*"hero heading only"*) · Inter + P22 Mackinac W01 Book · Garamond + Geist · Ogg Medium + `Inter, Satoshi, system-ui` | |
| Editorial restraint | Inter + Source Serif 4 — *"used only for italic/emphasis text inside headings (e.g. `<em>`, `<i>`, `.italic` inside h1-h3)"* | |
| Technical product / dev tool | Geist only · Geist Sans + General Sans · Inter + JetBrains Mono (mono reserved for micro-labels) · Sora · Open Sauce One · Inter Tight 500 | |
| Friendly consumer | Nunito 400–900 + Feather Bold (fallback `'Nunito', 'DIN Round Pro', -apple-system, BlinkMacSystemFont, sans-serif`) · DM Sans + Inter (DM Sans for brand/nav/headline, Inter for buttons/body) · Figtree · Readex Pro | |
| Warm organic | Almarai 300/400/700/800 as global default + Instrument Serif italic accents · Manrope (UI/nav) + Cabin (buttons/tags) + Instrument Serif (headlines) + Inter (body) | |
| Brutalist / anti-design | Helvetica Neue ME · Helvetica Regular · Neue Haas Grotesk Display Pro 55 Roman → Text Pro → Helvetica Neue chain · Nimbus Sans TW01 · TT Norms Pro 400/600 with *"font-medium (600) as the heaviest weight throughout"* | |
| Poster / loud | Anton + Inter (Anton for giant ghost text) · Anton + Condiment (*"All text is uppercase except the Condiment cursive accents which are normal-case."*) · PP Neue Montreal + PP Mondwest (pixel-serif marks brand words) | |
| One deliberate novelty face | Geist + Special Elite (*"used only for the wordmark"*) · Inter + basis33 pixel · Dancing Script for the logo only · Nokia Cellphone FC Small *only* for an in-video phone screen · Inter + FSP DEMO - PODIUM Sharp 4.11 | |
| No custom font | `**Font:** System default (no custom font loaded)` | |

**The serif-italic accent word (≈15 files) is the most recognisable move.** Implement as: load Instrument Serif italic-only, then `<em className="not-italic" style={{ fontFamily: "'Instrument Serif', serif", fontStyle: 'italic' }}>` around exactly one phrase; or Tailwind `font-serif italic font-normal` on the span. Corpus examples: `Get Inspired with Us` (serif on `Inspired`), `Featured *projects*`, accent words `the stress`, `Industry`, `products`, `alwayzz`.

### 4.3 Loading methods (name the insertion point)

1. **`<link>` in `index.html` with preconnects** — most common:
```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
```
   Other real URLs: `css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap` · `family=Dancing+Script:wght@400;500;600;700&family=Instrument+Serif:ital@0;1&family=Inter:wght@300;400;500;600;700;800;900&display=swap` · `family=Anton&family=Inter:wght@400;500;600;700&display=swap` · `family=DM+Serif+Display&family=Inter:wght@400;500;600&display=swap` · `family=Sora:wght@300;400;500;600;700&display=swap` · `family=Instrument+Sans:ital,wght@0,400..700;1,400..700&family=Instrument+Serif:ital@0;1&display=swap`.
2. **`@import url(...)` at the top of `index.css`** — the Tailwind-era default. **Ordering constraint, state it:** *"Import at the top of index.css BEFORE @tailwind directives"* (before `@tailwind base/components/utilities`). Example: `@import url('https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@400;500;600&display=swap');`
3. **`db.onlinewebfonts.com/c/<hash>?family=<Name>`** for licensed/non-Google faces (~14 files): `…/c/2bf40ab72ea4897a3fd9b6e48b233a19?family=Garamond` · `…/c/304a6edcec9f8858eeaafc2ac18243f4?family=Askan+Light` · `…/c/bb5de19d87c09a95216dc6ccd96e37c6?family=Nimbus+Sans+TW01` · `…/c/440b53b1a1c65037f944ff19259d8014?family=Nokia+Cellphone+FC+Small` · `…/c/a64ff11d2c24584c767f6257e880dc65?family=Helvetica+Regular` · `…/c/14936bb7a4b6575fd2eee80a3ab52cc2?family=Feather+Bold`. Bold and Regular get separate hashed links.
4. **`@font-face` self-hosting** — `/fonts/tt-norms-pro-regular.woff2` 400 + `-semibold.woff2` 600 with `font-display: swap`, applied to `html, body` and inherited on `*`; `https://fonts.cdnfonts.com/s/15011/Dirtyline36DaysofType.woff`; `"Geist Mono:SemiBold"` from `https://static.figma.com/font/GeistMono_wght__1`, `format("woff2")`, weight 600 (note the colon inside the family name, preserved from a Figma export). Note when the family name is load-bearing: *"family name must be 'Ogg Medium'"*.
5. **`@fontsource/*` npm** — `@fontsource/inter` 400/500/600/700, `@fontsource/instrument-serif` 400 + 400-italic; `@fontsource/geist-sans`. Fontshare alternative: `https://api.fontshare.com/v2/css?f[]=general-sans@400,500,600,700&display=swap`.

**Then wire it in, one of four ways:**
- Tailwind v3: `theme.extend.fontFamily` → `'instrument-serif': ['"Instrument Serif"', 'serif']` · `geist: ['Geist', 'sans-serif']` → `font-geist` · `sora: ["Sora", "sans-serif"]` → `font-sora antialiased` on body · `heading` / `body` / `dirtyline` keys.
- Tailwind v4: `@theme { --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif; --font-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, monospace; }` plus `@utility font-instrument { font-family: "Instrument Serif", serif; }`.
- CSS custom properties `--font-display` / `--font-body` / `--font-heading`, applied via inline `style={{ fontFamily: "'Instrument Serif', serif" }}` on each heading. Or a blunt global: `* { font-family: 'Inter', sans-serif; }`.

### 4.4 Responsive size ramps — three idioms

**(a) Tailwind breakpoint ladder** (most common). Real hero H1 ramps:
`text-7xl md:text-8xl lg:text-9xl` · `text-6xl md:text-8xl lg:text-9xl` · `text-5xl md:text-7xl lg:text-8xl` · `text-4xl sm:text-5xl md:text-7xl lg:text-8xl` · `text-6xl md:text-7xl lg:text-[80px]` · `text-6xl md:text-7xl lg:text-[5.5rem]` · `text-6xl sm:text-8xl lg:text-[136px]` · `text-5xl sm:text-7xl md:text-8xl lg:text-[96px]` · `text-5xl md:text-6xl lg:text-[76px]` · `text-4xl sm:text-5xl md:text-6xl lg:text-7xl` · `text-3xl sm:text-4xl md:text-5xl lg:text-6xl xl:text-7xl` · `text-3xl sm:text-4xl md:text-5xl lg:text-[3.75rem] xl:text-[4.25rem]` · `text-[4.5rem] xs:text-[5.5rem] sm:text-[10rem] md:text-[13rem] lg:text-[16rem]` · `text-[2rem] sm:text-[3.5rem] md:text-[4.5rem] lg:text-[5.5rem]` · `text-[40px] min-[400px]:text-[44px] sm:text-6xl lg:text-7xl xl:text-[80px]` · `text-[38px] md:text-[56px] lg:text-[72px]` · `text-[36px] md:text-7xl lg:text-[110px]`. Explicit size/line-height pairs per breakpoint: `Base: 48px/50px, sm: 80px/72px, md: 110px/95px, lg: 130px/110px, xl: 155px/125px`.

**(b) Viewport-unit ramp:** `text-[14vw] sm:text-[15vw] md:text-[16vw] lg:text-[17.5vw]` · `text-[26vw] sm:text-[24vw] md:text-[22vw] lg:text-[20vw] xl:text-[19vw] 2xl:text-[20vw]` (note the deliberate `2xl:` bump back up) · `text-[16vh] sm:text-[26vh]` · `font-size: 21vw`.

**(c) `clamp()` fluid.** Display: `clamp(96px, 18vw, 280px)` · `clamp(90px, 28vw, 380px)` · `clamp(200px, 48vw, 800px)` · `clamp(120px, 30vw, 521px)` · `clamp(3rem, 11vw, 11rem)` · `clamp(2rem, 9vw, 9rem)` · `clamp(60px, 7.5vw, 110px)` · `clamp(3rem, 8vw, 6rem)` · `clamp(40px, 6vw, 68px)` · `clamp(34px, 5vw, 52px)` · `clamp(1.65rem, 5vw, 3rem)`. Body/labels: `clamp(1.125rem, 2.5vw, 1.875rem)` · `clamp(0.875rem, 1.5vw, 1.25rem)` · `clamp(18px, 4vw, 26px)` · `clamp(0.75rem, 1.4vw, 1.5rem)`. Spacing too: `clamp(40px, 8vw, 72px)` padding · `clamp(112px, 19vh, 220px)`.

**(d) Fixed non-responsive giants** when the layout is locked: `text-[220px]` · `text-[200px]` with `leading-[81%] tracking-[-6px]` · `80px` · `295.751px` · `82px`.

### 4.5 Cross-cutting rules

1. **Display type is `font-light` / `font-normal` / `font-medium` — almost never bold.** Weight 500 dominates. Bold is reserved for logotypes and small labels (`font-semibold text-lg` brand text).
2. **Tighten as you scale up.** Large headings pair a big size with negative tracking and sub-1 line-height. Tracking: `-0.01em` · `-0.02em` · `-0.03em` · `-0.035em` · `-0.04em` · `-0.05em` · `-0.07em` · `-1px` · `-1.5px` · `-2px` · `-2.46px` · `-4px` · `-6px` · `-24.6459px` (on a `295.751px` "404"). Line-height: `0.78` · `leading-[81%]` · `0.75` · `leading-[0.79]` · `leading-[0.8]` · `leading-[0.85]` · `0.88` · `leading-[0.9]` · `leading-[0.92]` · `leading-[0.95]` · `1.03` · `leading-[1.05]`. Body: `leading-[1.65]` · `1.7`.
3. **Loosen as you shrink.** Micro-label convention (near-universal): 9–13px, uppercase, `tracking-[0.12em]`–`tracking-[0.4em]`, low opacity. Real strings: `font-mono text-[10px] uppercase tracking-[0.15em]` · `text-[11px] uppercase tracking-[0.2em] text-[#191919]/50 font-medium` · `text-xs sm:text-sm tracking-[0.3em] uppercase` · `text-xs tracking-[3px] uppercase text-muted-foreground` · `text-[10px] md:text-xs tracking-[0.4em]` · `text-[10px] md:text-[11px] font-mono tracking-[0.2em] uppercase` · `0.75rem, weight 600, uppercase, letter-spacing 1px`.
4. **Body copy sits at 14–20px**; `text-sm sm:text-base md:text-lg` is the recurring string. Micro-UI goes to `text-[10px]`/`text-[11px]`, as low as `text-[8px] md:text-[9px]`.
5. **Hierarchy by opacity, not colour.** `text-white/90 → /80 → /70 → /60 → /50 → /40`; `text-black/70 → /60 → /50`.
6. **State case rules globally when they apply:** *"All text is lowercase."* · *"All text is uppercase with wide letter-spacing (tracking-widest or tracking-wide). Font weights: 600 (semibold) throughout."*
7. `whitespace-nowrap` on hero headings to force single-line layout; `tabular-nums` on counters; always ship `-webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale`.

---

## 5. Compact token starter

Open a prompt with one coherent block instead of scattered hex values. Values follow the corpus conventions: shadcn-style HSL triplets with **no `hsl()` wrapper**, exact radii, full multi-stop shadows, named easings.

**The colour values below are a starter shape, not a substitute for §1.1.** Paste the
structure — which roles exist, how they're named — but solve `--background`,
`--foreground`, `--muted-foreground`, `--accent` and `--brand*` for *this* brief's hue and
mood using §1.1's method, and record the resulting contrast contract as a comment block
directly above `:root`, the same place the rest of this starter lives:

```css
/*
 * Contrast contract — text-safe (≥4.5:1): foreground/background, foreground/card,
 * on-primary/brand. UI-safe only (≥3:1): accent/background (border/icon use), border/card.
 * Decorative, no floor: muted/background.
 */
```

```css
:root {
  /* Color — HSL triplets, no hsl() wrapper (dark default) */
  --background: 0 0% 4%;
  --foreground: 0 0% 96%;
  --card: 0 0% 8%;
  --surface: 0 0% 8%;
  --muted: 0 0% 15%;
  --muted-foreground: 0 0% 65%;
  --secondary: 0 0% 12%;
  --accent: 170 15% 45%;
  --border: 0 0% 12%;
  --input: 0 0% 18%;
  --ring: 0 0% 40%;
  /* Brand — 6-digit hex, or rgba() when alpha matters */
  --brand: #3D81E3;
  --brand-ink: #0c0c0c;
  --brand-paper: #efeee9;
  /* Radius */
  --radius: 1rem;          /* 0.5rem for tighter product UI */
  --radius-card: 32px;
  --radius-pill: 9999px;
  /* Shadow */
  --shadow-glass: inset 0 1px 1px rgba(255, 255, 255, 0.1);
  --shadow-glass-strong: 4px 4px 4px rgba(0,0,0,0.05), inset 0 1px 1px rgba(255,255,255,0.15);
  --shadow-card: 0 12px 40px rgba(0,0,0,0.08);
  --shadow-float: 0 25px 80px -12px rgba(0,0,0,0.08), 0 0 0 1px rgba(0,0,0,0.06);
  --shadow-lift: 0 40px 100px -20px rgba(0,0,0,0.03);
  --shadow-specular: inset 0px 4px 4px 0px rgba(255,255,255,0.25);
  /* Spacing / measure */
  --gutter: 1.5rem;             /* px-6 */
  --gutter-md: 3rem;            /* md:px-12 */
  --gutter-lg: 4rem;            /* lg:px-16 */
  --section-y: clamp(40px, 8vw, 72px);
  --container: 88rem;           /* also used: 1400px, 1340px, 1200px */
  --measure: 36rem;

  /* Type */
  --font-display: "Instrument Serif", serif;
  --font-body: "Inter", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, monospace;
  --display-size: clamp(40px, 5.4vw, 72px);
  --display-leading: 0.92;
  --display-tracking: -0.03em;
  --label-tracking: 0.2em;

  /* Easing + duration */
  --ease-house: cubic-bezier(0.22, 1, 0.36, 1);
  --ease-spring: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-sym: cubic-bezier(0.76, 0, 0.24, 1);
  --ease-overshoot: cubic-bezier(0.34, 1.56, 0.64, 1);
  --dur-hover: 200ms;
  --dur-ui: 300ms;
  --dur-enter: 800ms;
  --dur-panel: 450ms;
  --stagger: 100ms;
}
```

Light-mode swap when the brief is editorial rather than cinematic: `--background: 0 0% 100%`, `--foreground: 0 0% 4%`, `--border: 0 0% 90%`, `--shadow-glass: 0 1px 2px rgba(0,0,0,0.04)`, and drop the glass block for `bg-white/70 backdrop-blur-md border border-white/60 shadow-sm`. State `No dark mode — light only` (or the reverse) rather than implying a toggle; the corpus never ships one.
