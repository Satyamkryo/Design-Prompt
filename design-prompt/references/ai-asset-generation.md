# Generating assets with AI instead of sourcing them

Read this when the user generates their own visuals rather than downloading stock, or
when they ask what kind of image or video to make. The asset playbook decides *which
slot* an asset fills and *how it is treated in CSS*; this file decides *how to get the
file made* when the answer is a generation model rather than a stock library.

Output requirement: when the user generates their assets, every row of the Assets table
carries a **ready-to-paste generation prompt**. "A cinematic abstract background" is not
one. The prompt has to be specific enough to run unedited.

## Contents

1. [First decide: generate, source, or CSS](#1-first-decide)
2. [Anatomy of a generation prompt for a UI slot](#2-anatomy)
3. [What current models cannot do](#3-hard-limits)
4. [Per-slot recipes](#4-per-slot-recipes)
5. [Generating video loops](#5-video)
6. [Fixing a near-miss without regenerating](#6-post-processing)
7. [Aspect ratio and export cheat sheet](#7-export)

---

## 1. First decide

Generation is not always the right answer, and reaching for it by default wastes the
user's credits on things CSS does better.

| Asset | Verdict | Why |
|---|---|---|
| Gradient glow, blurred ellipse, mesh background | **CSS** | Sharper, weightless, recolours with a token change. Never generate. |
| Grain / noise overlay | **CSS or SVG** | An `feTurbulence` filter or a 200-byte tiling PNG beats a generated texture, which will not tile seamlessly. |
| Giant type as decoration, watermark | **CSS** | It is text. Generated text is unreliable (§3). |
| Brand mark, logo | **SVG by hand or type** | Generated logos come back as raster with artefacts and unusable edges. |
| Icons | **`lucide-react`** | Consistent stroke weight across the set, which a model cannot hold. |
| Third-party company logos for a trust strip | **svgl.app** | Real marks. Do not generate — a wrong-looking logo reads as fake. |
| Abstract / atmospheric hero background | **Generate** | Ideal case: no text, no faces, no brand accuracy needed. |
| Product-shaped hero visual, 3D object, orb, abstract device | **Generate** | Strong case, especially on flat background for cutting out. |
| Photographic scene with people | **Generate or stock** | Generate for mood shots where faces are small, incidental, or turned away. Stock when a real face carries the frame. |
| Testimonial avatar of a named person | **Neither** | See §4.5. Do not attach a generated or stock face to an invented quote. |
| Dashboard / app screenshot | **Build it in HTML/CSS** | A generated UI comes back with garbled labels. Specify the real component instead — it also stays crisp and matches the palette exactly. |
| Seamless tiling pattern | **CSS or a pattern tool** | Models do not close seams reliably. |

The short rule: generate atmosphere and objects, build interface and text, hand-make
brand marks.

## 2. Anatomy

A generation prompt for a UI slot is not the same as one for a poster, because the image
has a job to do underneath other elements. Seven parts, in this order:

1. **Subject** — one concrete noun phrase. `volumetric glass shards suspended in dark
   fog`, not `something modern and abstract`.
2. **Composition, stated as where the emptiness goes.** This is the part people skip and
   the reason generated backgrounds fight the text. Say it plainly: `dead centre kept
   dark and almost empty, detail pushed to the outer thirds` for a centred hero, or
   `subject occupying the right 40%, left side falling to near-black negative space` for
   a left-aligned hero.
3. **Lighting** — `single soft rim light from upper left, deep falloff`. Lighting decides
   whether text sits on it comfortably.
4. **Palette, locked to the design tokens.** Name the actual hexes from the spec:
   `restricted palette of #0C0C0C, #1B133C and a single electric blue #0084FF accent`.
   Then verify rather than trust — see §3.
5. **Camera or medium** — `85mm, shallow depth of field, f/1.8` for photographic;
   `octane render, subsurface scattering, studio softbox` for 3D; `risograph print, two
   inks` for illustrated.
6. **Aspect ratio**, matching the slot from §7.
7. **Exclusions** — `no text, no lettering, no watermark, no faces, no logos, no busy
   detail in the centre`. Prohibitions work on image models for the same reason they
   work on coding models: they displace the defaults.

Worked example for a full-bleed hero behind centred white type:

> Volumetric dark glass shards suspended in black fog, slow drifting composition. Centre
> of frame kept near-black and empty for text; all detail pushed to the outer edges and
> corners. Single cold rim light from upper left with deep falloff. Restricted palette:
> near-black #0C0C0C, deep indigo #1B133C, one electric blue #0084FF specular accent.
> Cinematic, octane render, 35mm, shallow depth of field. 16:9. No text, no lettering, no
> watermark, no faces, no logos, no clutter in the central third.

## 3. Hard limits

Design around these rather than fighting them. Each has a workaround.

**Text comes back wrong.** Any lettering in a generated image is unreliable, and in a UI
context it is also unnecessary — real text is selectable, translatable, and crisp.
Exclude text from every prompt and put it in the DOM.

**Exact hex is approximate.** Naming a hex nudges the palette; it does not pin it. Pull
the real colours out of the delivered file with an eyedropper and write *those* into the
spec, or push the image the rest of the way with a CSS filter (§6). Never assume the
generated colour equals the requested colour.

**Alpha is usually unavailable.** Most image models output opaque rasters. For a cutout,
generate on a flat contrasting background — `isolated on pure black, seamless background`
— then either remove the background in a tool, or skip removal entirely and drop the
black with `mix-blend-screen` (works on dark page backgrounds; §6).

**Consistency across images is hard.** The same product shown in four cells of a bento
grid will drift. Either generate one image and crop four regions from it, or accept the
drift and choose a composition where it does not read as an error.

**Seams do not close.** Tiling textures need a pattern tool or CSS.

**Faces carry legal and ethical weight.** A generated face on an invented testimonial is
deceptive; a real stock face on an invented testimonial is worse and exposes the user.
See §4.5.

## 4. Per-slot recipes

### 4.1 Full-bleed hero background

The most common slot and the most forgiving, because `object-cover` crops it and a scrim
can sit on top. The only thing that really matters is negative space where the text goes.

Prompt shape: subject + `composition leaves the [centre / left third / lower half] dark
and empty for overlaid text` + lighting + token palette + `16:9` + `no text, no faces, no
busy central detail`.

Ask for one clear focal idea rather than three. Generated backgrounds fail by being too
busy far more often than by being too plain, and a busy frame cannot be rescued by a
scrim without killing the whole image.

### 4.2 Hero-side product or object visual

Generate on a flat background so it can be cut out and floated.

Prompt shape: object described concretely + `centred, isolated on pure black seamless
background, no shadow on the floor` + studio lighting + `1:1` or `4:5` + `no text, no
reflections of other objects`.

Then in the spec use `object-contain` and never `object-cover` — a cutout in a cover box
gets cropped through the subject.

### 4.3 Floating orb, blob, or abstract 3D form

The corpus's own trick is worth reusing: generate one good orb and recolour it in CSS
rather than regenerating per brand. Ask for a strongly saturated single-hue form on
black, then rotate the hue to the brand accent with a filter (§6).

Prompt shape: `translucent liquid glass sphere, internal caustics and refraction,
saturated single-hue [colour], isolated on pure black, studio softbox from behind, octane
render, 1:1, no text, no background elements`.

### 4.4 Photographic scene, lifestyle, interior, food

The slot where generation is most likely to look generated. Two defences: specify a real
camera and lens so the depth of field behaves, and ask for imperfection — `natural
window light, slight motion blur, unstyled, visible wear`. Over-clean is the tell.

For a business the user actually owns — a bakery, a clinic, a studio — say plainly that
photographs of the real place beat anything generated. A generated bakery is a bakery
nobody can visit.

### 4.5 Avatars and testimonials

Do not pair any face, generated or stock, with a quote from a person who did not say it.
It misleads the visitor, and with a real stock face it borrows someone's likeness for an
endorsement they never gave.

Workable alternatives, in order: real photos and real quotes with permission; initials in
a coloured circle, which the corpus uses and which looks deliberate; abstract or
illustrated avatars that clearly are not photographs; or drop the testimonial section
until there is something true to put in it. If the user wants placeholders purely to
judge layout, say so in the spec — `placeholder avatars, replace before launch` — so the
distinction survives into the build.

### 4.6 Feature and bento cell media

Small, cropped hard, seen at a glance. Generate one larger image and crop cells from it
for a coherent set, or specify a single conceptual motif so drift between cells reads as
variation. Ask for `centred subject, generous margin` since these crop aggressively.

### 4.7 Texture, grain, atmosphere

CSS first. Generate only for a *non-tiling* full-section wash — a single large gradient
haze or light leak used once. Ask for `extremely low contrast, no discernible subject,
edge-to-edge even coverage`.

## 5. Video

Video models are further behind image models, and a hero loop has one requirement they
handle badly: it has to loop without a visible jump.

**Pick motion that has no start or end.** Drifting particles, flowing liquid, slow
clouds, shifting caustics, a very slow orbit. Anything with a clear beginning — a door
opening, a person walking into frame, a title revealing — cannot loop.

**Solve the seam in code rather than in the model.** Two reliable routes, both in the
corpus: ping-pong the clip so it plays forward then reverses, which is seamless by
construction; or crossfade the end into the beginning over roughly a second. Specify
whichever one in the prompt, because a raw `loop` on a non-looping clip visibly snaps.

**Keep it short and quiet.** Six to ten seconds. Audio is stripped anyway — a muted
autoplay video is the only kind that plays without a user gesture.

**Exclusions matter more than in stills.** No text, no logos, no recognizable faces, no
hard cuts, no camera shake.

Prompt shape: `slow continuous [motion] of [subject], seamless drifting movement with no
beginning or end, [lighting], [token palette], locked-off camera, 6 seconds, 16:9, no
text, no people, no cuts`.

Then in the spec state the file target from the asset playbook — under about 3.5 MB for a
6–10 second H.264 loop, a poster frame, and the mobile branch that shows the poster
instead.

## 6. Post-processing

Cheaper than regenerating, and the corpus leans on all three.

**Recolour with a filter.** One asset serves many palettes:
`filter: hue-rotate(-55deg) saturate(250%) brightness(1.2) contrast(1.1)` is the corpus's
own recipe for turning a purple orb into electric blue. Write the filter into the spec
and note which source asset it assumes.

**Drop a black background without cutting out.** `mix-blend-screen` makes black
transparent against a dark page; `mix-blend-multiply` does the same for white on light.
This removes the background-removal step entirely when the page background cooperates.
It also fails silently the moment anything between the image and that background creates a
stacking context — most often a GSAP or Framer entrance on an ancestor, which sets
`opacity` and `will-change: transform` and isolates the blend group, so the background box
reappears at full strength. Before choosing this over an alpha channel, confirm nothing in
the image's ancestor chain animates. If the slot sits inside a reveal, spec a real cutout.

**Knock the subject out of an unpredictable frame.** `mix-blend-mode: exclusion` on
overlaid text keeps it legible over footage that shifts between light and dark.

If the generated colours drifted from the tokens, decide which wins — either filter the
asset toward the palette, or change the token to the colour that actually arrived. Do not
leave the spec claiming a hex the asset does not contain.

## 7. Export

| Slot | Ratio | Long edge | Format |
|---|---|---|---|
| Full-bleed hero background (image) | 16:9 | 2560 px | WebP, quality ~85 |
| Full-bleed hero background (video) | 16:9 | 1920 px | MP4 H.264, under ~3.5 MB, plus a poster still |
| Hero-side visual, cutout, orb | 1:1 or 4:5 | 1600 px | PNG if alpha, else WebP |
| Feature / bento cell | 4:3 or 1:1 | 1200 px | WebP |
| Full-width section band | 21:9 | 2560 px | WebP |
| Avatar | 1:1 | 256 px | WebP |
| Mobile-specific crop of a hero | 4:5 or 9:16 | 1440 px | WebP |

Two habits: generate one size up from what the layout needs, because upscaling later
costs quality that cropping does not; and when a hero is dramatically recomposed on
mobile, generate a portrait crop rather than trusting `object-position` to save a
landscape frame.
