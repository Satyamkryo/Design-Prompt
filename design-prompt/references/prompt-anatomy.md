# Prompt Anatomy — how to shape the document you are about to write

Read this while writing. Every heading name, phrase, and value below is quoted from the
corpus of 88 example prompts — use them as raw material, do not invent substitutes.

## Contents

- [0. Pick the shape first](#0-pick-the-shape-first)
- [1. The opener](#1-the-opener)
- [2. Block order by shape](#2-block-order-by-shape)
- [3. The specificity bar](#3-the-specificity-bar)
- [4. Prohibitions and closing moves](#4-prohibitions-and-closing-moves)
- [5. Voice](#5-voice)
- [6. Honest boundaries](#6-honest-boundaries)

---

## 0. Pick the shape first

Three shapes. Choose before writing a word; the choice fixes the block order.

| Shape | When | Body form |
|---|---|---|
| **A — Single hero / section** | The request names one section, a hero, a 404, or a single component. **This is the default** when the request is vague. | One top-down walkthrough of a single viewport. |
| **B — Landing page, 2–5 sections** | The request says "landing page", "site", or names 2–5 regions. | Shape A blocks 1–8, then numbered `SECTION 1…n`, then a composition recap. |
| **C — Long page, 5–10 sections** | The request names ≥5 regions, or asks for a full marketing page with footer. | Shape B plus a data/state block, a component-per-file list, an optional splash as section 0, and a file tree near the end. |

If the request is one vague line ("make me a hero for a fintech thing"), produce **Shape A**.
Escalate to B or C only when the request itself says "site" or names ≥3 sections.

---

## 1. The opener

### 1.1 Formula

One imperative sentence, before any heading:

```
[build verb] + [deliverable type] + for a [product descriptor] called "[Brand]"
  + using [stack list]
  + (optional) with [3-item aesthetic summary]
  + (optional) [library prohibition]
  + [contract phrase]
```

- **Build verb:** `Build` · `Create` · `Recreate`
- **Deliverable type:** `full-viewport hero section` · `fullscreen hero section` · `single-page landing page` · `premium, fintech-style landing page` · `single standalone page`
- **Brand name in straight quotes** — `"Questly"`, `"securify"`, `"Halo / USD Halo"`, `'CodeNest'`
- **Stack list**, comma or `+` joined: `React, TypeScript, Tailwind CSS 3, and Vite` · `Vite + React + TypeScript + Tailwind CSS` · `React 18 + TypeScript + Vite + Tailwind CSS + motion/react (framer motion) + lucide-react`
- **3-item aesthetic summary** is the highest-value optional clause. Three concrete nouns, not adjectives: `a looping fullscreen background video, a floating pill-shaped navbar, and large staggered typography`
- **Library prohibition** closes the technical half: `Use lucide-react for all icons. No other UI libraries.`

### 1.2 Real openers to pattern-match against

> Build a full-viewport hero section for a SaaS landing page called "Questly" using React, TypeScript, Tailwind CSS 3, and Vite. Use lucide-react for all icons. No other UI libraries.

> Build a full-screen hero section for a data-security SaaS landing page called "securify" using React + TypeScript + Tailwind CSS, with a looping fullscreen background video, a floating pill-shaped navbar, and large staggered typography.

> Build a premium, fintech-style landing page for a stablecoin product called "Halo / USD Halo" using React + TypeScript + Vite + Tailwind CSS, with lucide-react for icons. No other UI libraries. Background color of the page is #F5F5F5.

> Create a single-page dental clinic landing page using **React + Vite + TypeScript + Tailwind CSS**. No external UI libraries, no icon libraries. Everything lives in one App.tsx file.

> Recreate this page **pixel-faithfully**. Single full-viewport hero. React + Tailwind CSS. No cards, no purple, no Inter/Roboto. Black/cream editorial portfolio look.

> Build a premium, AI-native email client landing page called "Aura" using **React 18 + TypeScript + Vite + Tailwind CSS + motion/react (framer motion) + lucide-react**. The aesthetic is dark (bg #0c0c0c), cinematic, glassy, with a looping fullscreen background video…

### 1.3 Contract phrases that terminate the opener

Pick exactly one:

- `Here is every specification:`
- `Here are the exact specifications:`
- `Here is every detail:`
- `with these exact specs:`
- `The page must match the following specification exactly:`
- `The design must be responsive and follow these precise specifications:`
- `Match this composition precisely.`
- `Recreate it exactly as described below.`
- `Please mimic these exact specifications to ensure a premium UI.`
- `Reproduce all values verbatim; they are not approximations.`
- `Do not invent alternate copy, layout, fonts, colors, or effects.`
- `It must be fully responsive (mobile, tablet, desktop).`

A title line before the opener is an accepted variant: `# PROMPT — Recreate "Mostar city" cinematic scroll page exactly` · `Prompt: Cinematic Hero Section with Looping Video Background` · `## Prompt to Recreate This Hero Section` · `HERO SECTION CREATION PROMPT`.

---

## 2. Block order by shape

Pick one heading dialect and stay in it: **numbered markdown** (`## 1. Remote assets`), **prose noun headings** (`## Assets (use these exact URLs)`), **ALL-CAPS bare labels** (`COLOR TOKENS`), or **bold colon labels** (`**Fonts:**`). Annotate headings with their z-index, position, or breakpoint in parentheses — that is a house habit: `### Navigation (z-50, fixed)`, `### Hero Content (z-[2], relative)`, `### Desktop Floating Product (lg+ only)`.

Separate major blocks with `---`.

### 2.1 Shape A — single hero / section

| # | Block | Recommended heading (alternates) | Contents |
|---|---|---|---|
| 1 | Opener | *(no heading)* — **always** | §1. |
| 2 | Stack | `### Tech Stack` (`### Setup` · `### Dependencies` · `**Stack:**`) — **always** | Exact packages, nothing more. |
| 3 | Fonts | `### Fonts (Google Fonts)` (`**Fonts:**` · `FONTS (exact)` · `Typography:`) — **always** | Families, weights, where loaded (`index.html` link tags / `src/index.css`). State a font even when there is none: `**Font:** System default (no custom font loaded)`. |
| 4 | Colors | `### Color Palette` (`COLOR TOKENS` · `### CSS Variables (defined in :root in index.css)` · `Color Theme (all HSL, dark mode by default in :root)`) — **always** | Hex list, or shadcn-style HSL triplets. |
| 5 | Global CSS | `### Global CSS (index.css)` (`GLOBAL STYLES` · `### CSS Reset (in index.css)` · `Additional CSS utilities:`) — **usually** | Reset, body bg, utility classes. |
| 6 | Reusable effect class | `## Liquid Glass CSS Effect (.liquid-glass)` (`Liquid glass utility class (in index.css):` · `## Glass / material system (exact tokens)` · `## Shared primitives`) — **only-when** the design has glass/blur repeated on ≥2 elements | Fenced CSS with the full `box-shadow` and `backdrop-filter`. |
| 7 | Asset URLs | `## Exact asset URLs (do not substitute)` (`### Asset URLs (use these exactly)` · `ALL EXTERNAL ASSET URLs` · `### Video URL (CloudFront)`) — **always** | Hoisted literal URLs, often as named constants (`BG_VIDEO`, `HERO_IMAGE`, `OVERLAY_IMAGE`). |
| 8 | Layer order | `## Layer order (z-index)` (`## Page Structure & Layers (z-index order)` · `LAYERING`) — **only-when** ≥3 stacked layers | `z-0` video → `z-[1]` gradient → `z-[2]` content → nav `z-50` → mobile menu `z-55`. |
| 9 | Layout frame | `## Layout Structure` (`### Root Container` · `Page Frame` · `LAYOUT STRUCTURE (top → bottom)`) — **always** | Section height, max-width, padding ladder. The corpus writes `h-screen` / `h-[100dvh]`; prefer `min-h-[100dvh]` unless the section genuinely must not scroll, or a tall content stack gets clipped on a 1280×800 laptop. |
| 10 | Background media | `## Background Video` (`**Background Video:**` · `Video Background:` · `**Video background (fixed, full screen, z-0):**`) — **usually** | URL, attributes, `object-cover`/`object-position`, oversizing, and the scrim decision. |
| 11 | Navbar | `## Navbar (fixed, z-50)` (`### Navigation (fixed, over hero)` · `Navigation Bar:` · `Navbar (floating pill, responsive with hamburger)`) — **usually** | Left mark, nav items verbatim, right CTA, exact padding. |
| 12 | Mobile menu | `## Mobile Menu (shown when toggle)` (`MOBILE FULLSCREEN MENU` · `**Mobile Menu Overlay (below md only):**` · `## Mobile drawer (sm:hidden)`) — **usually** | Overlay z-index, link stagger increments. Or refuse it outright: `No hamburger menu on mobile`. |
| 13 | Hero content, top→bottom | `### Hero Content (z-[2], relative)` (`HERO CONTENT (centered, text-center)` · `**Hero Content (vertically centered, left-aligned):**`) — **always** | The only universal body block. Badge → headline → subheadline → CTA buttons, each with verbatim copy and exact type values. |
| 14 | Secondary blocks | `## DASHBOARD MOCKUP (below the hero content)` (`### Now Playing Widget (bottom-right, z-20)` · `Bottom Stats` · `## Bottom 3-Panel Grid`) — **only-when** | Widgets, stat strips, logo marquees pinned inside the hero. |
| 15 | Animations | `## ANIMATIONS (defined in index.css)` (`### Custom CSS Animations` · `### Animation System (Framer Motion variants)` · `### Stagger Order`) — **usually** | Keyframes fenced, then a delay ladder. Or declare absence: `No custom animations`. |
| 16 | Responsive | `### Responsive Rules` (`### Responsive Breakpoints` · `RESPONSIVE BREAKPOINTS SUMMARY` · `## Responsive Behavior`) — **always** | A table, or folded into each element's class string. Cover three widths — phone, tablet, desktop. The corpus often skips the tablet mid-range; do not, because that is where two-column layouts break. |
| 17 | Closing | §4 — **always** | |

### 2.2 Shape B — landing page, 2–5 sections

Blocks 1–8 exactly as Shape A, then:

9. `### Page Sections (in order)` (`SECTION ORDER` · `## Page Structure (Index.tsx)`) — **usually.** A bare ordered list of the sections before you spec them.
10. Per-section walkthrough — **always.** One heading per section, numbered, with the region name and its framing in parentheses. Real dialects to copy:
    - `### SECTION 1: Hero (Video Background + Overlaid UI)` … `### SECTION 2: Black Panel (Gallery)`
    - `SECTION 1: HERO (Full viewport)` · `SECTION 2: ABOUT / INTRO (Full viewport)` · `SECTION 3: NFT COLLECTION GRID` · `SECTION 4: CTA / FINAL SECTION`
    - `Section 1 — Hero (video background)` … `Section 5 — Lime CTA card` … `Footer`
    - `## Section One — Hero` · `## Mid spacer` · `## Section Two — Capability`
    - `1. Navbar (absolute, transparent over hero)` · `2. Hero Section` · `3. Info Section ("Meet USD Halo.")` · `4. Backed By Section (marquee row)` · `5. Use Cases Section`
    Nest element specs one level deeper: `#### Navbar (centered floating pill)` / `#### Hero Content (bottom-aligned)`.
11. `### SVG Logo (used in About + Feature cards)` / `REUSABLE COMPONENTS` / `## Shared primitives` — **only-when** a mark or card repeats across sections.
12. `## Composition` — **usually.** An ordered render list ending in the global rules, e.g. *All section backgrounds are #F5F5F5. All headings use negative letter-spacing… Use font-medium (600) as the heaviest weight throughout.*
13. Closing — **always.**

### 2.3 Shape C — long page, 5–10 sections

Shape B, plus:

- A **data/state block immediately after setup** — **usually.** `### DATA CONSTANTS` (`DATA` · `STATE` · `ANIMATION VARIANTS` · `**Constants at the top of the file**` · `**State (useState)**`). Arrays of card content, video labels, nav items; the handful of booleans and indices.
- A **splash / loading screen as section 0** — **only-when.** `### SPLASH SCREEN` (`## Section 1: Loading Screen`).
- A **component-per-file numbered list** instead of region names — **only-when** the request implies multiple files: `1. Global Styles (src/index.css)` · `2. App Structure (src/App.tsx)` · `3. Hero Component (src/components/Hero.tsx)` · `4. Navbar Component…` · `5. HeroBadge Component…`.
- A **file tree near the end** — **usually.** `### File Structure` (`FILE STRUCTURE`), an ASCII `src/` tree in a code fence.

---

## 3. The specificity bar

Commit to numbers, not adjectives. Adjectives are only allowed in the four places listed in §3.3.

### 3.1 What must be pinned to a concrete value

| Value kind | Pinned as | Real examples |
|---|---|---|
| Brand / page colors | 6-digit hex; `rgb()`/`rgba()` when alpha matters | `#efeee9` · `#0C0C0C` + `#D7E2EA` · `#010828` + `#EFF4FF` + `#6FFF00` · `#F6E4CF` + `#321C04` · `#EFFDF0`/`#1a3d1a`/`#E86A10` · `#A068FF` + `#060218` · `#F5F5F5` + `#2B2644` · `#ef4d23` + `#0b0f1a` · `#58CC02` · `#0c0c0c` + `#3D81E3`. Two near-identical limes were deliberately distinguished: `#DCFF00` vs `#D8F90A` |
| Design-token sets | shadcn-style HSL triplets, **no `hsl()` wrapper** | `--background: 0 0% 0%` · `--card: 0 0% 5%` · `--secondary: 0 0% 12%` · `--muted-foreground: 0 0% 65%` · `--accent: 170 15% 45%` · `--border: 0 0% 20%` · `--ring: 0 0% 40%` · `--primary: 119 99% 46%` · `--radius: 0.5rem` · `--bg: 0 0% 4%` `--surface: 0 0% 8%` `--text: 0 0% 96%` `--stroke: 0 0% 12%`. State the convention: *"in HSL (no hsl() wrapper in the variable, just the values)"* |
| Spacing / padding | full responsive Tailwind string, unbroken | `px-6 py-5 md:px-12 lg:px-16` · `px-5 sm:px-6 md:px-12 lg:px-16` · `px-6 pb-10 pt-12 sm:pb-12 sm:pt-16 md:px-12 md:pb-16 md:pt-20 lg:px-16` · `py-9 px-[15px]` · `pt-[190px]` · `gap-[150px]` · `padding: 19px 36px` · `paddingTop: 'calc(8rem - 75px)'` |
| Container widths | exact px/rem max-width | `max-w-[1400px]` · `max-w-[1831px]` · `max-w-[1340px]` · `max-w-[88rem]` · `max-width: 1600px` · `max-width: 1200px` · `max-w-[440px]` · `640px` (email width) · fixed design width `896px` for a scaled dashboard |
| Type sizes | breakpoint ladder, viewport unit, `clamp()`, or a fixed giant | `text-3xl sm:text-4xl md:text-5xl lg:text-6xl xl:text-7xl` · `text-[26vw] sm:text-[24vw] md:text-[22vw] lg:text-[20vw] xl:text-[19vw] 2xl:text-[20vw]` · `clamp(96px, 18vw, 280px)` · `text-[220px]` · `text-[200px]` · `295.751px` |
| Line-height | unitless decimal or `leading-[…]`; sub-1 on display | `0.78` · `leading-[81%]` · `line-height: 0.75` · `leading-[0.79]` · `leading-[0.85]` · `lineHeight: 0.88` · `leading-[0.92]` · `line-height: 1.03` · `leading-[1.65]` body |
| Letter-spacing | negative on display, positive on micro-labels | `-0.02em` · `-0.035em` · `-0.05em` · `-0.07em` · `-1.44px` · `-1.5px` · `-2.46px` · `-4px` · `-6px` · `-24.6459px`; inverse `0.12em` · `0.18em` · `0.28em` · `0.4em` · `tracking-[3px]` |
| Border radius | exact px/rem, or `rounded-full` | `rounded-[48px]` · `rounded-[44px]` · `rounded-[40px] sm:rounded-full` · `rounded-[32px]` / `rounded-b-[32px]` · `rounded-[1.5rem] md:rounded-[3rem]` · `rounded-[18px]` · `border-radius: 1335px` · `border-radius: 80%` one-sided · `--radius: 1rem` |
| Shadows | full multi-stop `box-shadow` | `inset 0 1px 1px rgba(255,255,255,0.1)` (the liquid-glass inset) · `4px 4px 4px rgba(0,0,0,0.05), inset 0 1px 1px rgba(255,255,255,0.15)` · `--shadow-dashboard: 0 25px 80px -12px rgba(0,0,0,0.08), 0 0 0 1px rgba(0,0,0,0.06)` · `shadow-[0_40px_100px_-20px_rgba(0,0,0,0.03)]` · `shadow-[0_-20px_80px_rgba(0,0,0,0.35)]` · `text-shadow: 0 0 40px rgba(255,255,255,0.4), 0 0 80px rgba(255,255,255,0.2), 0 0 120px rgba(255,255,255,0.1)` · `shadow-[3px_3px_0px_rgba(17,17,17,0.5)]` |
| Breakpoints | Tailwind defaults, restated when they matter | `sm: 640px, md: 768px, lg: 1024px, xl: 1280px` · `max-md:` · `min-[400px]:` · custom `mobile: max 809.98px` / `md-tablet: min 810px, max 1199.98px` · raw `@media (max-width: 1500px) / (1100px) / (640px)` · `100dvh` / `min-h-svh` / `supports-[height:100svh]:min-h-[100svh]` |
| Easing curves | named cubic-bezier or framer array | `cubic-bezier(0.22, 1, 0.36, 1)` — the house curve · `cubic-bezier(0.16, 1, 0.3, 1)` · `cubic-bezier(0.76, 0, 0.24, 1)` · `cubic-bezier(0.4, 0, 0.2, 1)` · `cubic-bezier(0.77, 0, 0.175, 1)` · `cubic-bezier(0.34, 1.56, 0.64, 1)` (overshoot) · GSAP `power3.out`, `ease: "none"` |
| Durations & delays | ms or s, tabulated as a ladder | `0.1s → 1s` in 0.1s steps · `100/220/340/460/620ms` · `0.4/0.8/1.1/1.3/1.4s` · `50ms`/`60ms`/`75ms` mobile-link increments · `150 + i*70` ms · `index * 120ms` · `staggerChildren: 0.05 / 0.08 / 0.15` · video fades `500ms` in / `550ms` out at `0.55s` remaining / `100ms` gap · marquee duration **derived per marquee** from group width at a fixed px/s speed (`10s`–`40s` is the observed range, but never share one value across two marquees of different widths — effects-and-type §2.9) |
| Opacity ladders | fractional Tailwind or decimals | `text-white` → `/90` → `/80` → `/70` → `/60` → `/50` → `/40` · `bg-white/[0.06]` · `bg-white/[0.03]` · `rgba(255,255,255,0.01)` glass fill · video `opacity: 60%` |
| Aspect ratios | explicit `aspect-[…]` or inline | `aspect-[329/246]` · `aspect-[438/346]` · `aspect-video` · `aspect-[4/3]` · `aspect-[3/1]` · `aspect-ratio: 2/3` · `aspectRatio: '640 / 820'` · `aspect-square md:aspect-video lg:aspect-auto` · `pb-[100%]` square trick |
| UI copy | verbatim, in quotes, punctuation and typos preserved | See §5.1. |
| Asset URLs | literal, never a placeholder | Always paired with a substitution ban: `## Exact asset URLs (do not substitute)`. |

### 3.2 How precise to go

These are the corpus's own high-water marks. Match this register when a value is load-bearing:

- `Letter spacing: -2.46px` and `Line height: 0.95`
- `letter-spacing: -24.6459px` on a `295.751px` "404"
- `w-[14vw] sm:w-[14.375rem] md:w-[10.78125rem] lg:w-[16.77rem]`
- `427.5px` carousel card width
- `absolute left-[48.5%] md:left-[47.5%] lg:left-[48.5%] -translate-x-1/2 bottom-[32%]` — a typewriter hand-positioned onto a phone screen inside a video
- `linear-gradient(247.3282658084845deg, rgb(255,255,255) 2.5334%, rgba(255,255,255,0.4) 93.612%)`
- `flex-1` vs `flex-[1.265]` for a 3-photo bleed strip, max-heights `min(70vh, 55vw)` and `min(85vh, 70vw)`
- orbit diameters `353px, 501px, 649px, 797px` at `30s, 40s, 50s, 60s`, radii `177px, 251px, 325px, 399px`
- `hue-rotate(-55deg) saturate(250%) brightness(1.2) contrast(1.1)`
- `translate-y-[-50px]`, described as "shifted **exactly** 50px upwards"
- `margin-top: calc(-6vh - 40px)`
- *"extremely tight leading (0.79, 0.9, 0.95, 1.05)"*

### 3.3 The only places vagueness is allowed

1. **What a video depicts.** Give the URL and say nothing about content. The one full description in the corpus: *"abstract 3D forms (hanging white cables with glowing gold tips → organic white spherical / brain-like folds with warm orange core), soft blue-grey mist / grain background, floating bokeh particles. 1920×1080."*
2. **Decorative glow geometry.** *"a large horizontal SVG ellipse glow in the center-top area with a cyan/dark green hue, using a 25px Gaussian blur filter"* · *"a subtle, layered gradient glow in the top-left (using blurred ellipses in light blue #60B1FF and #319AFF)"* · glows named only by colour ("purple glow / yellow glow / pink glow").
3. **Standard brand path data**, explicitly delegated: *"custom inline SVGs (w-4 h-4 fill="currentColor", viewBox 0 0 24 24): X (Twitter), LinkedIn, Facebook — standard brand path data"*.
4. **A few shape descriptions:** *"a geometric flower/clover SVG icon"* · *"5 grayscale SVG logos (e.g., placeholder logos for tech companies) spaced at gap-[100px]"*.

Anti-model: the corpus's least precise file says `"subtle shadow"`, `"Slightly lighten backgrounds on hover"`, `"Size: 5xl (mobile) to 96px (desktop)"`. Do not write like that.

### 3.4 A pinned value is worthless if the build can silently discard it

Four ways a fully-specified value still fails to reach the screen. Write around all
four, because none of them produces an error anywhere.

**Never override a shared primitive's colours through `className`.** The corpus habit is
to define `<ButtonPrimary>` once and then write *"inverted for this panel only —
`bg-[color:var(--paper)] text-[color:var(--ember)]`"*. The primitive already carries
`text-[color:var(--paper)]`; both utilities have identical specificity, so the winner is
decided by their order in the generated stylesheet, not by which one you wrote later.
Tested across three builders, this produced a paper-on-paper button — an unlabelled
rectangle — in all three. Give the primitive an enumerated prop instead, and say the
override route is closed:

```
<Button tone="ink" | "paper" | "ember">
  ink    → bg-[color:var(--ink)]   text-[color:var(--paper)]  hover:bg-[#2A2521]
  paper  → bg-[color:var(--paper)] text-[color:var(--ink)]    hover:bg-white
  ember  → bg-[color:var(--paper)] text-[color:var(--ember)]  hover:bg-white
```

> Primitives are styled only through their own props. Do not pass colour, background or
> border utilities to a primitive via `className` — a conflicting utility pair resolves by
> stylesheet order and the loser is invisible, not obviously wrong.

The same applies to any primitive a page needs in a second colourway: `Eyebrow`, `Rule`,
chips, badges, icon buttons. Enumerate the variants in the shared-primitives block.

**A prop you name but never enumerate has specified nothing.** The rule above is usually
applied to colour and then forgotten for space, which is the more expensive half: the
gutter string and the section-padding string decide where every element on the page sits.
Writing *"`<Container as>` is the max-width string from the spacing block, `<Section pad>`
is the padding string"* names two props, enumerates neither, and hands the builder a
component it has to invent — and a builder that invents `pad` will sooner or later default
it to nothing. A tested 11-part spec did exactly this. Its colour primitives, each with a
full value table, came back correct on both builders. Its two spacing primitives, the only
ones in the document without a table, came back with no gutter and no rhythm on the one-shot
builder: every heading flush to the viewport edge, and one section's link row overlapping
the next section's eyebrow. Give them the same treatment as colour:

```
<Container>           mx-auto max-w-[1340px] px-5 sm:px-8 md:px-12 lg:px-16
<Section pad="…">
  pad="section"       py-20 sm:py-24 md:py-32 lg:py-40   ← default when pad is omitted
  pad="band"          py-6 md:py-8                        ← status strips, marquees, breadcrumbs
  pad="none"          (no vertical padding — the section sets its own)
```

> Every top-level block on every page is a `<Section>` wrapping a `<Container>`. There is
> no third way to lay out a block, and neither string is written anywhere except inside
> those two files.

**Ship the two spacing primitives as complete files, not as strings to be transcribed.** A
table row is an instruction to *author* a component; a file is an instruction to *copy* one.
That difference is where the gutter dies. Given the string, a weak builder writes the
component from memory a few hundred tokens later and reproduces it partially — the pattern is
always the same: the `max-w-[…]` token survives because it is the part that looks structural,
and `mx-auto` and the `px-…` ladder drop off because they look decorative. The result is a
container that constrains width but neither centres nor pads: every heading at x≈0, the left
edge of the buttons shaved off, and a wide dead margin down the other side. So paste the
finished source, both files, and say it is verbatim:

```tsx
// src/components/ui/Container.tsx — copy verbatim, do not restyle
export const Container = ({children}: {children: React.ReactNode}) => (
  <div className="mx-auto w-full max-w-[1340px] px-5 sm:px-8 md:px-12 lg:px-16">
    {children}
  </div>
);
```

The same applies to `Section`. Nine lines of prompt buys the one thing a class-string table
cannot: there is no step at which a fragment can go missing. Keep the enumerated table too —
it is what makes the props legible — but the file is what gets built.

State the string **once**, in the primitive. A container that appears in a JSX example, then
again as a bullet in the spacing block, then again as a named primitive gives a weaker
builder three versions of the same instruction to choose between; it will satisfy one and
drop the other two. Then make the absence countable in the closing block — the container
string appears in exactly one file, and `<Container` appears at least once per section —
copying the string character-for-character from your own global block, because a count keyed
to a near-miss returns zero matches on correct code. This is the one failure class that a
builder with no eyes can still catch. See [self-verification.md §4](self-verification.md).

**Anchor overlays to a box, not to a percentage of an image.** `absolute bottom-[22%]`
inside an `object-contain` well lands in a different place on every source image, because
each one letterboxes differently. Use `bottom-0` / `inset-x-0` so the well's own edge is
the reference. And check whether the overlay is repeating text that already appears
directly below it — an overlaid product name above a caption bearing the same name is
noise the builder will faithfully reproduce.

**Give a positioning word only one possible reading.** *"A bottom meta row,
`flex items-center gap-6 pt-10`"* was read by two of three builders as an instruction to
pin the row to the bottom of the hero, which sent it out of the content stack and into a
collision with the section below. The `pt-10` says it is in flow; the word "bottom" says
it is not. Write *"the last row of the content stack"* when you mean DOM order, and
`absolute bottom-0` when you mean position.

### 3.5 Three spacing failures the primitives do not prevent

The primitives above stop a value from being *lost*. They do not stop a correctly-applied
value from producing the wrong result, and these three do it on every build that hits them.

**Where two blocks of the same tone meet, only one of them gets the pad.** Section padding
is what separates a block from its neighbour, so it reads as a separator only when there is
something to separate. Two consecutive blocks on the same background each contributing
`lg:py-32` produce **256px of uninterrupted empty page** with no edge, no rule and no colour
change anywhere in it. It does not read as generous spacing; it reads as a section that
failed to load.

This has one reliable trigger and it is the end of every page: a closing CTA block followed
by the footer, both on the raised tone, both taking the default pad. State the tone of each
block in sequence when you write the page, and wherever two consecutive tones match, give
the second `pt-0` and let the first block's bottom pad be the whole gap:

```
Section 6  CTA      tone="raised"  pad="section"
Footer               tone="raised"  pt-0  ← same tone as the block above it
```

The alternative is to change the tone at the join, which makes the padding legible as a
boundary and lets both blocks keep the full pad. Either is fine; leaving both at the default
on one tone is not. The same arithmetic applies to any two stacked `tone="ink"` sections,
which is the common case in the middle of a long dark page — alternate the tone, or halve
the join.

**A shared footer borrows `pt-0` from the block above only if that block is the same tone on
every route.** The footer is authored once and rendered under every page, but the block above
it is not the same block on every page — a closing CTA here, a form there, a plain text
section elsewhere, each with its own tone. Zeroing the footer's top pad because *one* page —
usually the home page's closing CTA — happens to share the footer's tone strands every other
route: where the tone above differs, the join is already a legible boundary, so a `pt-0`
footer presses its first row flush against that seam while the section above still pays its
full bottom pad, giving a large empty band and then a cramped footer with no breathing room
above the logo. So a shared footer keeps its own top pad and lets any tone change be the
boundary; if the home page's closing CTA must butt seamlessly against it, put the `pb-0` on
that CTA — the block that is same-tone on that one page — not on the footer that serves all
of them. The verification follows: check the footer join on a route whose pre-footer section
is a *different* tone from the footer, not only the home page. A check that inspects the home
page alone passes the exact configuration that fails on every other route.

**`aspect-[…]` belongs to media wells and nowhere else.** An aspect ratio on a box whose
contents are an icon and two lines of text sets a height the content cannot fill, and the
leftover becomes a void inside the card — a 4:5 ratio on a 230px column is a 287px box
holding about 120px of content. Text cards are sized by their padding: `p-6` for the
content, `h-full` on the card so a grid row equalises to its tallest sibling, and the height
follows the copy. Reserve `aspect-[…]` for the image or video well itself, where the ratio
exists to stop the page reflowing when the file loads.

The tell that this went wrong is a card whose text is bottom-aligned against its lower
padding with a gap above it. If a grid mixes cards of visibly different content lengths,
`h-full` plus `items-stretch` is what levels them — never a fixed ratio, which levels them
by adding emptiness to the short ones.

**A card's internal padding is never greater than the external gap around it.** This is
the one-line test for whether a layout reads as cramped and empty in the same screen: a
card holding `p-8` of internal padding inside a grid whose `gap-4` separates it from its
neighbours has more air *inside* each box than *between* the boxes, so the boxes read as
merged into one panel while each one individually feels padded-out and sparse. State both
numbers together and check the inequality before shipping either: content cards — pricing
tiers, feature cards, testimonials — carry `p-6` (24px) as a floor for internal padding,
and the grid or flex `gap` that separates them from their siblings is equal to or greater
than that floor, never less. A compact stat tile or a dense data row is the deliberate
exception and states its own smaller floor rather than inheriting the content-card one.

**Section-level padding is not one value copied down the page.** The `pad="section"`
ladder in prompt-anatomy §3.4 is the *default*, not the ceiling. A page that gives every
section — hero, proof, pricing, footer band — the identical padding value reads as
uniformly cramped in the sections that deserve room and uniformly generous in the ones
that don't, because "generous" and "cramped" are relative to what the section is doing.
Weight it by role: the hero and the section carrying the primary proof earn the top of the
ladder or above it — `py-32 md:py-40 lg:py-48` where the default tops out at `lg:py-40` —
and a connective section between two heavier ones can sit at the ladder's low end without
reading as broken, because its job is to be a beat, not a destination. Say which sections
got the lift and why in one line each; a spec that varies the padding with no stated reason
reads as inconsistency rather than as intentional pacing.

**A full-height hero needs both offsets stated, not one.** `min-h-[100dvh]` with
`flex flex-col justify-end pb-20` looks correct and fails on a short viewport: `justify-end`
drives the stack into the floor, and on a laptop at 800px — or inside a preview pane, which
is shorter than the window — the last row lands under the fold with the bottom pad
collapsed. Give the content wrapper an explicit top offset that clears the fixed nav *and*
a bottom offset, so neither can be squeezed out:

```
<div className="relative z-10 flex min-h-[100dvh] flex-col justify-end pt-28 pb-20 md:pb-28">
```

Then check the stack against the space it actually has. At 1280×800, minus an `h-20` nav and
those two offsets, a hero has roughly **570px** of usable height. An eyebrow, a display
headline at `text-7xl`, a two-line subhead and a button row spend nearly all of it — which
is the arithmetic behind the four-element cap on a hero stack, and the reason a fifth
element pushes the CTA under the fold rather than merely making the hero busy.

### 3.6 Breakpoints belong to the content, and to the component where one exists

The three-width responsive rule in Step 6 says *what* to specify at phone, tablet and
desktop. This is about *where the number comes from*: not a device preset, and not always
the viewport.

**Break where the layout actually stops fitting, not at 768px or 1024px because they are
the defaults.** A two-column hero with a text column that needs at least ~28ch to read
comfortably breaks when the column would drop below that measure — which on a real type
scale is rarely exactly 768px — not at a round number chosen because it is what every
framework ships. State the breakpoint as the content constraint that produced it: *"the
grid collapses to one column below the width at which the copy column would drop under
30ch,"* not *"collapses at md."* Then translate that into the nearest Tailwind step.

**Collapse late.** A layout that keeps its two-column, three-column or sidebar-plus-content
structure as long as it genuinely still fits stays legible and stable. Collapsing early —
dropping to a single column well before the wider layout would actually break — throws away
width the viewport had to offer and makes every intermediate size look under-designed, which
is the tablet gap this skill's three-width rule already exists to close.

**Prefer a container query over a viewport media query for anything that is a component
rather than the page shell.** A card, a pricing tier, or a sidebar module should adapt to
the width of the column it has been placed in, not to the width of the browser window — a
card that collapses to one column at `md:` behaves correctly in a full-width grid and
incorrectly the moment the same card is reused inside a narrower sidebar, because the
viewport is still wide even though the card's own box is not. State it as `container-type:
inline-size` on the parent and `@container` queries on the component, and reserve viewport
media queries (`sm:`, `md:`, `lg:` prefixes) for the page shell itself — the nav, the
overall grid, the section padding ladder — where there genuinely is only one container, the
viewport. Naming which kind a given breakpoint is prevents the common failure where a
component built and tested full-width silently breaks the first time it is dropped into a
narrower column, because nothing about a viewport media query ever told it that column was
narrow.



## 4. Prohibitions and closing moves

### 4.1 Why prohibitions carry the taste

An AI asked for "a modern hero" reaches for the same defaults every time: Inter or Roboto, a purple/indigo gradient, rounded cards in a 3-up grid, emoji in the badge, an icon library, a stat strip, a dark scrim over the video. Positive instructions do not displace those defaults — the model satisfies them *and* adds the defaults anyway. A one-line prohibition removes them outright. That is why negative constraints are the corpus's primary device for pinning taste, and why ~30 files close with a block of them.

State prohibitions as flatly as positive specs. Bold `NOT`, `EXACTLY`, `CRITICAL` when the model would plausibly guess wrong.

**There are two layers of prohibition and this section is only the first.** The lines in §4.2 are what the 88 corpus prompts literally wrote, and they remove a *default* — the wrong font, the wrong palette, the wrong container. They do not remove what a builder adds on its own initiative to make a page look designed: an eyebrow above every heading, a `Scroll` cue under the hero, `001 · Capabilities` over the feature grid, an em-dash in every other sentence. That second layer is [anti-slop.md](anti-slop.md), it is sourced from outside the corpus, and it is the layer that decides whether the page reads as chosen or as generated. Draw from both, and keep the combined list short enough that every line still earns its place.

### 4.2 Real prohibition lines to draw from

Stack and libraries:
- `No other UI libraries.`
- `No external packages beyond React and Tailwind.`
- `no icon libraries`
- `Default Tailwind config with no extensions`
- `no local assets`
- `do not download`

Colour and typography:
- `No cards, no purple, no Inter/Roboto.`
- `no cards, no pills, no glow, no purple`
- `No purple/indigo anywhere; palette is pure black, white, neutral-900, and white opacity variants`
- `No purple/indigo anywhere. Strictly monochrome black/white/gray.`
- `no colors or gradients beyond monochrome`
- `Strict grayscale only … No colored accents whatsoever`
- `Do not replace Inter with another display font`
- `Forced dark theme — no light mode toggle` · `No dark mode — light only` · `dark only, no light mode`

Layout and structure:
- `No purple, no cards-as-hero, no stat strips, no floating badges.`
- `No border classes anywhere — glass effect handles all borders via ::before`
- `No extra sections`
- `Do not remove the 80vh spacer`
- `No hamburger menu on mobile`
- `No title or description text above the scroller.`
- `Left: just the LogoMark (NO "Aura" word).`

Media and overlays:
- `No gradient overlays on the video`
- `NO dark overlay, NO gradient overlay, NO semi-transparent layer`
- `No overlays.`
- `NOT object-cover`
- `custom coded, NOT an image` · `not a charting library`
- `Do NOT use video.currentTime to reverse`
- `Do not use the old Pexels portrait`

Motion:
- `no CSS transitions` · `Custom JavaScript fade system (NO CSS transitions)`
- `No scrolling` · `no scroll`
- `Only transitions: hover:text-white on nav links, hover:bg-neutral-200 on the button.`
- `No animations are defined in this component — it is purely static styling.`
- `Do not animate the logo.`
- `Do not add any interface functionality, transition, fade-in, hover state, mouse-following effect, or extra content.`
- `Do not invent alternate copy, layout, fonts, colors, or effects.`

Do not add emoji, icons, or decorative flourishes that the spec did not name — the corpus quotes emoji only when they are literal UI copy (`Say hello! 👋`, `"Now with GPT-5 support ✨"`).

### 4.3 How to end the document

**`## Done means` goes last, always.** This is a deliberate departure from the corpus —
only two of the 88 files carry acceptance criteria, and it is the cheapest thing missing
from the other 86. It is the only block that gives the builder a way to catch its own
drift, and the only place a spatial bug can be described in terms the builder can check.
Write it from [self-verification.md](self-verification.md): observable checks at named
viewport widths first, then countable string invariants for a builder that cannot see the
page it produced.

Before it, pick one to three of these, in this order of preference:

1. **Negative-constraint block** — `## Do not` (`DO NOT` · `IMPORTANT NOTES:` · `**Important notes:**` · `### Notes`). The most reliable signal of the register; include one.
2. **Key technical notes** — `### Key Technical Details` (`### Key Technical Notes` · `Key CSS Details:` · `## TECHNICAL DETAILS`).
3. **Key design principles** — `## Key Design Principles` (`### KEY DESIGN RULES` · `Key Design Decisions` · `KEY DESIGN DETAILS`).
4. **Dependencies list** — `### Dependencies` (`KEY DEPENDENCIES`), e.g. `React, Tailwind CSS, Lucide React (ArrowLeft, Menu, X icons). Vite build system. No other libraries.`
5. **Composition / render-order recap** — `## Composition`, closing on the global rules.
6. **File tree** — `FILE STRUCTURE`, ASCII, fenced.
7. **Responsive table last.**
8. **Sign-off sentence** — `That's the complete specification. The entire app lives in a single App.tsx component with the CSS in index.css.` · `That is every detail needed to reproduce the hero section exactly as built.` · `Recreate this **exactly** as specified — same URLs, copy, spacing, z-order, timings, and font.` · `Reproduce exactly — fonts, gradient stops, noise filters, copy strings, animation delays, and the CloudFront video URL https://…`
9. **Gotcha clarification last** — the one wrong inference the reader will otherwise make: `Key clarification: The video URL is **not** from CloudFront. It is an HLS stream hosted on **Mux**…`
10. **Plain-English recap of the effect** — `## Summary of the Visual Effect`.

Rarer, only if the request asked for it: `### Accessibility`, an assets list repeated verbatim. Acceptance criteria appear in only two corpus files — that is a gap in the corpus, not a licence to skip them; see above.

---

## 5. Voice

### 5.1 Register

- **Second-person bare imperative. No hedging, no "please consider".** Verbs: `Build`, `Create`, `Recreate`, `Use`, `Load`, `Import`, `Apply`, `Add`, `Place`, `Stack`, `Set`, `Ensure`, `Map`, `Iterate over`, `Match`, `Reproduce`, `Track`, `Wrap`, `Extend`, `Override`.
- **After the opener, shift to declarative spec fragments** — noun phrase, colon, exact value, no verb. Write as if reading measurements off a finished design: dimensions, hex codes, easing curves and delays are **asserted, never proposed**. This is the single most important stylistic fact.
- **The reader is a peer engineer** who knows React/Tailwind/framer-motion. Never explain or justify a library. No tutorials, no "as you may know".
- **State exactness as an inline contract:** `(Must use exactly this URL)` · `Use this exact URL` · `## Asset URLs (exact)` · `CRITICAL corner masks to include` · `BUTTON SHADOWS (critical for the design feel)` · `these exact classes` · `must point to exactly this URL` · `Video Source: EXACTLY …`
- **Give the reason in the same breath as the value.** This is what separates the corpus from a bare spec dump: *"(slightly oversized, anchored from top)"* · *"(not non-breaking-space — letter-spacing -4px eats nbsp)"* · *"so the top portion of the video is cropped -- the interesting content is in the lower portion of the frame"* · *"to prevent edges from showing during the motion"* · *"Black background prevents flash before videos load"* · *"so the gradient only shows as a border"* · *"so mobile browser chrome doesn't clip the section"* · *"critical for scroll video length"* · *"so the blur is not clipped"*.
- **Pre-empt wrong inferences.** `(Note: these are Cloudinary URLs, not CloudFront…)` · `CTA pill (note: uses #D8F90A not the card lime)` · `NOT object-cover, instead w-full h-auto block`.
- **Quote all UI copy verbatim, never paraphrase** — headlines, subtitles, button labels, nav items, stats, placeholders, testimonials, including punctuation, emoji, and typos: `"we can guarding your data with utmost care, empowering you with privacy everywhere"` (typo preserved) · `"If you don't answer the questions, someone else will."` · `Ask me anything...` · `SECURE BY DESIGN. ZERO DATA LEAKS.` · `$8,450,190.32` · `"Design. / Disrupt. / Conquer."` · `01 / WATER WAVE`, `02 / GRIDWAVE` · `0/3,000` counter.

### 5.2 Formatting mechanics

- **Bold** for inline labels acting as headings (`**Fonts:**`, `**Background video:**`, `**Key details:**`), and for the words `exactly`, `exact`, `critical`, `CRITICAL`, `NOT`, `EXACTLY`, `required`, `pixel-faithfully`. Bolding the entire opening sentence is acceptable.
- **Bullets over prose, overwhelmingly.** Prose belongs only in the opener, in mechanism explanations, and in closing recaps.
- **Code-fence whenever a value is fiddly** — never describe where a paste will do. Fence: `.liquid-glass` and other CSS classes, `@keyframes`, `@font-face`, `:root` blocks, clip-path polygons, SVG `<path d="…">`, framer-motion variant objects, HLS.js setup, Tailwind config extensions, ASCII file trees.
- **Markdown tables** for asset inventories, animation matrices (`| Class | Keyframe | Duration | Easing |`), responsive summaries, colour lists, orbit placements.
- **`---`** between major blocks.
- **Inline exact values inside the sentence**, do not defer them to a table: *"Create a 200x200px floating card positioned above the main headline, shifted exactly 50px upwards using translate-y-[-50px]."* Paste Tailwind class strings whole and unbroken, even at 15+ utilities.
- **Describe layout in z-order and DOM order**, with the z-index in the heading itself.

### 5.3 Five excerpts to imitate

**(1) The fidelity contract.**
> Build a **single standalone page** (`index.html` + `styles.css` + `script.js`, vanilla — no frameworks, no build step, no local assets). Every image and font must be loaded from the **remote URLs below**. Reproduce all values verbatim; they are not approximations.

**(2) Taste expressed entirely as prohibitions.**
> Recreate this page **pixel-faithfully**. Single full-viewport hero. React + Tailwind CSS. No cards, no purple, no Inter/Roboto. Black/cream editorial portfolio look.
>
> …Cream `#efeee9` on dark/photo; no cards, no pills, no glow, no purple
>
> …Recreate this **exactly** as specified — same URLs, copy, spacing, z-order, timings, and font.

**(3) Mechanism spelled out to the defensive edge case.**
> "The video loops seamlessly with a custom JavaScript fade system (no CSS transitions): 500ms requestAnimationFrame-based fade-in on load/loop start, 500ms fade-out when 0.55 seconds remain before the video ends. A fadingOutRef boolean prevents re-triggering the fade-out from repeated timeUpdate events. On ended, opacity is set to 0, then after 100ms the video resets to currentTime = 0, plays, and fades back in. Each new fade cancels any running animation frame to prevent competing animations. Fades resume from the current opacity rather than snapping."

**(4) Reverse-engineering register — the value, then why it produces the look.**
> Exact Color Grade (CSS Filter): hue-rotate(-55deg) saturate(250%) brightness(1.2) contrast(1.1). This transforms the purple asset into a vibrant, high-end "Electric Brand Blue" that matches the primary CTA.
> Blending Mode: Must use mix-blend-screen to filter the black background.
> Scaling: scale-125 to make it massive and bleed slightly off-center.

**(5) A hard-won gotcha, flagged in caps, with the mechanism explained.**
> **CRITICAL:** Use `animation-fill-mode: backwards` (not `both` or `forwards`). Using `both` or `forwards` leaves a `transform` on the element after the animation ends, which breaks `backdrop-filter` on any child using `.liquid-glass`. `backwards` applies the "from" state before the animation starts but fully releases all properties when it finishes, so the glass blur works correctly.

Two more moves worth stealing: **name a technique before defining it** — `### CORE TECHNICAL CONCEPT: "MASKED CARDS"` followed by *"Sections 1 and 2 use a single large background image shared across multiple cards. Each card shows a different 'window' into the same image, creating a cohesive mosaic effect."* And **forbid the lazy implementation by name** — `5. Dashboard Preview (custom coded, NOT an image)` … *"The SVG chart uses a hand-crafted cubic Bézier path, not a charting library."*

---

## 6. Honest boundaries

This document style covers a single page of visual design. It does not cover the following, and inventing a house style for them would be fabrication. If the user asks for one of these, say plainly that it is outside what this style specifies.

**Never present in the corpus:**

- Routed multi-page sites — no React Router, no `/about` or `/pricing` routes, no page transitions. The largest scope attested is one page with 10 stacked blocks.
- Redesigns of an existing named site. Every example recreates its own design.
- Backend, API, or data layer — no endpoints, auth, database, env vars, or server actions. The only async is a fake `setTimeout(1000)` submit.
- State management libraries — no Redux, Zustand, Jotai, Context providers, or reducers. State is local `useState` + `useRef` + `useEffect`.
- Testing of any kind — no Vitest, Jest, Playwright, Cypress, Testing Library; no test file in any file tree.
- Component libraries — actively banned. The full whitelist is React, TypeScript, Vite, Tailwind, framer-motion / motion/react, GSAP, lucide-react, hls.js, `@splinetool/react-spline`, `shaders/react`, `@fontsource/*`, Bootstrap Icons (one glyph), Material Symbols (decorative). The shadcn HSL *token convention* is borrowed, its components are not.
- SEO, metadata, analytics — no `<meta>` descriptions, OG tags, structured data, sitemaps, or GA/Segment/Plausible. A document-head block covers fonts, favicon, and title only.
- Performance budgets — no Lighthouse targets, bundle limits, or LCP/CLS numbers. Only tactical moves: `lazy` on marquee GIFs, `React.lazy` + `Suspense` for Spline, `will-change`, `translate3d`, `passive` listeners, DPR capped at `min(devicePixelRatio, 2)`.
- Internationalisation — no i18n, locale switching, RTL, or translation keys. Copy is hard-coded English.
- Forms that actually submit — no validation schemas, `action`/`method`, honeypot, or reCAPTCHA.
- Dark/light mode toggles — explicitly refused.
- CMS, MDX, markdown rendering, or a blog data model.
- Cookie banners, consent flows, legal pages.
- Loading skeletons, error boundaries, empty states. The only loading UI is a decorative splash or a video poster.
- SSR, Next.js, Astro. Vite + React SPA, or vanilla HTML/CSS/JS.
- Comments in the produced code.

**Present but rare — optional garnish, not house style:** an `### Accessibility` block (~6 files; scattered `aria-label`, `aria-hidden="true"` on decorative videos, `alt` text — **no file discusses contrast ratios, focus order, keyboard navigation, screen-reader flow, skip links, or WCAG**, and several designs are deliberately contrast-hostile), `prefers-reduced-motion` (9 files), semantic HTML (~4), focus styles (2), explicit acceptance criteria (2 — rare in the corpus, but required by this skill regardless: §4.3), video posters (2), `crossOrigin`/`referrerPolicy` (5, only where canvas capture or CORS filters demand it).

**Four rules that follow from the boundaries:**

1. Default to a single hero section unless the request names a site or ≥3 sections.
2. Never emit a placeholder image instruction. Supply a real URL, or build the asset from CSS/SVG/DOM — type-as-logo, CSS blobs, hand-coded dashboards, inline SVG marks.
3. Do not add accessibility, testing, SEO, or state-management sections uninvited. If the user asks, say the style does not cover it rather than inventing one. The `## Done means` checklist is not testing and is not optional — it ships no test file and adds no dependency; it is a list of claims about the rendered page. §4.3.
4. Decide the scrim question explicitly — either specify the overlay values or state that there is none. Silence on this point is the one gap the corpus itself treats as an error.
