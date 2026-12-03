# Asset Playbook — which asset, where it goes, where to get it

Plan each visual around its place on the site and the user's source choice. Give the builder
one row per asset with its placement, target ratio and weight, and the instructions for
using the supplied file, finding stock or generating it. The stock searches below apply to
slots where the user wants stock or accepts it as a fallback.

---

## Table of contents

1. [Decision aid — layout → asset list](#1-decision-aid--layout--asset-list) · 2. [Universal asset rules](#2-universal-asset-rules)
3. [The slots](#3-the-slots) — 1 [hero video](#slot-1--full-bleed-hero-background-video) · 2 [video in a rounded card](#slot-2--video-inside-a-rounded--inset-container) · 3 [hero still image](#slot-3--full-bleed-hero-background-still-image) · 4 [hero-side product visual](#slot-4--hero-side-product-visual) · 5 [cutout PNG](#slot-5--transparent-cutout-subject-png) · 6 [orb / 3D](#slot-6--orb--3d-hero-object) · 7 [parallax scenery](#slot-7--parallax-scenery-layer-set) · 8 [foreground overlap strip](#slot-8--foreground-overlap-strip) · 9 [dashboard screenshot](#slot-9--below-fold-dashboard--product-screenshot) · 10 [card / bento media](#slot-10--feature-card--bento-cell-media) · 11 [avatars](#slot-11--avatar--testimonial-photo) · 12 [logo marquee](#slot-12--logo-strip--partner-marquee) · 13 [texture / grain](#slot-13--texture--grain--noise) · 14 [zero-file decoration](#slot-14--zero-file-decorative-slots) · 15 [brand mark + icons](#slot-15--brand-mark-and-icons) · 16 [footer visual](#slot-16--footer-visual)
4. [Sourcing quick reference](#4-sourcing-quick-reference) · 5. [The scrim decision](#5-the-scrim-decision) · 6. [Video attribute cheat sheet](#6-video-attribute-cheat-sheet) · 7. [Weight and fallbacks](#7-weight-and-fallbacks) · 8. [Failure modes index](#8-failure-modes-index)

---

## 1. Decision aid — layout → asset list

Read the design description, find each row that applies, collect the slots. That is the shopping list.

| The design has… | Slot you need | Files to acquire |
|---|---|---|
| Full-screen hero, motion behind the headline | Slot 1 | 1 MP4 landscape loop (+ 1 poster JPG) |
| Full-screen hero, motion that persists behind scrolling sections | Slot 1, `fixed` variant | same, 1 MP4 |
| Hero inside a big rounded card with page margin visible | Slot 2 | 1 MP4 or 1 JPG |
| Hero that reacts to scroll or cursor position | Slot 1, scrub mode | 1 MP4, short + high bitrate |
| Hero that plays forward then backward forever | Slot 1, boomerang mode | 1 MP4, ≤6s |
| Hero with 3–4 switchable moods/tabs | Slot 1, stack mode | 3–4 MP4s, matched grade |
| Still hero with slow zoom (Ken Burns) | Slot 3 | 1 JPG ≥2400px wide |
| Hero image that reveals a second image under the cursor | Slot 3, reveal-pair variant | 2 JPGs, identical framing |
| Two-column hero, copy left, visual right | Slot 4 | 1 transparent PNG or 1 JPG |
| A person / object cut out and layered over type | Slot 5 | 1 transparent PNG |
| Glowing sphere, glass orb, abstract 3D shape | Slot 6 | 1 WebM on black, or 1 Spline scene |
| Cinematic depth, several scenery planes moving at different speeds | Slot 7 | 3–7 transparent PNGs |
| Something crossing a section boundary at the bottom | Slot 8 | 1 wide transparent PNG |
| Product UI shown below the fold | Slot 9 | 1 PNG screenshot **or** zero files (hand-code it) |
| Bento grid, feature cards with media | Slot 10 | 1 asset per cell, or 1 large JPG for a mosaic |
| Testimonials, "trusted by 2,000 people" avatar row | Slot 11 | 3–9 square portraits |
| "As seen in" / partner logo row | Slot 12 | N brand SVGs, or zero files (type-as-logo) |
| A page that looks too clean / digitally flat | Slot 13 | zero files (inline SVG noise) or 1 tileable PNG |
| Soft colour glows, blobs, giant background word | Slot 14 | **zero files** |
| A logo in the navbar, icons on cards | Slot 15 | zero raster files; inline SVG + `lucide-react` |
| Footer with a visual anchor | Slot 16 | prefer reusing the hero asset |

If a row is not in this table, the honest answer is usually Slot 14: no file needed, build it in CSS.

## 2. Universal asset rules

Apply these to every asset in every prompt you write, without exception.

1. **Hoist all assets as named constants near the top of the prompt.** One block, before any section description: `HERO_VIDEO`, `HERO_POSTER`, `AVATAR_1..4`, `LOGO_SVGS`, `TEXTURE_PNG`. Never let a URL or path appear for the first time buried in section 7 of a prompt.
2. **Every asset gets a stated aspect ratio, orientation and rough file weight.** `16:9 landscape, ~1920×1080, target < 3.5 MB` is a complete spec; "a hero video" is not. Weight is what stops the user downloading a 40 MB 4K clip.
3. **Every asset gets an explicit placement and z-index.** Name the section, the position (`absolute inset-0`, `bottom-0 left-0`, `hidden lg:block right-[-200px]`) and the layer. Use the standard ladder: media `z-0` → decorative overlays `z-[1]`/`z-10` → content `z-10`/`z-20` → navbar `z-20`–`z-50` → mobile drawer `z-40`–`z-55`.
4. **Decorative layers get `alt=""` and `pointer-events-none`.** If the image carries meaning, give it a short role phrase instead: `alt="Portrait"`, `alt="Dental implant procedure"`, `alt="Smiling patient"`.
5. **Video layers get `aria-hidden="true"`** on top of their playback attributes. A background loop is not content.
6. **Say which files are placeholders and what shape the real one must be.** Use paths that read like a real project tree — `src/assets/logo.png`, `/hero-poster.jpg`, `/texture.png`, `avatar-1.png` — never `placeholder.com`, Lorem Picsum, or `[YOUR IMAGE HERE]`.
7. **Preload when playback must be instant.** `preload="auto"` on any video that will be seeked; `new Image()` on mount for a set of images that cross-fade or swap.

### User uploads

1. **Collect only what is missing.** Reuse files already attached or present in the target
   project. Otherwise ask in chat, “Would you like to attach your photos or videos here,
   paste hosted media links, or add the files in the website builder later? If a file belongs
   in a particular section, tell me which one.” For a large video, a share link or a later
   upload is enough. This is a handoff of design assets. Add a visitor-facing upload control
   only if the website brief calls for one.
2. **Map the files.** Use the original filename or supplied project path. Respect the user's
   placements and distinguish inspiration images from files meant for publication. If a
   photo or clip can be inspected, use its subject and framing to suggest a placement. Ask
   one focused question when the answer matters, such as which of two clips opens the page.
   Record dimensions or duration as observed only if verified. Label design targets as targets.
3. **Hand off each asset by source.**
   - **Direct public media URL intended for the site.** Copy the exact URL, including its
     query string, into the prompt's asset list. Name the placement and tell the builder
     to load the photo or video directly from that URL. It requires no project upload.
     A direct URL serves the media itself without sign-in. Share pages and private or
     expiring file links go through the import case below.
   - **Attachment or existing project asset.** Map a file already in the builder to its
     existing project-relative path or asset name. For a file attached only in the
     prompt-writing chat, give its exact attachment name and a planned project-relative
     destination, for example `studio-tour.mp4 → public/media/studio-tour.mp4 → homepage hero`.
     The user attaches the file in the target builder if it is missing there. Pasting the
     text prompt carries the filename only.
   - **Share link for import or missing file.** Treat a share page, private link or temporary
     URL as an import source. If the file is still unavailable, mark the slot **awaiting
     import** or **awaiting upload**, keep writing the prompt and reserve the space with the
     specified background. Use a project-relative path once the file is imported. A stock
     or generated substitute requires the user's choice for that slot.
4. **Give the user a handoff list in chat.** List only the files they still need to attach or
   import in the target builder. For example, for a hosted hero MP4 and an About JPG attached
   in this chat, preserve the MP4 URL in the prompt and list only the JPG in the handoff.

---

## 3. The slots

### Slot 1 — Full-bleed hero background video

**What belongs here:** a 5–15s ambient or abstract loop with no cuts, no faces looking at camera, no on-screen text. It is atmosphere, not content.

**Aspect / orientation:** landscape 16:9, ~1920×1080. Because `object-cover` crops it, the ratio matters mostly for choosing `object-position`.

**Base recipe:**
```jsx
<section className="relative min-h-[100dvh] w-full overflow-hidden bg-black">
  <video
    src={BG_VIDEO}
    autoPlay muted loop playsInline
    aria-hidden="true"
    className="absolute inset-0 w-full h-full object-cover"
  />
  {/* optional scrim — see §5 */}
  <div className="relative z-10">…content…</div>
</section>
```
`bg-black` on the container is deliberate: *"Black background prevents flash before videos load."*

**Persist behind a scrolling page:** swap `absolute` for `fixed` — `<div className="fixed inset-0 z-0 pointer-events-none">` behind all sections.
- **Oversized framing (very common — moves the focal point or hides edges):** `w-full h-[130%] object-cover object-top` · `lg:scale-[1.2]` · wrapper `scale-[1.15] origin-top overflow-hidden` · `style={{ width: "120%", height: "120%" }}` with `left-1/2 -translate-x-1/2 top-0 object-top` · `115% width and height`, centered horizontally, anchored to top with `object-top` focal point · `scale-105 transition-transform duration-1000` · `scale-[1.08] origin-center` specifically so GSAP parallax never exposes an edge · `translate-y-[17%]` as transform-based reframing.
- **`object-position` when framing matters:** `object-bottom` · `object-[65%] lg:object-center` · `object-position: 70% center` · `object-right lg:object-right-bottom` · `object-center` · the full responsive ramp `80% center` → `right center` → `center center`.

Framing language worth reusing verbatim: *"The video is shifted down by 17% (translate-y-[17%]) so the top portion of the video is cropped — the interesting content is in the lower portion of the frame."*

**Playback-mode variants** (pick one; attributes differ — see §6):

| Mode | What changes | Extra spec |
|---|---|---|
| **Ambient loop** (default) | nothing | `autoPlay muted loop playsInline` |
| **JS crossfade loop** | drop `loop`; fade the seam | fade-in 500ms on `canplay`; on `timeupdate`, when `duration - currentTime <= 0.55s` fade out over 500ms; on `ended` set opacity 0, wait 100ms, `currentTime = 0`, `play()`, fade in. Guard with a `fadingOutRef` boolean and cancel the previous rAF id each fade |
| **Scroll / mouse scrub** | drop `autoPlay` and `loop` | mouse: `delta = currentX - prevX`; `targetTime += (delta / window.innerWidth) * SENSITIVITY * video.duration` with `SENSITIVITY = 0.8`; clamp `[0, duration]`; chain the next seek on `onSeeked`. Scroll: `progress = scrollY / (scrollHeight - innerHeight)` clamped 0–1, `smoothed += (target - smoothed) * 0.12` per rAF, plus a `div h-[80vh]` spacer (critical for scroll video length). Gate on `window.innerWidth >= 1024`; below that set `video.autoplay = true; video.play()` |
| **Canvas boomerang** | drop `autoPlay` and `loop`; add `crossOrigin="anonymous"` | play once capturing frames via `requestVideoFrameCallback`, cap capture at `MAX_WIDTH = 960`; on `ended` hide the video and ping-pong the frame index at `1000/30` ms. **Do NOT use `video.currentTime` to reverse — the boomerang uses the captured `frames[]` array only** |
| **Multi-video stack** | 3–4 videos absolutely stacked | active `opacity-100`, others `opacity-0`, `transition-opacity duration-[1200ms] ease-in-out` (or 1000ms ease-in-out). Labels double as the switcher UI |
| **HLS stream** | `.m3u8` source | `if (video.canPlayType("application/vnd.apple.mpegurl")) video.src = url; else if (Hls.isSupported()) { … }` — always include the Safari-native branch. Set `enableWorker: false` for sandboxed environments. Call `video.play()` after `Hls.Events.MANIFEST_PARSED` |

**When the footage does not exist yet.** Follow the source chosen for the hero. For an upload,
reserve the frame until the clip arrives. For stock, use the footage search below. For AI,
use the builder's video tool when available or give the user the video prompt from
ai-asset-generation §5. If an interim poster is available and fits the user's source choice,
identify it as temporary. It occupies the same `absolute inset-0 object-cover` frame,
pre-scaled `1.08`, carrying the same parallax target, so dropping the `<video>` in later is a
one-element swap with no layout change and no retuning. State the path the file will occupy.
What it must never be is an unannounced substitution — a document whose hero is a video and
whose build is a still, with nothing saying so, leaves the user comparing a screenshot against
the spec to work out what happened.

**Sourcing.** Search Coverr and Pexels Video for: `"abstract dark gradient loop"`, `"slow motion ink in water"`, `"aerial fog over mountains"`. Mixkit for graded cinematic clips. Adjust the noun to the brand: fintech → `"macro light refraction"`; wellness → `"morning light through leaves"`; dev tools → `"long exposure city lights night"`. Filter to 1080p, not 4K.

**Bad candidate for this slot:** hard cuts or a scene change mid-clip (the loop point will jump); burnt-in text or watermarks; a recognisable face or logo; a busy mid-frame where the headline lands; anything over ~10s (weight for no benefit); vertical footage; footage whose first and last frames differ wildly, which makes any loop visible.

**Failure modes → fix:** black flash → `bg-black` on the container. Visible edge during parallax → pre-scale the wrapper `1.08`–`1.2`. Mobile browser chrome clipping the section → `min-h-[100dvh]`, `min-h-svh`, `supports-[height:100svh]:min-h-[100svh]` — *"Use 100dvh so mobile browser chrome doesn't clip the section."* Prefer the `min-h` form: a fixed `h-[100dvh]` clips the bottom row of any content stack taller than the viewport on a short laptop. Autoplay blocked on iOS → `muted` + `playsInline` are non-negotiable. Video eating clicks → `pointer-events-none`.

### Slot 2 — Video inside a rounded / inset container

**What belongs here:** the same kind of loop as Slot 1, but clipped by a rounded card with page background visible around it. Choose this when the design has visible page margin at the top of the hero.

**Aspect / orientation:** landscape; the container height is usually viewport-derived, so the clip just needs to survive a crop.

**Treatment:**
```jsx
<section className="relative w-full max-w-[1536px] h-full rounded-[1.5rem] md:rounded-[3rem] overflow-hidden">
  <video className="absolute inset-0 w-full h-full object-cover object-[65%] lg:object-center z-0" … />
</section>
```
Real container specs to pick from: `rounded-[48px] … h-[600px] … shadow-[0_40px_100px_-20px_rgba(0,0,0,0.03)] border border-slate-200/50` · `rounded-2xl md:rounded-[2rem] overflow-hidden` inside a section with `p-4 md:p-6` · `rounded-2xl sm:rounded-3xl` with `min-h-[calc(100vh-24px)] sm:min-h-[calc(100vh-32px)] md:min-h-[calc(100vh-48px)] lg:h-[calc(100vh-48px)]` · `relative w-full h-[calc(100vh-24px)] sm:h-[calc(100vh-32px)] overflow-hidden bg-[#d9d9d9] rounded-2xl sm:rounded-3xl` · `rounded-2xl overflow-hidden` at `height: calc(100vh - 96px)` inside `flex-1 px-6 pt-20 pb-6 flex items-end` · `rounded-b-[32px]` clipping only the bottom · `rounded-3xl overflow-hidden h-[400px] md:h-[500px]`.

The rounded container clips everything inside it together: *"Entire hero (video + content + dashboard) is clipped together by the rounded container, so the dashboard cards bleed off the bottom edge."* **Inverse-radius corner masks** (when the page background should notch into the card): two SVGs, `viewBox 0 0 56 56`, `fill="#f0f0f0"` (the page bg), paths `M56 56V0C56 30.9279 30.9279 56 0 56H56Z` (top) and `M56 56H0C30.9279 56 56 30.9279 56 0V56Z` (left), both `pointer-events-none`, sized `w-[1.5rem] sm:w-[2rem] md:w-[3.5rem]` and negatively offset.

**Sourcing.** Same searches as Slot 1, but prefer clips with a clear centre subject since the corners are rounded away: `"slow aerial coastline"`, `"studio product turntable"`, `"soft focus office daylight"`.

**Bad candidate:** anything with important content in the extreme corners; footage that already has rounded-corner framing or a device mockup baked in.

**Failure modes → fix:** forgetting `overflow-hidden` (the video escapes the radius); the video not filling a `min-h` container on mobile; no opaque fallback while loading → set the card bg to a brand tone (`bg-[#1a1d2e]`, `bg-[#6b6b6b]`, `bg-[#d9d9d9]`).

### Slot 3 — Full-bleed hero background still image

**What belongs here:** one photograph, when the design wants stillness plus a slow zoom or a spotlight mechanic. Cheaper and lighter than video; use it whenever motion adds nothing.

**Aspect / orientation:** landscape, ≥2400px on the long edge so it survives `cover` on a wide desktop.

**As a CSS background (most common):** `background-size: cover; background-position: center; background-repeat: no-repeat;` · `bg-center bg-cover bg-no-repeat` on a `z-10` layer · inline `style={{ backgroundImage: url(...) }}` on the `<section>` with `relative min-h-[100svh] overflow-hidden bg-cover bg-center flex flex-col` · `background: url(...) center center / cover no-repeat` on the root · injected through a `::before` pseudo-element covering the full section. **As an `<img>`:** `absolute inset-0 h-full w-full object-cover` with `alt=""`.
- **Motion on a still:** `hero-zoom` = `scale(1.12) → scale(1)` over **1.8s cubic-bezier(0.16,1,0.3,1)** — a slow Ken Burns. Or `anim-fade-in` opacity 0→1 over **1.2s ease-out**, no delay.
- **Responsive reframing:** rotate the image `90deg` below `810px` *"to fill portrait viewport"*; shift `background-position: 60% center` → `center` at `md`; per-breakpoint sizing `background-size: 90%` ≤768px, `100%` ≤480px.
- **Fixed background behind scrolling content:** `-z-10`, requested at `&w=1920&q=85` equivalent sizing.

**Variant — cursor-reveal pair (needs two images).** Base image at `z-10`, reveal image at `z-30`/`z-25`, both `bg-center bg-cover bg-no-repeat`, reveal layer `pointer-events-none`. A hidden `<canvas>` (`absolute inset-0 pointer-events-none`, `style={{display:'none'}}`) sized to `window.innerWidth/Height` on mount + resize draws a radial gradient at the cursor and is exported via `canvas.toDataURL()` into `maskImage` / `-webkit-mask-image` with `maskSize: '100% 100%'`. **`SPOTLIGHT_R = 260`. Gradient stops: `0 → rgba(255,255,255,1)`, `0.4 → 1`, `0.6 → 0.75`, `0.75 → 0.4`, `0.88 → 0.12`, `1 → 0`.** Cursor smoothed `smooth.x += (mouse.x - smooth.x) * 0.1`. Optionally clip the revealed layer to the bottom 60% with `clipPath: 'inset(40% 0 0 0)'`. The two images must be the **same scene** — day/night, before/after, wireframe/rendered.

**Sourcing.** Unsplash first for editorial stills: `"minimal architecture concrete light"`, `"dark moody workspace desk"`, `"aerial desert dunes sunrise"`. Pexels for people-in-context. Add the orientation filter and download the largest available, then resize down.

**Bad candidate:** a busy centre where the headline sits; a subject whose head lands where the nav is; images with a hard horizon line that `cover` will crop inconsistently across breakpoints; anything under 2000px wide.

**Failure modes → fix:** a `cover` image losing its subject on portrait viewports (per-breakpoint `background-position`/`background-size`, or rotate); `background-attachment: fixed` being ignored or janky on iOS (use a `fixed` positioned layer instead); forgetting a scrim on light photography (§5). Reveal pair: re-generating the data URL too often (once per rAF frame); the mask not covering after resize (re-size the canvas); no smoothing so the spotlight snaps (lerp 0.1); missing `-webkit-mask-image`.

### Slot 4 — Hero-side product visual

**What belongs here:** the thing being sold, in a two-column hero — a device shot, a packaged product, an oversized app window — floating right of the copy, often off the edge.

**Aspect / orientation:** whatever the product is; state it. Transparent PNG if it is a cutout, JPG if it is a framed screenshot. Needs to be large: the desktop recipe scales up to `1412px` wide.

**Oversized floating product PNG — the most complete recipe:**
- Desktop (`lg+` only): `position: absolute; z-0; hidden lg:block; width: clamp(600px, 80vw, 1412px); height: auto; bottom: -10%; right: clamp(-400px, -20vw, -100px);` with `animate-scale-in delay-700`. Negative `right` and `bottom` deliberately push it off two edges.
- Mobile/tablet (`lg:hidden`), a **separate element**: `w-[180%] sm:w-[151%] max-w-[1296px], object-contain, mx-auto, drop-shadow-2xl`, `margin-bottom: -180px sm:-220px` *"(overlaps panels below)"*, `animate-scale-in delay-800`.

**Related placements:** two-panel split `52%/48%`, right panel desktop-only, all content `z-10` over a `z-0` video. Floating side cards: left card `absolutely positioned top-[50px] left-12`, width `clamp(160px,14vw,260px)`, image `aspect-ratio 260/257, rounded-2xl, overflow-hidden`; right card `top-[50px] right-12`, width `clamp(120px,10vw,177px)`, `aspect-ratio 177/287`. Inline-in-headline image (sits *inside* the `<h1>` after a word): `hidden on mobile, sm:inline-block, align-middle, ml-2 lg:ml-4`, `height: clamp(60px, 10vw, 160px); width: auto;`, `animate-scale-in delay-1000`.
**Sourcing.** If it is the user's own product, this is a screenshot or a render they must produce — say so plainly and give the pixel width. For stand-ins: Unsplash `"smartphone mockup transparent background"`, `"laptop on white background isolated"`; or generate a device frame and drop a screenshot in. Free 3D/product renders: Pexels for photographed objects, `svgl.app` only for logos.

**Bad candidate:** a JPG with a white box background used as a cutout (the rectangle will show); a low-resolution screenshot upscaled past 2× (text goes mushy); anything where the product is at an angle that fights the layout's direction of travel.

**Failure modes → fix:** oversized visual creating horizontal scroll → find the source, do not bandage it at the root. It is nearly always a `100vw` / `w-screen` element overflowing by the scrollbar width; fix it structurally (effects-and-type §2.13) and use `overflow-x: clip` on `html`, never `overflow-x: hidden` on `html`/`body`/`#root`, which produces a double scrollbar and breaks every `position: sticky` on the page. Mobile needing a different treatment → ship two elements with `lg:hidden` / `hidden lg:block` rather than one responsive one. `object-cover` on a cutout → product cutouts need `object-contain`.

### Slot 5 — Transparent cutout subject PNG

**What belongs here:** a person, character, or object with the background removed, layered over type or over another background so the two interleave.

**Aspect / orientation:** portrait for people (`aspectRatio: '0.6 / 1'` for full-body figurines); PNG with real alpha, never JPG.

**Portrait cutout over giant type:** `absolute inset-0 h-full w-full object-cover`, `z-20`, `pointer-events-none`, `alt="Portrait"`. Placement rationale: *"Portrait sits **on top of** the giant scrolling name so letters read through / behind the cutout."* Entrance `anim-rise-in`: opacity 0→1 + `translateY(4vh) scale(1.03)` → `0 / scale(1)`, **1.4s `cubic-bezier(0.22, 1, 0.36, 1)`, delay 300ms**.
- **Atmospheric haze overlay:** `<img>` at `z-25`, `absolute inset-0, w-full h-full object-cover, pointer-events-none` — *"a semi-transparent PNG that sits on top of the background to add depth/atmosphere."*
- **Animated overlay, anti-edge trick:** full-viewport transparent PNG at `z-index 1`; *"translateY oscillates between 0 and -6px over 3s ease-in-out infinite, with a constant `scale(1.03)` to prevent edges from showing during the motion."*

**Multi-cutout carousel (all rendered, transformed per role):** each `position:absolute`, `<img>` styled `width:100%; height:100%; objectFit:contain; objectPosition:bottom center; draggable=false`.

| Role | transform | blur | opacity | z | left | height (mob/desk) | bottom |
|---|---|---|---|---|---|---|---|
| center | `translateX(-50%) scale(isMobile?1.25:1.68)` | none | 1 | 20 | 50% | 60% / 92% | 22% / 0 |
| left | `translateX(-50%) scale(1)` | 2px | 0.85 | 10 | 20% / 30% | 16% / 28% | 32% / 12% |
| right | same as left | 2px | 0.85 | 10 | 80% / 70% | 16% / 28% | 32% / 12% |
| back | `translateX(-50%) scale(1)` | 4px | 1 | 5 | 50% | 13% / 22% | 32% / 12% |

Transition per item: `transform 650ms cubic-bezier(0.4,0,0.2,1), filter 650ms …, opacity 650ms …, left 650ms …`, `willChange: transform, filter, opacity`. Preload all via `new Image()`.

**Sourcing.** Unsplash/Pexels then remove the background (remove.bg, Photoshop, or the macOS Preview subject lift). Search for shots already easy to cut: `"portrait plain studio background"`, `"person full body isolated white"`, `"model against seamless backdrop"`. For haze/atmosphere PNGs: `"fog overlay transparent png"`, `"smoke texture black background"` — a black-background smoke JPG works too if you composite with `mix-blend-screen` instead of alpha.

**Bad candidate:** hair against a busy background (the cutout mask will be ragged and it shows badly at hero scale); heavy motion blur on the subject edge; a subject lit from the opposite side to the new background; JPG masquerading as a cutout.

**Failure modes → fix:** cutout edges revealed during motion → constant `scale(1.03)`. `object-cover` on a cutout → must be `object-contain`. Cutout stealing pointer events → `pointer-events-none`. No z-index discipline so the cutout falls behind its own type layer → write the ladder out.

### Slot 6 — Orb / 3D hero object

**What belongs here:** a glowing sphere, glass blob, or abstract 3D form as the hero's focal object.

**Aspect / orientation:** square, centred; WebM with a black background is the cheapest route, a live 3D scene the most expensive.

**Colour-graded orb video — the most art-directed treatment in the set.** Attributes `autoPlay loop muted playsInline`. Treatment verbatim:
- `mix-blend-screen` — *"Must use mix-blend-screen to filter the black background"*
- `scale-125` — *"to make it massive and bleed slightly off-center"*
- `filter: hue-rotate(-55deg) saturate(250%) brightness(1.2) contrast(1.1)` — *"This transforms the purple asset into a vibrant, high-end 'Electric Brand Blue' that matches the primary CTA."*

That filter chain is the point: **you do not need an orb in your brand colour, you need any orb on black plus a hue rotation.** Say the target hue in the prompt and let the filter do the work. **Live 3D scene:** `<div className="absolute inset-0">` inside the hero; `React.lazy(() => import("@splinetool/react-spline"))` in a `<Suspense>` with fallback `<div className="absolute inset-0 bg-hero-bg" />`, the pair wrapped in an error boundary carrying that same fallback — a rejected import or a stale `scene.splinecode` URL throws during render and `<Suspense>` does not catch a throw, so without the boundary a failed scene blanks the page instead of the hero (motion-and-loading §8); component gets `className="w-full h-full"`; overlay `<div className="absolute inset-0 bg-black/30 z-[1] pointer-events-none" />`. Interaction: *"The entire content area has `pointer-events-none` so clicks pass through to the Spline scene, but buttons re-enable with `pointer-events-auto`."*

**Sourcing.** Coverr/Mixkit: `"glass sphere rotating black background"`, `"liquid metal blob loop"`, `"abstract orb glow dark"`. For an interactive one, build it in Spline (free tier) and export a `scene.splinecode` URL. Blender + a HDRI is the DIY route if a still render is acceptable — then it becomes Slot 5.

**Bad candidate:** an orb on a white or grey background (blend modes cannot rescue it — you need pure black for `screen`, pure white for `multiply`); an already-brand-coloured orb (harder to re-grade than a neutral one); a Spline scene heavy enough to block first paint.

**Failure modes → fix:** black-background asset showing its box → `mix-blend-screen`. Light-background asset → `mix-blend-multiply` / `mix-blend-darken`. **Either only works while nothing between the image and the page background creates a stacking context** — a GSAP or Framer reveal on any ancestor sets `opacity` and `will-change: transform`, which isolates the blend group and makes the box reappear. Keep blended images out of animated subtrees, or use a real alpha channel. 3D scene blocking clicks → the `pointer-events-none` / `pointer-events-auto` pair. Orb clipped by its parent → the parent must be `overflow-visible`.

### Slot 7 — Parallax scenery layer set

**What belongs here:** 3–7 transparent PNG planes — sky, distant range, midground, foreground frame — moving at different speeds inside a sticky stage. The most expensive slot in the playbook; only propose it when the design is explicitly cinematic.

**Per-layer specs** (all `position:absolute` inside a `.world` in a sticky stage; every layer shares `display:block; user-select:none; -webkit-user-drag:none; will-change: transform, opacity, filter; pointer-events:none; alt=""`): sky (z 0) `inset:0; width:100%; height:100%; object-fit:cover; filter: blur(var(--blur-px)) brightness(var(--back-brightness))` · distant range (z 1) `object-fit:contain`, `opacity:0.72`, **`mix-blend-mode:screen`**, `transform: translate3d(-50%, calc(var(--four-y) - 110px), 0) scale(var(--four-scale))` · midground (z 3) `filter: blur() brightness() saturate()`, `scale(0.86)` · structure (z 4) `width: min(var(--bridge-width), 2140px)`, `transform-origin: 50% 48%` · foreground frame (z 5) `filter: none !important; backdrop-filter:none`, `width: min(122vw, 2160px)` · split frames (z 6) `width: min(118vw, 2240px)`, `transform-origin: 21% 52%` (left) / `79% 52%` (right). Rig: `.cinema-scroll { height: calc(100vh + 3700px) }` with `.stage { position: sticky; top: 0; height: 100vh; overflow: hidden; isolation: isolate }`.

**Lighter three-layer version:** top band `absolute inset-x-0 top-0 z-30`, full-width, parallax `+120px → -160px`, lerp **0.06**. Left cloud `absolute left-0 bottom-[10%] z-10`, `hidden sm:block`, `w-[500px] md:w-[650px]`, `marginLeft: '-50%'` *"to let it overflow left"*, slides in from `-200px` on X between progress 0.12–0.92, drifts up `cloudY = progress * -50`, lerp **0.04**. Right cloud = the **same image** `scale-x-[-1]`, `absolute right-0 bottom-[15%] z-10`, `marginRight: '-75%'`, slides in from `+200px`. All transforms `translate3d` + `will-change-transform`; initial state `opacity: 0`, translated off-screen.

**Progress formula:** `progress = clamp(0, 1, (windowHeight - rect.top) / (windowHeight + rect.height))`.
**Sourcing.** This usually needs illustration, not stock. Search Unsplash for `"mountain silhouette layers fog"` and cut planes out of one photo. Free vector scenery: `svgrepo.com`, `undraw.co` for flat styles. Otherwise commission or generate. Reuse one cloud PNG mirrored rather than sourcing two.

**Bad candidate:** layers from different sources with mismatched light direction or grain; layers cropped exactly to the viewport (they must oversize past every edge); JPGs — every plane above the sky needs alpha.

**Failure modes → fix:** layer seams visible at the edges → oversize each layer past the viewport. Jank from non-composited properties → `translate3d` + `will-change`. `filter` inherited onto a layer that must stay sharp → `filter: none !important`.

### Slot 8 — Foreground overlap strip

**What belongs here:** one wide asset pinned to the bottom of a section, *above* the content, so it overlaps whatever sits behind and knits two sections together.

**Aspect / orientation:** very wide and short, transparent PNG. Width up to `160vw`.

**Treatments:**
- Foreground band over a dashboard: `pointer-events-none absolute bottom-0 left-0 z-10 w-full select-none`. The mockup behind sits at `z-0` and uses `-mb-10 sm:-mb-20 lg:-mb-32` so the band overlaps its bottom edge.
- Object crossing a section boundary: `absolute left-1/2 -translate-x-1/2`, `pointer-events-none z-0`, `w-[160vw] md:w-[1100px]`, overlapping upward into the previous section's `min-h-[220px] md:min-h-[450px]` spacer; `whileInView` from `y:"-65%", opacity:0` → `y:"-78%", opacity:1`, `duration: 1.4, ease:"easeOut"`, viewport margin `100px`. No `mix-blend` here, deliberately.
- Three-photo bleed strip: `absolutely positioned bottom-0 left-0 right-0`, `z-10`, `flex items-end`, **no gaps** so they butt together as one strip, sitting above the heading layer (`z-5`). Left `flex-1` max-height `min(70vh, 55vw)`; center `flex-[1.265]` max-height `min(85vh, 70vw)`; right `flex-1` `min(70vh, 55vw)`. All images `w-full h-auto block`. Mobile: same 3-panel flex with **no max-height constraint**. Reveal `.animate-photo-reveal` — `translateY(80px) scale(1.02) → normal`, 1.1s `cubic-bezier(0.16, 1, 0.3, 1)`, staggered 600–900ms, **center first**.

**Sourcing.** Search for the literal object plus "png transparent": `"grass silhouette png transparent"`, `"city skyline silhouette png"`, `"bird flying png transparent"`. `svgrepo.com` if a vector silhouette will do — it scales to `160vw` without going soft, which a PNG will not.

**Bad candidate:** a raster asset under ~2000px wide (it will be blown up to `160vw`); an asset with a visible straight bottom edge that won't read as pinned; anything with its own drop shadow baked in on white.

**Failure modes → fix:** the overlap creating scroll → `overflow-hidden` on the section. The strip's z-index fighting the heading → write both. Unequal photo heights breaking the butt-join → fix the flex ratios and max-heights, not the images.

### Slot 9 — Below-fold dashboard / product screenshot

**What belongs here:** proof the product exists. Two schools: a real screenshot image, or a hand-coded DOM mockup. **Default to hand-coded** — it costs zero assets, stays sharp, and never looks foreign.

**Real image with a blend mode:** absolutely positioned and centred inside a full-bleed 16/9 block, `max-w-5xl w-[90%] rounded-2xl`, **`mixBlendMode: "luminosity"`**, with `useScroll` parallax `y: 0 → -250`. A bottom gradient fade (`h-40`, background→transparent, `z-30`, `pointer-events-none`) sits over it. *Make the full-bleed block a full-width `<section>` with the container inside it — the corpus writes `w-screen` with `marginLeft: calc(-50vw + 50%)` here and that overflows by the scrollbar width on every vertically-scrolling page. See effects-and-type §2.13.* **Bleeding off the container:** `-mb-10 sm:-mb-20 lg:-mb-32` with chrome `rounded-t-2xl overflow-hidden bg-[#1a1a1c] shadow-[0_-20px_80px_rgba(0,0,0,0.35)] ring-1 ring-white/10 text-left`.

**Hand-coded, explicitly NOT an image.** Label it in the prompt: `Dashboard Preview (custom coded, NOT an image)`. Frosted wrapper `rounded-2xl overflow-hidden p-3 md:p-4` with inline `background: rgba(255,255,255,0.4)`, `border: 1px solid rgba(255,255,255,0.5)`, `boxShadow: var(--shadow-dashboard)` where `--shadow-dashboard: 0 25px 80px -12px rgba(0,0,0,0.08), 0 0 0 1px rgba(0,0,0,0.06)`. Container `mt-8 w-full max-w-5xl`. Entrance: fade-up from `y:30`, 0.8s, delay 0.5s. Contents `text-[11px] select-none pointer-events-none`, `w-40` sidebar, a real-looking balance, `⌘K` search, avatar initials. Chart: `h-20` SVG, *"smooth cubic Bézier curve, linear gradient fill from accent at 15% opacity to transparent, stroke in accent color strokeWidth="1.5"* — *"a hand-crafted cubic Bézier path, not a charting library"*. *"The dashboard overflows toward the bottom of the viewport and is clipped by overflow-hidden on the parent."*

**Fake browser chrome:** traffic lights `#ff5f57` / `#febc2e` / `#28c840`, a URL bar with the product domain, sidebar, 4-col stats grid (`bg-white/[0.03] ring-1 ring-white/5`) — rendered at a **fixed 896px design width** and CSS-`scale()`d down by a `ResizeObserver` wrapper with `transformOrigin: 'top left'`; the outer div's height set to `inner.offsetHeight * scale` to prevent overflow.
**Sourcing.** If the product exists, the user takes the screenshot: ask for 2× DPR, ≥2400px wide, PNG, with real-looking (not `Lorem ipsum`) data and no personal information. If it does not exist, hand-code it — do not source a stock "dashboard" photo.

**Bad candidate:** a stock photo of a generic dashboard (reads as fake instantly); a screenshot containing real customer names or emails; a screenshot with browser bookmarks or OS chrome visible; a 1× screenshot shown at 100% width.

**Failure modes → fix:** a screenshot PNG reading as a foreign rectangle on a dark page → `mixBlendMode: "luminosity"`. The mockup causing vertical overflow → `overflow-hidden`, or scale with a ResizeObserver. A scaled mockup leaving a height gap → compute `offsetHeight * scale`. Mockup text being selectable/clickable → `select-none pointer-events-none`.

### Slot 10 — Feature-card / bento-cell media

**What belongs here:** one small asset per card. These are the assets users most often over-buy; keep the count honest and let some cards be type-only.

**Aspect / orientation:** fix the ratio per grid, not per image: `aspect-video`, `aspect-square`, `aspect-[4/3]`, `aspect-[3/1]`, `aspect-[329/246]`, or the `pb-[100%]` square trick. Around 800–1200px wide is plenty.

**Video in a card:** `<div className="aspect-video rounded-2xl overflow-hidden bg-black/30">` + `<video className="w-full h-full object-cover" autoPlay muted loop playsInline>`. Container bg (`bg-[#1a1d2e]`, `bg-[#6b6b6b]`) is a load-time fallback colour, not decoration.

**Hover treatment (near-universal):** `transition-transform duration-700 group-hover:scale-105` · `group-hover:scale-[1.03] transition-transform duration-700` · gradient overlay `bg-gradient-to-t from-black/60 via-transparent to-transparent` or `from-black/40 to-transparent`. **Bento image cells:** *"Background image with `object-cover group-hover:scale-105`"* plus a halftone overlay — `radial-gradient(circle, #000 1px, transparent 1px)` at `4×4px`, `opacity-20 mix-blend-multiply`; hover state `bg-bg/70 opacity-0→1 + backdrop-blur-lg`. Grid `grid grid-cols-1 md:grid-cols-12 gap-5 md:gap-6` with spans `7/5/5/7`.

**Illustration in a card:** `.c1-network-img { width: 100%; height: 180px; object-fit: contain; margin-top: 20px; }` inside a visual box at `absolute top:0/left:0/right:0/bottom:70px`, flex centered, `24px` horizontal padding; a secondary icon at `absolute top: 50px`, `left:50%; transform: translateX(-50%)`, `width: 170px`, `drop-shadow(0 15px 25px rgba(0,0,0,0.08))`.

**Variant — shared-background mosaic ("MaskedCards"), one large image across several cards.** *"Sections 1 and 2 use a single large background image shared across multiple cards. Each card shows a different 'window' into the same image, creating a cohesive mosaic effect."* Per-card inline style: `backgroundImage: url(bgImage)`, `backgroundSize: auto [position.sh]px`, `backgroundPosition: -[position.x + focalOffset]px -[position.y]px`, `backgroundRepeat: no-repeat`. Focal math: `overflow = imageWidth > position.sw ? imageWidth - position.sw : 0`; `focalOffset = overflow * focalX`, with `focalX` = **0.7 mobile / 0.8 desktop**. `useImageWidth` hook: `renderWidth = img.naturalWidth * (sectionHeight / img.naturalHeight)`, computed via `new Image()`. Cards `rounded-xl md:rounded-2xl overflow-hidden relative`, revealed by `translateY(24px)→0`, `opacity 0→1`, `0.6s cubic-bezier(0.16,1,0.3,1)`, delay `index*120ms`. This buys a cohesive grid from **one** file instead of six — propose it whenever the cards are thematically one scene.

**Sourcing.** Pexels/Unsplash with the card's noun: `"team collaborating office candid"`, `"macro circuit board blue"`, `"hands typing laptop overhead"`. For UI-ish illustrations, `undraw.co` or `svgrepo.com`. Short card loops: Mixkit (its clips are already short, which suits `aspect-video` cards).

**Bad candidate:** six images in six different visual styles (mixed colour temperature and grain is the single fastest way to make a grid look cheap — state one grade for the whole set); portrait images in a landscape cell; images with baked-in text.

**Failure modes → fix:** no `overflow-hidden` so `scale-105` breaks the radius; no fallback bg colour so cards flash; `aspect-video` fighting a fixed height; forgetting the gradient so overlaid text fails on a bright frame. Mosaic: not knowing natural dimensions (the hook); cards of unequal height desyncing the mosaic; the focal point drifting off-subject on narrow viewports (per-breakpoint `focalX`).

### Slot 11 — Avatar / testimonial photo

**What belongs here:** small square portraits, requested at their exact display size.

**Aspect / orientation:** square, 1:1. Request the exact pixel size from the host — `?w=100`, `?w=80&h=80&fit=crop`, `?w=128`. Never a 3000px photo in a 24px circle.

**Overlapping avatar stack (the default social-proof device):** `flex -space-x-2`, each avatar `h-5 w-5 sm:h-6 sm:w-6`, `rounded-full`, `border-2 border-white/20`, `object-cover`. Variants: `w-8 h-8 rounded-full border-2 border-background` · `36px, 50% radius, 2px white border, -8px margin-left except first` plus a non-image `+5` count badge circle on `#f0f0f0`.
**Single testimonial headshot:** `w-14 h-14 rounded-full border-[3px] border-foreground object-cover` · `w-12 h-12` circular · `w-10 h-10 rounded-full` · `w-8 h-8, lg:w-10 lg:h-10, rounded-full, object-cover` in a navbar · a `40px` circle as the first child of a white bordered pill button. **Portrait in a glass card:** `h-24 w-20` (= 96×80px), `rounded-lg`, `object-cover`, a meaningful alt (`alt="Mitha, co-founder of NovaAI"`), reveal delay 420ms.

**Variant — orbit constellation** (9 avatars on 4 concentric rotating rings). Positioning formula verbatim: `transform: translate(-50%, -50%) rotate(Xdeg) translate(radius) rotate(-Xdeg)`.

| Orbit | Angle | Radius | Size / shape | Glow |
|---|---|---|---|---|
| 1 | 270deg | 177px | square, border-radius 20px | purple |
| 2 | 60deg | 251px | round | yellow |
| 2 | 180deg | 251px | 78px | pink |
| 2 | 300deg | 251px | square, radius 20px | blue |
| 3 | 130deg | 325px | 88px | pink |
| 4 | 30deg | 399px | 58px (default) | purple |
| 4 | 95deg | 399px | 88px, square radius 24px | orange |
| 4 | 220deg | 399px | 88px, square radius 24px | pink |
| 4 | 320deg | 399px | 58px (default) | purple |

Rings: container `720x720px`; diameters `353px, 501px, 649px, 797px`; spin directions alternate (left 30s, right 40s, right 50s, left 60s); each with a 1px gradient border `linear-gradient(180deg, rgba(217,161,255,0) 0%, rgba(217,161,255,1) 43%, rgba(217,161,255,0) 100%)` *"applied via the mask technique"*. Center content **counter-rotates to stay upright**. Entrance: *"staggered fly-in animation (scale 0.3 + rotate -180deg + blur -> normal), delays from 0.6s to 2.3s."*

**Sourcing.** Pexels is the standard for free avatars — search `"portrait headshot smiling neutral background"`, `"professional headshot woman studio"`, `"casual portrait man outdoors"`. Pick a set with consistent lighting. Also viable: `pravatar.cc` / `randomuser.me` for obvious placeholders, `dicebear` for generated non-photo avatars.

**Bad candidate:** faces cropped so the head is off-centre (looks wrong in a circle); wildly different colour temperatures across the row; group photos cropped down to one person; a real named person's photo attached to an invented testimonial quote — flag that as a legal and ethical problem, not a design one.

**Failure modes → fix:** avatars without `object-cover` squashing; missing `border` so overlapping avatars merge visually; `-space-x-2` applied to the wrong axis. Orbit: avatars rotating with their ring (counter-rotate); the ring border needing the mask technique (a plain `border` cannot be a gradient); avatars overlapping at similar angles across adjacent rings.

### Slot 12 — Logo strip / partner marquee

**What belongs here:** third-party brand marks. Three approaches; pick before sourcing anything.

**(a) Real logo SVGs in a marquee.** 8 SVGs, each in an `h-24 w-40 shrink-0` pill card (`group relative flex items-center justify-center rounded-full bg-white border border-slate-200/60 shadow-sm hover:border-slate-300 transition-all overflow-hidden`), the list **rendered twice inline**; on `group-hover` the `<img>` gets `group-hover:brightness-0 group-hover:invert` while a gradient div behind it goes `scale-1.5 / opacity-0` → `scale-1 / opacity-100`. `animation-play-state: paused` on hover. Edges softened with a `maskImage` linear-gradient. *"No title or description text above the scroller."*
Alternative geometry: 5 SVGs repeated 4× for a seamless loop, each `width: 137px; height: 40px; object-fit: contain`, strip `gap: 64px`, 20s, *"Fade masks on left/right edges (linear-gradient mask)"*. To flatten a colour logo: `filter: brightness(0)`, `height: 28px`.
**(b) Logos as type — no image files at all.** The best move when the logos are not licensed. Per-brand font switching does the work:
`Stripe (Georgia serif, 700, ls -0.02em, 15px)` · `Coinbase (Arial sans, 900, ls 0.08em, 13px, uppercase)` · `Uniswap (Trebuchet MS, 600, ls 0.01em, 15px, italic)` · `Aave (Courier New monospace, 700, ls 0.12em, 13px, uppercase)` · `Compound (Palatino, Book Antiqua, 400, ls -0.01em, 16px)` · `MakerDAO (Impact, Arial Narrow, 400, ls 0.04em, 14px)` · `Chainlink (Verdana, 700, ls -0.03em, 13px)`. Each `mx-7 shrink-0 text-black/60 whitespace-nowrap`, container `mt-24 w-full max-w-md overflow-hidden`, 22s.
Second roster: `Fundamental Labs (Times New Roman serif, 400, ls 0.02em, 14px)` · `KUCOIN (Arial Black, 900, ls 0.08em, 16px)` · `NGC (Impact, 700, ls 0.05em, 18px)` · `NxGen (Georgia, 600, ls -0.02em, 17px)` · `Matter Labs (Helvetica, 700, ls -0.01em, 15px)` · `DEXTools (Verdana, 700, ls 0.06em, 14px, uppercase)` · `NGRAVE (Courier New, 700, ls 0.18em, 14px)` · `Polychain (Palatino, 500, ls 0.03em, 15px)`. Each `mx-10 shrink-0 text-black/50`, 30s.
Or invented brands: six names, each *"a liquid-glass 24x24 rounded-lg icon showing the first letter, plus the name in text-base font-semibold text-foreground"*, `gap-16`, 20s. Edge-fade mask: `linear-gradient(90deg, transparent 0%, black 12%, black 88%, transparent 100%)`.
**(c) Animated site previews as a marquee.** GIF tiles at **420px × 270px**, `rounded-2xl`, `object-cover`, **lazy loaded**, `gap-3`, arrays **tripled**, row 1 `translateX(offset - 200)` and row 2 `translateX(-(offset - 200))` where `offset = (scrollY - sectionTop + innerHeight) * 0.3`, `willChange: 'transform'`, passive listener. Or 8 GIFs duplicated to 16, `h-[280px] md:h-[500px]`, `object-cover`, `mx-3`, `rounded-2xl`, `shadow-lg`, `translateX(0) → -50%`, **30s linear infinite desktop / 10s mobile** — *tiles this wide do exceed the container, which is the only reason the `-50%` track form works here; for anything shorter use the group form in effects-and-type §2.9.*

**Sourcing.** `svgl.app` is the answer for brand SVGs — clean, consistent, downloadable, and it has most of the tech logos anyone asks for. `simpleicons.org` for monochrome glyph versions. `logoipsum.com` for fake logos when the design needs a strip but the partners are not real. Never scrape a logo from a company's website header.

**Bad candidate:** raster PNGs with white boxes; logos at wildly different intrinsic widths; a logo the user has no permission to display — if the "partners" are aspirational, use approach (b) or logoipsum and say so.

**Failure modes → fix:** the strip drifting left and snapping back instead of looping → the track is narrower than its container, which is common here because eight pill cards at `w-40` reach only ~1300px on a 1920px viewport. Container `flex overflow-hidden`, wrap the list in a group with `min-w-full shrink-0 justify-around`, render that group twice, animate each group `translateX(0) → -100%`; do not just raise the copy count and hope. effects-and-type §2.9. Logos of differing intrinsic width jumping → fix `width`/`height` + `object-fit: contain`. Coloured logos clashing → blacken with `brightness-0` or `filter: brightness(0)`. No edge mask so items pop in at the boundary → add the gradient mask.

### Slot 13 — Texture / grain / noise

**What belongs here:** the layer that stops a page looking digitally sterile. Almost always **zero files** — generate it inline.

**Inline SVG `feTurbulence` data URI (the default).** Two useful configurations: `baseFrequency: 0.85, numOctaves: 3` at `opacity-[0.7] mix-blend-overlay pointer-events-none` over a hero video, and `0.9 / 4` at `opacity-[0.15]` in a features section. Full-page version: `absolute inset-0 pointer-events-none, zIndex 50`, `fractalNoise`, `baseFrequency=0.9`, `numOctaves=4`, `opacity 0.08` inside the SVG, container `opacity: 0.4`, `backgroundSize: 200px 200px`, repeating.
**Via `filter: url(#id)`:** grain = `feTurbulence fractalNoise baseFrequency="0.9" numOctaves="2" stitchTiles="stitch"` → `feColorMatrix` alpha `0.35` → `feComposite operator="in"` → `feBlend mode="multiply"`; a lighter watermark grain = `baseFrequency="0.5"` → `feComponentTransfer/feFuncA slope="0.075"` → `feBlend mode="overlay"`. **Raster texture over everything (the only file-based route):** *"A full-screen fixed texture overlay sits on top of everything (z-50, pointer-events-none). It uses a `/texture.png` image with `mix-blend-mode: lighten` at `opacity: 0.6`, covering the entire viewport with `background-size: cover`."*

**Grid and dot alternatives (all zero files):** graph-paper mesh — two `linear-gradient(rgba(255,255,255,0.8) 1px, transparent 1px)` layers (0deg + 90deg), `background-size: 16px 16px`, faded with `mask-image: radial-gradient(circle at center top, black 0%, transparent 80%)` (`-webkit-` prefix required). Dot grid — `radial-gradient(#ffffff 1px, transparent 1px)`, `24x24px`, `opacity 0.05`, `pointer-events-none`. Vertical rules — *"three thin vertical grid lines (white/10 opacity) at the 25%, 50%, and 75% marks across the screen (visible on desktop)."* Parallaxed grid SVG — `z-0`, `opacity 0.1`, 48px cells, L-shaped path `M 48 0 L 0 0 0 48`, stroke `#64748b`, `strokeWidth 0.6`, no fill; cursor-parallaxed by `offset = cursor-relative-to-center × 16`, eased `0.06`. Shader film grain — `FilmGrain` with `strength: 0.05`.

**Sourcing.** Prefer inline SVG; it costs 0 KB. If a real texture is wanted: `"paper texture seamless tileable"`, `"film grain overlay black"`, `"concrete wall texture seamless"` on Unsplash, or `transparenttextures.com` for genuinely tileable patterns.

**Bad candidate:** a 4 MB texture JPG doing the job of a 0 KB SVG filter; a non-seamless texture used as a repeating tile; a texture with a visible subject or vignette.

**Failure modes → fix:** grain intercepting clicks → `pointer-events-none`, always. Grain at full opacity killing legibility → stay in the `0.05`–`0.4` range. Non-`stitchTiles` turbulence showing tile seams → `stitchTiles="stitch"`. Forgetting the `-webkit-mask-image` prefix.

### Slot 14 — Zero-file decorative slots

Include this slot explicitly in your output when the design calls for glow, depth, or a big graphic word — so the user does not go hunting for a file that should not exist.

**Blurred div blob:** `w-[984px] h-[527px] opacity-90 bg-gray-950 blur-[82px]`, `absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2`, `pointer-events-none`. *"The hero section has overflow-visible so the blur is not clipped."*
- **Two orbs, screen-blended:** top-left `top-[-20%] left-[20%]`, `600x600px`, `bg-blue-900/20`, `blur-[120px]`, `mix-blend-screen`; bottom-right `bottom-[-10%] right-[20%]`, `500x500px`, `bg-indigo-900/20`, `blur-[120px]`, `mix-blend-screen`.
- **Sub-4% radial washes:** `bg-[radial-gradient(ellipse_at_top,_rgba(255,255,255,0.03)_0%,_transparent_70%)]` and `bg-[radial-gradient(ellipse_at_center,_rgba(255,255,255,0.02)_0%,_transparent_60%)]`.
- **SVG ellipse glow:** *"a large horizontal SVG ellipse glow in the center-top area with a cyan/dark green hue, using a 25px Gaussian blur filter."*
- **Progressive blur strip:** `absolute, full width, height 178px, gradient from transparent to rgba(255,255,255,0.4) at 40% to solid white`, at the bottom of the hero.

**Giant type-as-asset** — type used as the primary graphic, still zero files (a font is not an asset slot):
- Full-width marquee name: `text-[16vh] sm:text-[26vh]`, `whitespace-nowrap`, container `flex overflow-hidden`, two groups each `min-w-full shrink-0` with a fixed `gap-*` (not `pr-[6vw]`), each group animating `translateX(0) → -100%`, duration derived from group width at ~60px/s. Full recipe and why the `w-max` track plus `-50%` fails on short content: effects-and-type §2.9.
- Behind-image word: `z-index: 2` (behind the images), `bottom: -30px` (`-40px` at md), `font-size: clamp(180px, 28vw, 560px)`, `line-height: 80%`, `letter-spacing: -0.04em`, `white-space: nowrap`, `color: #F4F1E8`, `pointer-events: none`; slides up from `translateY(330px)` over 1s `cubic-bezier(0.16,1,0.3,1)` at delay 1.5s.
- Ghost text behind cutouts: `fontSize: clamp(90px, 28vw, 380px)`, `letter-spacing -0.02em`.
- Gradient-clipped watermark: centred vertically with a `+50px` offset, `clamp(120px, 30vw, 521px)`, uppercase, `letter-spacing -4px`, `opacity 0.10`, coloured by `radial-gradient(circle, rgba(142,127,148,0) 0%, #8E7F94 70%)` with `background-clip: text` and transparent fill.
- Runtime-measured scaled numeral: `font-black leading-none tracking-tighter whitespace-nowrap` at `clamp(200px, 48vw, 800px)`, `transform: scale(1.15, ${scaleY * 1.4})` where `scaleY` is measured from `offsetHeight`, wrapper `opacity: 0.8` + `mask-image: linear-gradient(to bottom, black 40%, transparent 95%)` (with `-webkit-`).
- `.text-mega`: `font-size: 21vw; line-height: 0.75; letter-spacing: -0.04em`.

**Failure modes → fix:** blob clipped by an `overflow-hidden` ancestor → make that ancestor `overflow-visible`, or crop deliberately. Blur radius on a large element tanking paint performance → fewer, smaller blobs. A coloured blob shifting brand hue on a light background → screen-blend or drop opacity to 0.02–0.2. Giant text forcing horizontal scroll → `overflow-hidden` on the parent plus `whitespace-nowrap` and vw sizing. Giant text stealing clicks → `pointer-events-none`. The vw size exploding on ultra-wide → check `2xl:`; a non-monotonic ramp (e.g. `text-[19vw]` → `2xl:text-[20vw]`) can be intentional, so say which you mean.

### Slot 15 — Brand mark and icons

**Zero raster files. Both of these are vector-in-code.**

**Brand mark: inline SVG, `viewBox="0 0 256 256"`, full literal path data.** Real path data usable as a shape vocabulary:
- Double chevron: `M 256 256 L 128 256 L 0 128 L 128 128 Z M 256 128 L 128 128 L 0 0 L 128 0 Z` (24–26px, fill `#1B133C` or `#ffffff`)
- Boomerang: `M 144 256 L 27.598 256 L 144 139.598 Z M 256 207.5 L 200 256 L 200 56 L 0 56 L 48 0 L 256 0 Z M 0 204.402 L 0 112 L 92.402 112 Z`, `fill="currentColor"`
- Angular interlock: `M 256 64 L 256 128 L 192.5 128 L 160 95 L 128 64 L 96 95 L 63.5 128 L 64 128 L 128 192 L 128 256 L 64.5 256 L 32 223 L 0 192 L 0 64 L 64 0 L 192 0 Z M 256 192 L 256 256 L 192.5 256 L 160 223 L 128 192 L 128 128 L 192 128 Z`, 28×28 white
- Halo interlocking rounded squares: `M 128.005 191.173 C 128.448 156.208 156.93 128 192 128 L 192 64 L 128 64 C 128 99.346 99.346 128 64 128 L 64 192 L 128 192 Z M 192 256 L 64 256 C 28.654 256 0 227.346 0 192 L 0 64 L 64 64 L 64 0 L 192 0 C 227.346 0 256 28.654 256 64 L 256 192 L 192 192 Z`, `w-7 h-7`, `currentColor`
- Pinwheel: `M 228 0 C 172.772 0 128 44.772 128 100 L 128 0 L 0 0 L 0 28 C 0 83.228 44.772 128 100 128 L 0 128 L 0 256 L 28 256 C 83.228 256 128 211.228 128 156 L 128 256 L 256 256 L 256 228 C 256 172.772 211.228 128 156 128 L 256 128 L 256 0 Z`, `w-5 h-5 sm:w-7 sm:h-7`

**Constructed rather than pathed (equally valid):** *"orange `#ef4d23` 8-petal flower SVG — 8 circles at radius 10 around center (16,16) plus center circle, all `r=3.5`, viewBox 32×32, rendered `w-7 h-7 sm:w-8 sm:h-8`"* · *"9×9 circle with accent gradient border (reverses direction on hover). Inner bg-bg circle with 'JA' in font-display italic text-[13px]"* · *"2x2 grid of white circles (grid-cols-2 gap-0.5), each w-2.5 h-2.5 sm:w-3 sm:h-3 bg-white rounded-full"* · *"two rotated rounded rectangles at -35deg, black fill"*. `fill="currentColor"` is preferred so the mark works light-on-dark and dark-on-light.

**Icons: `lucide-react`, always named with size and stroke.** Common roster: `ArrowRight, ArrowUpRight, ChevronRight, ChevronDown, Menu, X, Plus, Play, Star, Search, ShoppingCart, Check, Globe, Mail, Instagram, Twitter, Linkedin, Github, Youtube, Sparkles, Quote, Clock, Calendar, User, Award, Zap, Lock, Fingerprint, Heart, Leaf, BookOpen, Layers, Compass, Monitor, BarChart3, TrendingUp, Rocket, Users, Download, Sun, Upload, Archive, Trash2, MoreHorizontal, Bell`. Sizes always given: `size 16` / `18` / `20` / `24` / `w-4 h-4` / `w-5 h-5` / `w-3.5 h-3.5`, with `strokeWidth 1.5` / `2` / `2.25` / `2.5` / `3`.

**Icons inline inside a headline (a distinctive move):** 24px icons placed *inside* the `<h1>` text with `display:inline; verticalAlign:middle; position:relative; top:-2px; margin:0 4px`. **Icon in a circle is the house button:** `w-9 h-9 rounded-full bg-white/80 backdrop-blur flex items-center justify-center group-hover:bg-white transition-colors` · `w-8 h-8 rounded-full bg-white/10 flex items-center justify-center` · `48px` `#eaecf0` circle scaling `1.05` on card hover.

**Sourcing.** `lucide.dev` to browse and confirm a name exists before you write it. `svgl.app` for brand marks you do not own. `simpleicons.org` for social glyphs. For the user's own logo: if they have one, ask for the SVG; if not, one of the constructed marks above is a real answer, not a stopgap.

**Bad candidate:** icons from three different sets on one page (stroke weights will not match); a PNG icon; a logo exported as JPG.

**Failure modes → fix:** an SVG mark that does not inherit colour → `fill="currentColor"`. A path clipped by a too-tight viewBox → `overflow="visible"`. Importing an icon library "just in case" → state it explicitly: `Lucide-react is available but not used in this component.` Animating a logo when it should be still → say `Do not animate the logo.`

### Slot 16 — Footer visual

**What belongs here:** ideally nothing new. The strongest move is reusing an asset already loaded.

- **Reused hero video, flipped:** *"Same source as hero, but flipped vertically (`scale-y-[-1]`). Heavier overlay: `bg-black/60`."* Costs zero additional bytes.
- **Half-width footer video:** occupies the **left half** of a two-column footer, `object-cover`, `h-[300px]` on mobile, auto height at `md`.
- **Bottom 3-panel strip:** `grid grid-cols-1 md:grid-cols-[2fr_1fr_2fr]` — Panel 1 `bg-[#ECEDEC]` with a decorative image `absolute right-0 bottom-0, h-full, mix-blend-multiply` (the blend is what lets it sit on the light panel); Panel 2 `bg-[#FEFDF9]` auto-rotating card carousel (3500ms); Panel 3 `bg-black` with a product image at `w-[120px] h-[82px] sm:w-[160px] h-[110px] lg:w-[208px] h-[142px]`.
- **Text marquee instead of a visual:** a short phrase repeated 10×, GSAP `xPercent: -50, duration: 40, ease: "none", repeat: -1`.
- **Gradient fade instead of a visual:** footer at `z-index 30` over `linear-gradient(to top, #ffffff 0%, rgba(255,255,255,0.8) 50%, transparent 100%)`.

**Sourcing.** First choice: reuse. Second: a wide low-contrast still — `"abstract dark texture wide"`, `"night sky long exposure panorama"`. **Bad candidate:** a second hero-quality video (doubles page weight for the least-viewed section); a busy image behind footer link columns.
**Failure modes → fix:** a flipped video's lighting reading wrong → compensate with a heavier scrim. Footer media competing with the hero → reuse the same asset rather than introducing a new one.

---

## 4. Sourcing quick reference

If the user generates their own visuals rather than downloading them, read
[ai-asset-generation.md](ai-asset-generation.md) instead of this table — it covers which
slots should never be generated (interface, text, logos, tiling textures), how to write a
generation prompt that leaves room for the overlaid text, and the export ratio per slot.

| Media type | Where to look | Free / paid | Licence caveat in one line |
|---|---|---|---|
| Stock video (ambient loops) | Coverr, Mixkit, Pexels Video | Free | Free for commercial use, no attribution required; do not resell the clip itself or imply the people in it endorse you. |
| Stock video (premium / specific) | Artgrid, Envato Elements, Adobe Stock | Paid | Licence is per-seat or per-project — check whether it covers a client's site, not just yours. |
| Stock photo | Unsplash, Pexels | Free | Unsplash/Pexels licences permit commercial use but forbid using the photo as the core of a competing stock service; recognisable people need model release for ads. |
| Brand logo SVGs | svgl.app, simpleicons.org | Free | The file is free, the trademark is not — only show a company's logo if you actually have a relationship, and never restyle a mark you do not own. |
| Fake / placeholder logos | logoipsum.com | Free | Explicitly licensed as placeholder art; safe for mockups and for "partners" you cannot name. |
| Icon sets | lucide-react (`lucide.dev`), Bootstrap Icons, Material Symbols | Free | Lucide is ISC, Bootstrap Icons MIT, Material Symbols Apache 2.0 — all fine commercially; keep the licence file if you vendor them. |
| 3D / orb assets | Spline (scene export), Blender + free HDRIs (polyhaven.com), Coverr for orb-on-black loops | Free tier / paid | Spline's free plan limits scenes and may show branding; Poly Haven is CC0. |
| Textures and grain | Inline SVG `feTurbulence` (0 KB), transparenttextures.com, Unsplash | Free | Prefer generating it — no licence, no bytes; check per-pattern terms if you download. |
| Avatars | Pexels portraits, pravatar.cc, randomuser.me, dicebear | Free | Real faces on invented testimonials is a defamation and advertising-law risk, not just a taste issue — use generated avatars for fake quotes. |
| Fonts | Google Fonts, Fontshare, fonts.bunny.net | Free | Google Fonts and Fontshare are free for commercial web use; self-host to avoid third-party requests, and never lift a paid foundry font from another site's CSS. |

---

## 5. The scrim decision

**This is a decision, not a default.** Roughly 60% of the reference corpus adds some treatment; ~15% explicitly bans it. Pick a treatment based on **where the text sits** and **how busy the footage is** — then say so in the prompt. And when you want no overlay, **write that sentence explicitly**, because an implementer will otherwise add one by reflex and quietly flatten the design.

| Situation | Treatment | Real values |
|---|---|---|
| Dark text on light video, or the design wants punch | **No overlay at all — and say so** | *"NO dark overlay, NO gradient overlay, NO semi-transparent layer on top of the video. The video plays raw with no dimming whatsoever."* · *"No dark overlay — white text over the video."* · *"Videos are full-bleed with no dark overlay; contrast comes from the liquid-glass chrome."* · *"No decorative blobs, radial gradients, or overlays… The video provides all visual depth."* · `No gradient overlays on the video` · *"without an overlay (keep it opaque)"* · *"No dark overlay on the video - content relies on glassmorphism pills and text contrast"* · `No overlays.` · `Video opacity must be exactly 1 / 100%. Do not apply any dark, black, colored, translucent, gradient, blur, blend-mode, or tint overlay over the video.` |
| Light barely-there tint | flat white/black at 5–25% | `bg-white/5` · `bg-white/10` · `bg-black/10` · `bg-black/20` · `bg-black/30 z-[1] pointer-events-none` |
| Needs real legibility, whole frame | flat tint 45–60% + backdrop blur | `bg-background/45` · `bg-black/60 backdrop-blur-[2px]` · video at `opacity: 60%` |
| Text at the bottom only | one-way edge gradient | `h-64 bg-gradient-to-t from-background to-transparent` · `h-48 bg-gradient-to-b from-transparent to-black` · `h-48 bg-gradient-to-t from-bg to-transparent` · `h-40` bottom fade `z-30 pointer-events-none` · `from-black/60 via-transparent to-transparent` |
| Text at the top only | inverse gradient | `linear-gradient(180deg, rgba(255,255,255,1) 0%, rgba(255,255,255,0) 100%)` over the top `687px` at `z-[1]` · `180px`-tall `linear-gradient(#010103 → transparent)` at `z-10` · `bg-gradient-to-b from-[#f1f1f1]/80 to-transparent backdrop-blur-[2px]` on the nav |
| Both edges | symmetric double gradient | `bg-gradient-to-b from-background via-transparent to-background` · `bg-gradient-to-b from-black/30 via-transparent to-black/60` |
| Dissolve media into the page colour | multi-stop gradient to the page bg | `linear-gradient(to bottom, rgba(17,17,17,0) 45%, rgba(17,17,17,0.45) 68%, rgba(17,17,17,0.9) 88%, rgba(17,17,17,1) 100%)` · `absolute top-0 left-0 w-full h-24 sm:h-32 bg-gradient-to-b from-bg-base to-transparent` *"to smoothly blend the video into the #EDEEF5 background"* |
| Want blur, not darkness | masked backdrop-blur | fixed full-screen `backdrop-blur-xl` masked with `mask-image: linear-gradient(to top, black 0%, transparent 45%)` (+ `-webkit-`), `pointer-events-none`, `z-index 1` — *"blur only at bottom, no dark gradient"* |
| Only the text needs help | drop-shadows on the text | `drop-shadow-md` / `drop-shadow-lg` · `textShadow: '0 2px 12px rgba(0,0,0,0.25)'` |
| Subject must knock out of its own box | blend mode | `object-contain` + `mix-blend-darken` · `mix-blend-screen` · `mix-blend-lighten` at 0.6 · `mixBlendMode: "luminosity"` · `mix-blend-multiply` · `mix-blend-exclusion` for text over unpredictable media (*"All text overlays use mix-blend-mode: exclusion to remain visible against both light and dark backgrounds"*) · `mix-blend-difference` on a fixed logo |

---

## 6. Video attribute cheat sheet

| Behaviour wanted | Attributes | Notes |
|---|---|---|
| Standard ambient loop | `autoPlay muted loop playsInline` | The default. Add `aria-hidden="true"`. |
| Maximal mobile-safe loop | `autoPlay loop muted playsInline preload="auto" disableRemotePlayback webkit-playsinline="true" x5-playsinline="true"` | Use when iOS/WeChat autoplay must not fail. |
| JS crossfade loop | `autoPlay muted playsInline preload="auto"` — **drop `loop`** | Loop is done in an `ended` handler. |
| Scroll/mouse scrub | `muted playsInline preload="auto"` — **drop `autoPlay` and `loop`** | |
| Canvas boomerang | `muted playsInline preload="auto" crossOrigin="anonymous"` — **drop `autoPlay` and `loop`** | `crossOrigin` is mandatory or the canvas taints. |
| HLS stream | `muted loop playsInline` + programmatic `video.play()` after `MANIFEST_PARSED` | Some setups keep `autoPlay` as well. |
| Playback speed tweak | `onLoadedMetadata` → `video.playbackRate = 1.25` | |
| Delayed mount | `setTimeout(2800)` sets `showVideo` before rendering | |

---

## 7. Weight and fallbacks

State all four of these for every video slot. They are the difference between a hero that feels instant and one that hangs.

1. **Target file size, in the prompt.** A 6–10s hero loop should land **under 3–4 MB**, H.264 MP4, 1920×1080, ~2–3 Mbps, no audio track (strip it — it saves weight and removes any autoplay ambiguity). Write the number: `HERO_VIDEO — 16:9 landscape, 8s loop, H.264 MP4, target < 3.5 MB, no audio`. Without a number, users download 4K clips at 40 MB.
2. **Mention WebM as the smaller alternative.** VP9/WebM typically comes in 30–50% smaller at the same perceived quality. Ship both if you can, MP4 last so Safari picks it up:
   ```jsx
   <video autoPlay muted loop playsInline poster={HERO_POSTER} aria-hidden="true">
     <source src={HERO_VIDEO_WEBM} type="video/webm" />
     <source src={HERO_VIDEO_MP4} type="video/mp4" />
   </video>
   ```
3. **Always specify a poster frame.** `poster={HERO_POSTER}` — a JPG of the video's first frame, same dimensions, ~150–250 KB. This is what removes the black flash. Belt and braces: keep `bg-black` (or the brand tone) on the container as well, and if you fade the poster out, do it over 500ms once the video has a decoded frame (`opacity-0` on the still).
4. **Say what mobile does instead.** Do not autoplay a 3 MB video on a phone. Below a stated breakpoint — `768px` is the sensible default — render the poster image as a static background and skip the `<video>` element entirely:
   ```jsx
   {isDesktop
     ? <video src={HERO_VIDEO} autoPlay muted loop playsInline poster={HERO_POSTER} aria-hidden="true" className="absolute inset-0 w-full h-full object-cover" />
     : <img src={HERO_POSTER} alt="" className="absolute inset-0 w-full h-full object-cover" />}
   ```
   Write the breakpoint into the prompt (`below 768px, no video — the poster image only`). Also honour `prefers-reduced-motion: reduce` by falling back to the poster.

A hero asset list that satisfies this section reads: `HERO_VIDEO_MP4 (16:9, 8s, < 3.5 MB, no audio)`, `HERO_VIDEO_WEBM (same source, VP9, ~2 MB)`, `HERO_POSTER (1920×1080 JPG, ~200 KB, first frame)` — three files, one slot, no ambiguity.

---

## 8. Failure modes index

Each entry carries its own fix.

1. **Black flash before video load** → `bg-black` (or a brand colour) on the container. *"Black background prevents flash before videos load."*; `bg-[#1a1d2e]` / `bg-[#6b6b6b]` / `bg-[#d9d9d9]` as card fallbacks.
2. **Visible edges when scaling or parallaxing** → pre-scale `scale-[1.08]` / `scale-[1.15]` / `scale-125` / `120%×120%`; `scale(1.03)` on a bobbing overlay.
3. **Mobile browser chrome clipping** → `100dvh` / `100svh`.
4. **Autoplay blocked** → `muted` + `playsInline` always; add the extra webkit/x5 attributes when it still fails.
5. **Tainted canvas** → `crossOrigin="anonymous"`; add `referrerPolicy="no-referrer"` if the host is fussy.
6. **Seek jitter / flooding** → the `!video.seeking` guard and chaining on `seeked`.
7. **Competing rAF fades** → cancel the previous frame id, resume from current opacity, guard with `fadingOutRef`.
8. **`backdrop-filter` silently breaking** → *"Use `animation-fill-mode: backwards` (not `both` or `forwards`). Using `both` or `forwards` leaves a `transform` on the element after the animation ends, which breaks `backdrop-filter` on any child using `.liquid-glass`."*
9. **`.liquid-glass` forcing `position: relative` onto children** → *"Dropdown elements need `!absolute` (Tailwind important modifier) to override the `position: relative` from `.liquid-glass`."*
10. **Blur blob clipped** → make the section `overflow-visible`.
11. **Overlay stealing clicks** → `pointer-events-none` on every decorative layer, re-enabled with `pointer-events-auto` on buttons.
12. **Cutout squashed** → `object-contain` (+ `objectPosition: bottom center` for full-body figures), never `object-cover`; spelled out: *"NOT object-cover, instead `w-full h-auto block` so it displays at native aspect ratio."*
13. **Marquee that drifts and snaps instead of looping** → the track is narrower than its container, so it has nowhere to scroll from. Two copies of a short sequence is not enough, and `min-w-full` on copies inside a `w-max` track does not fix it (the percentage resolves against an indefinite width). Container `flex overflow-hidden`, each group `min-w-full shrink-0 justify-around`, each group animating `translateX(0) → -100%`, edge mask, separator trailing each item so the wrap keeps it, duration derived from group width rather than shared between marquees. Full recipe: effects-and-type §2.9.
14. **Text unreadable over unpredictable footage** → `mix-blend-mode: exclusion`, or the drop-shadow route, or a masked blur.
15. **Foreign-looking screenshot on a dark page** → `mixBlendMode: "luminosity"`.
16. **Scaled mockup leaving a height gap** → set the wrapper height to `inner.offsetHeight * scale`.
17. **Two near-identical hexes normalised by the implementer** → call it out: `CTA pill (note: uses #D8F90A not the card lime)`.
18. **Missing WebKit prefixes** → write out `-webkit-mask`, `-webkit-mask-composite`, `-webkit-mask-image`, `-webkit-backdrop-filter`, `-webkit-background-clip` every time.
19. **An asset slot with no source** *(added here — the corpus never had this problem)* → every slot in your output needs 2–3 search phrases and a named site, or the user will substitute something arbitrary and the treatment values will not fit it.
20. **Over-sourcing** *(added here)* → before adding an asset to the list, check Slot 14: gradients, glows, grain, giant type, brand marks and icons are all zero-file. Fewer, better assets beat a long shopping list.
21. **`mix-blend-multiply` silently stops working** *(added here)* → the blend composites against the backdrop of its nearest isolated group, and GSAP sets `opacity` and `will-change: transform` on whatever it reveals, which creates a stacking context and cuts the element off from the page behind it. A white-background still then renders as a hard white box. Never put a blend-mode image inside the subtree of a GSAP or Framer reveal target. Either move the animation to a sibling wrapper that is not an ancestor of the blended node, or drop the blend and spec a real alpha channel. Applies to `screen`, `multiply`, `darken`, `luminosity` and `exclusion` equally.
22. **A percentage-positioned label lands somewhere different on every image** *(added here)* → `object-contain` letterboxes each source differently, so `absolute bottom-[22%]` sits across the middle of one photo and off the subject on the next. Anchor overlays to an edge of the image well (`bottom-0`, `top-0`, `inset-x-0`) where the well's own box is the reference, or move the label out of the image entirely. If the label repeats information already in the caption below, delete it rather than positioning it.
23. **A caption asserting something the photo contradicts** *(added here)* → a step headed `Green` illustrated with dark roasted beans, a light-roast Kenya illustrated with a whipped-cream frappé. Every sourced row needs a one-line subject test in the spec: *the image must show X; reject anything showing Y.* Cheap to write, and it is the single most common way a sourced build looks wrong while every value in the spec is honoured.
24. **A competitor's logo in your product shot** *(added here)* → stock product photography is full of real branding. Every sourcing row for a product, bag, box, device or garment carries `no visible text, labels, logos or packaging branding` as a hard filter, and the acceptance checklist should ask for it by name.
