# Site Blueprints — deciding sections and pages before specifying them

Read this when the request is bigger than one section: a full landing page, a multi-page site, a redesign, or product UI. Decide the **section list** and **page list** first; only then specify each one at the corpus's precision bar.

Sections 1–2 are derived from the corpus (88 files). Sections 0 and 3–5 are **authored beyond the corpus** and are labelled as such — the corpus contains zero routed multi-page sites, zero redesigns, zero empty/loading/error states, and no file that argues for its own section order. Do not present authored guidance as observed house style.

---

## TABLE OF CONTENTS

**§0 first, for any scope above a single section:** [Narrative order (authored — not in corpus)](#0-narrative-order-authored--not-in-corpus) — 0.1 [the two sequences](#01-the-two-sequences) · 0.2 [beats → blocks](#02-beats--blocks-per-archetype) · 0.3 [where the beat goes](#03-where-the-beat-goes-in-the-spec) · 0.4 [conflicts with §1.12](#04-when-0-and-112-disagree)
1. [Section menus by archetype](#1-section-menus-by-archetype) — 1.1 [scope rule](#11-scope-rule--pick-the-shape-first) · 1.2 [SaaS](#12-saas--ai-product) · 1.3 [agency](#13-creative-agency--studio) · 1.4 [portfolio](#14-portfolio-personal) · 1.5 [e-commerce](#15-e-commerce--consumer-product) · 1.6 [fintech](#16-fintech--crypto) · 1.7 [education](#17-education--course-platform) · 1.8 [local service](#18-local-service-business) · 1.9 [cultural](#19-museum--cultural--editorial) · 1.10 [404](#110-error-page-404) · 1.11 [unsupported](#111-unsupported-archetypes--say-so) · 1.12 [ordering rules](#112-cross-archetype-ordering-rules) · 1.13 [footer shapes](#113-footer-shapes--pick-one-never-default-one)
2. [Section spec checklist](#2-section-spec-checklist)
3. [Multi-page sites (authored — not in corpus)](#3-multi-page-sites-authored--not-in-corpus) — 3.1 [page sets](#31-page-sets-by-archetype) · 3.2 [routing](#32-routing--react-router-dom) · 3.3 [shared shell](#33-the-shared-shell) · 3.4 [constant vs per-page](#34-constant-vs-per-page) · 3.5 [per-page hero](#35-per-page-hero-treatment) · 3.6 [prompt economy](#36-prompt-economy--specify-the-shell-once)
4. [Redesign of an existing site (authored — not in corpus)](#4-redesign-of-an-existing-site-authored--not-in-corpus) — 4.1 [establish first](#41-establish-first) · 4.2 [current → target → constraints](#42-write-it-as-current--target--constraints) · 4.3 [URL vs screenshot vs memory](#43-url-vs-screenshot-vs-memory)
5. [App and dashboard UI (authored — not in corpus)](#5-app-and-dashboard-ui-authored--not-in-corpus)

---

## 0. NARRATIVE ORDER (AUTHORED — NOT IN CORPUS)

**Decide this before the section menu.** The 88 files are visual specifications; none of them
argues for its own section order, and none states what a section has to accomplish. Everything
in §0 is authored guidance. Do not present it as observed house style.

The section menus in §1 answer *which blocks conventionally exist for this archetype*. They
do not answer *what order* or *why this block at all*, and a page assembled from the menu
alone comes out as competently-built blocks that collectively argue nothing. Decide the
sequence first, in SKILL.md Step 3, then use §0.2 to land it on real blocks.

### 0.1 The two sequences

**Persuasion** — default, for a visitor who already knows they have the problem:
`Hook` → `Problem` → `Solution` → `Proof` → `Features` → `CTA`

**Mental model** — for a product the visitor cannot yet name, where the category is the thing
needing explanation: `Category` → `Primitives` → `Instance`

Choosing between them, and reordering either for cold vs warm traffic, is SKILL.md Step 3.

### 0.2 Beats → blocks, per archetype

Read down the beat column, across to the archetype. A dash means the beat is conventionally
absent from that archetype, and the reason is given below the table — it is not an oversight
to correct.

| Beat | SaaS / AI (§1.2) | Agency (§1.3) | Portfolio (§1.4) | E-commerce (§1.5) |
|---|---|---|---|---|
| **Hook** | Hero, headline + subhead | Hero, oversized display type | Hero, giant name | Hero, product cutout |
| **Problem** | one line in the hero subhead, or a prose panel before the mockup | — | — | one line in the hero subhead |
| **Solution** | Below-fold product mockup | Services / Capabilities | Bento grid of projects | Product carousel |
| **Proof (light)** | Logo cloud | TrustedBy strip | Stats | Avatar stack · star rating |
| **Features** | Capability grid | Services detail cards | — | Bottom multi-panel grid |
| **Proof (heavy)** | Metrics band · scroll-reveal testimonial | Case studies | Journal | — |
| **CTA** | Final CTA card | Contact / Footer | Contact / Footer | Bottom panel + footer |

Light proof before Features, heavy proof after — see §0.4 for why the beat sits in two places.

**For the six archetypes not tabled** (§1.6 fintech, §1.7 education, §1.8 local service, §1.9
cultural, §1.10 404, §1.11 unsupported), derive the mapping instead of improvising it: the
hero is `Hook`; the block marked **"carries the most weight"** in that archetype's section is
`Solution`; the closing block is `CTA`; and every remaining block is either `Proof` or
`Features` depending on whether it evidences a claim or explains a mechanism. A 404 has one
beat and does not need this step.

**Why agency and portfolio cut the Problem beat.** The work *is* the argument. A studio that
opens by describing a pain point is competing on diagnosis when its differentiator is
execution — which is also why those two archetype menus in §1 have no problem section and why
their heaviest block is the case-study or project grid. Do not add one to satisfy the
sequence.

**Mapping the mental-model sequence onto the same menus:** `Category` is the hero plus one
explanatory line, usually with the below-fold mockup carrying most of the load. `Primitives`
is the capability grid, reframed as building blocks rather than benefits — same layout,
different copy contract. `Instance` is a worked-example section showing the primitives
assembled into one real artifact; it has no corpus equivalent, so specify it as a
media-plus-prose block at the precision bar in §2.

### 0.3 Where the beat goes in the spec

The beat is not a new block in the output document. It lands in the field that already
exists: §2 item 1, *"Purpose — one line: what the visitor should understand or do here."*
Write the beat there. A section whose purpose line cannot name a beat is the section to cut.

### 0.4 When §0 and §1.12 disagree

§1.12's rules are **compositional** — where blocks physically sit, derived from 88 shipped
pages, and about visual rhythm. §0 is about argument. State the precedence once and in one
direction: **§0 decides which beats exist and their relative order; §1.12 decides which
positions a block may occupy.** A beat never gets dropped to satisfy §1.12, and §1.12 never
gets broken to satisfy a beat — the beat splits or nests instead.

The conflict is not a special case. The cold default puts `Proof` before `Features`, and
§1.12 puts social proof between the feature grid and the CTA, so the two disagree on the
default path, not only on warm traffic. It resolves because **`Proof` is not one block:**

| | Light proof | Heavy proof |
|---|---|---|
| **What** | logo strip, one metric line, a rating | testimonials, case metrics, scroll-reveal quote |
| **Where** | immediately after the hook, before Features — satisfies the beat | after Features, before the CTA — satisfies §1.12 |
| **Why there** | it earns permission to keep reading, and needs no argument to land | it is evidence for a claim the visitor has now heard, and is wasted before the claim |

§1.2's own menu already does this: logo cloud at position 3, metrics band at 5, testimonial at
6. That is one beat at two positions, not a contradiction.

The other two cases follow the same rule. **Hero is section 1** always wins — a beat that
wants the first viewport goes *inside* the hero, never above it. A primary action needed
without scrolling goes in the nav, not into a section ahead of the hook.

---

## 1. SECTION MENUS BY ARCHETYPE

### 1.1 Scope rule — pick the shape first

| Request says | Shape | Sections | Corpus share |
|---|---|---|---|
| a hero, a navbar, a component, or nothing about scope | **A** — single section | 1 | ~62% |
| "landing page", "page", or names 2–5 blocks | **B** — landing page | 2–5 | ~25% |
| "full site", "long page", or names ≥5 blocks | **C** — long page | 5–10 | ~9% |
| "website with pages", "/pricing", "/about" | **beyond corpus** | see §3 | 0% |

Default to Shape A. Escalate only on explicit evidence. Section 1 is **always** the hero in every multi-section file in the corpus; the only thing that ever precedes it is a splash/loading screen (28, 35, 43) or a navbar treated as its own numbered block (20, 53, 54, 57).

Counts in brackets below are corpus files using that block. **E** = essential, **O** = optional.

---

### 1.2 SaaS / AI product

Best-supported archetype (7, 20, 50, 57, 62, 64, 65, 66, 68, 87).

| # | Section | E/O | Notes |
|---|---|---|---|
| 1 | Hero — full-bleed video or image, badge/eyebrow, one-line headline with an italic accent word, 1–2 sentence subhead, primary + secondary CTA | **E** | [10] |
| 2 | Below-fold product mockup — dashboard image or hand-coded DOM, bleeding off the container | **E** | [6] |
| 3 | Logo cloud / "Trusted by" strip | O | [5] |
| 4 | Capability / feature grid — 3–4 columns | **E** | [6] |
| 5 | Metrics band — `clamp(48px,10vw,96px)` numbers, tiny uppercase labels | O | [2] |
| 6 | Scroll-driven word-reveal testimonial | O | [2] |
| 7 | Pricing — 2–3 cards, `52px × 28px` toggle with a `20px` knob translated `24px`, giant watermark word behind | O | [1, fully specified in 87] |
| 8 | Final CTA card | O | [3] |
| 9 | Footer — links + social icons, optionally a flipped copy of the hero video | O | [4] |

**Carries the most weight:** the below-fold product mockup. The hero sells the mood; the mockup is the only block that proves the product exists. If the prompt underspecifies one thing, do not let it be this — decide explicitly whether it is a real screenshot URL or hand-coded DOM (50: `custom coded, NOT an image`), and give its scale, crop, bleed and shadow (`--shadow-dashboard: 0 25px 80px -12px rgba(0,0,0,0.08), 0 0 0 1px rgba(0,0,0,0.06)`).

---

### 1.3 Creative agency / studio

(5, 18, 21, 24, 30, 36, 53, 59, 68)

| # | Section | E/O | Notes |
|---|---|---|---|
| 1 | Hero — video, oversized display type, stats row | **E** | [9] |
| 2 | Marquee — GIF site previews, brand names as type, or a text ticker | **E** | [6] |
| 3 | About — 2–3 column with grid images, or a scroll-linked character reveal | O | [4] |
| 4 | Services / Capabilities — 2–4 cards, often per-card video + `group-hover:scale-105` | **E** | [5] |
| 5 | Case studies / Projects — hover-expanding video cards, or sticky-stacking cards | **E** | [4] |
| 6 | Testimonials — carousel or single quote | O | [2] |
| 7 | TrustedBy / partner strip | O | [3] |
| 8 | Contact / Footer — often a marquee wordmark | **E** | [4] |

**Carries the most weight:** case studies / projects. Agency credibility is the work. Specify per-card media, the hover expansion geometry, and the aspect ratios (`aspect-[329/246]`, `aspect-[438/346]`, 18).

---

### 1.4 Portfolio (personal)

(2, 3, 11, 28)

| # | Section | E/O | Notes |
|---|---|---|---|
| 0 | Loading screen — counter `000→100`, rotating words | O | [2] |
| 1 | Hero — giant name (marquee or static), portrait cutout, meta grid | **E** | [4] |
| 2 | Marquee of work previews | O | [2] |
| 3 | About | O | [2] |
| 4 | Bento grid of projects — `grid-cols-1 md:grid-cols-12 gap-5 md:gap-6`, spans `7/5/5/7` | **E** | [1] |
| 5 | Journal / writing — horizontal pills, `rounded-[40px] sm:rounded-full` | O | [1] |
| 6 | Explorations gallery — `min-h-[300vh]` two-column GSAP parallax, lightbox on click | O | [1] |
| 7 | Stats | O | [1] |
| 8 | Contact / Footer with a marquee | **E** | [2] |

**Carries the most weight:** the hero. Portfolios in the corpus are typographic — the name at display scale *is* the design (`text-[220px]`, `leading-[81%]`, `letter-spacing: -6px`). Get the type stack, tracking and leading exact before anything else.

---

### 1.5 E-commerce / consumer product

(39, 41, 82-adjacent; 71 for the token panels)

| # | Section | E/O | Notes |
|---|---|---|---|
| 1 | Hero — product PNG floating oversized off the edge, or 3 bottom bleed photos (`flex-1` vs `flex-[1.265]`, max-heights `min(70vh, 55vw)` / `min(85vh, 70vw)`, 41) | **E** | [3] |
| 2 | Product carousel / rotating cards, 3500ms interval | O | [2] |
| 3 | Bottom multi-panel grid — `grid-cols-1 md:grid-cols-[2fr_1fr_2fr]` with stat/rating overlays | **E** | [1] |
| 4 | Social proof — avatar stack ("98K+"), star rating ("4.6") | O | [1] |
| 5 | Chapter / collection list with image swaps | O | [1] |

**Carries the most weight:** the hero product visual. It is a transparent cutout PNG or a bleed photo strip, never a card — specify the exact overflow, the desktop-vs-mobile duplication (39 ships `**Mobile/Tablet Product Image (lg:hidden)**` *and* `### Desktop Floating Product (lg+ only)` as separate blocks), and the scrim.

**Not in the corpus:** product detail pages, cart, checkout, variant pickers, quantity steppers, price/stock states. E-commerce here means the marketing surface only. See §3.1 for authored page sets.

---

### 1.6 Fintech / crypto

(26, 34, 54)

| # | Section | E/O | Notes |
|---|---|---|---|
| 1 | Navbar — absolute, transparent over hero | **E** | [3] |
| 2 | Hero — video inside a `rounded-2xl` card at `calc(100vh - 96px)`, black text on video | **E** | [3] |
| 3 | Brand marquee inside the hero, below the CTA | O | [1] |
| 4 | Info section — 4-col card grid (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4`, `min-h-80`), first card spanning 2 with a background image | **E** | [1] |
| 5 | "Backed By" marquee row | O | [1] |
| 6 | Use cases — two-column with a second video card at `min-h-[720px]` | O | [1] |
| 7 | NFT / collection grid — square `pb-[100%]` video cards with score chips | O | [1] |

**Carries the most weight:** the inset hero video card. Fintech in this corpus is defined by restraint — a light page (`#F5F5F5`, 54), a contained video rather than full-bleed, `font-medium (600)` as the heaviest weight, negative tracking on all headings. Specify the card inset, radius and the `calc(100vh - 96px)` height precisely; the trust signal is the geometry, not a badge.

---

### 1.7 Education / course platform

Thin support — **one file** (38, "CodeNest"), plus 20 (content platform) as a near neighbour. Treat as an extrapolation and say so if the user needs guarantees.

| # | Section | E/O | Notes |
|---|---|---|---|
| 1 | Hero — dark theme, centre-top SVG ellipse glow (cyan/dark-green, 25px Gaussian blur), video at `opacity: 60%` | **E** | [38] |
| 2 | Floating stat / social-proof card — `200×200px` above the headline, `translate-y-[-50px]` | O | [38] |
| 3 | Mission / Solution pair — two stacked statement sections | O | [20] |
| 4 | Curriculum or platform cards — 3-col, `grid md:grid-cols-3 gap-12 md:gap-8 mb-20` | **E** | [20] |
| 5 | CTA with HLS video background | O | [20] |
| 6 | Footer | **E** | [20] |

**Carries the most weight:** the hero headline + the credibility card next to it. Education pages in the corpus lean on a single confident claim (`"If you don't answer the questions, someone else will."`, 20) rather than a feature grid.

---

### 1.8 Local service business

One file (43, dental clinic) — the whole archetype rests on it. The order is unusual and worth following literally.

- **0.** Splash screen — counter 0→100 over 2000ms — O
- **1.** Navbar — **E**
- **2.** Hero — MaskedCards mosaic (`flex-1 min-h-0 grid grid-cols-1 md:grid-cols-2 md:grid-rows-[1fr_1fr_0.8fr] gap-1.5 md:gap-2`), tight leading `0.79 / 0.9 / 0.95 / 1.05` — **E**
- **3.** Gallery — the same mosaic component reused — **E**
- **4.** Detail / service section — regular `<img>`, solid backgrounds, two floating overlay cards — **E**

**Carries the most weight:** the shared mosaic. One masked-card grid does double duty as hero and gallery — that reuse *is* the design system for this archetype. Also note 43's constraints: `No external packages beyond React and Tailwind`, `no icon libraries`, `Everything lives in one App.tsx file`. Local-service prompts should stay dependency-free.

**Not in the corpus:** hours, address blocks, embedded maps, booking forms, phone-tap CTAs, review widgets. If the user wants those, they are outside what has been observed — build them, and say in the **chat reply** that they have no house pattern to inherit. The caveat is for the user; the file stays a clean instruction to build.

---

### 1.9 Museum / cultural / editorial

(82, plus 1 as a vanilla scroll-story and 37 as fashion/archive). Three sections, all essential: **1.** animated logotype + delayed video reveal → **2.** a spacer section a foreground element overlaps into → **3.** two-column dark panel, auto-cycling chapters, dissolve transitions, 35%/65% split.

**Carries the most weight:** the foreground overlap. The pterodactyl/grass strip crossing a section boundary is the whole trick; specify z-index, overlap distance, and `Do not remove the spacer`-style protection (cf. 7).

---

### 1.10 Error page (404)

(25, 83, 88). Essential: 100vh with `No scrolling` → fullscreen video or fixed PNG background → giant "404" as the primary graphic (scaled type, gradient-clipped, or `295.751px` with `-24.6459px` tracking) → navbar with a back CTA → bottom content of one apologetic line + 1–2 navigation cards. Optional: mobile menu overlay.

**Carries the most weight:** the "404" numeral treatment. Everything else is chrome.

---

### 1.11 Unsupported archetypes — say so

| Requested | Status |
|---|---|
| **Documentation site** | **Not supported.** Zero docs sites in the corpus — no sidebar nav, no in-page TOC, no code-blocks-as-content, no search, no versioning. The nearest neighbours are 71's 8-panel style guide and the hand-coded dashboard previews (50, 62, 65, 87). A prompt for a docs site is extrapolating; say so in the **chat reply** rather than implying house precedent, and keep the file itself a clean instruction to build. |
| **Blog / CMS-backed content** | Not supported. No MDX, no markdown rendering, no post data model. 28's "Journal" is four hard-coded pills. |
| **Multi-page routed site** | Not in corpus. See §3 (authored). |
| **Redesign of a named existing site** | Not in corpus — every file recreates its own design. See §4 (authored). |
| **App / dashboard with real states** | Not in corpus beyond decorative mockups. See §5 (authored). |
| **Auth, pricing checkout, account settings, legal pages, cookie consent** | Zero occurrences. |

---

### 1.12 Cross-archetype ordering rules

These are **compositional** — about visual rhythm, derived from where blocks sit across the corpus. *(Precedence note, authored:* they decide which positions a block may occupy; §0 decides which beats exist and their relative order. Neither overrides the other — a beat that wants a forbidden position splits or nests. §0.4.*)*

- Hero is section 1. Only a splash screen precedes it.
- A marquee, if present, sits at position 2 — immediately after the hero, before any prose.
- Social proof (logo cloud, TrustedBy, testimonials) never opens and never closes; it sits between the feature grid and the CTA.
- Footer is last, and in the corpus it frequently reuses hero media (a flipped copy of the hero video, a half-width video, a wordmark marquee). **Size the footer to the site, and fill it with what the visitor actually wants there.** The four-column link grid — Product / Company / Resources / Legal — is a pattern from sites with forty pages and a support org. On a five-page site it produces three columns holding two links each, all of them already in the nav, and the result is a large grey region that says nothing. Below about eight pages, drop the sitemap: one wide column with the wordmark at display scale, the single primary action repeated, and the two or three facts the visitor came looking for. What those facts are depends on the kind of site, and this is the one place where getting it wrong is most visible:

| Site type | What belongs in the footer |
|---|---|
| Restaurant, café, food outlet | Where to order, opening hours, the address or a nearest-outlet link, and the social handle — food brands are found on social, so that link is functional, not decorative |
| Local service or trade | Phone number as a `tel:` link, service area, hours, licence or certification number |
| SaaS or product | Sitemap is legitimate here if the pages exist, plus status page, docs, and the legal row |
| Portfolio or studio | Contact email at readable size, the current availability line, and two or three social links |
| Commerce | Shipping and returns, size guide, contact, payment marks |
| Event | Date, venue, ticket link, and the schedule anchor |

  A footer that repeats the nav's links and adds a copyright line has spent a full section of page height on nothing. If there is genuinely nothing to put there beyond the wordmark and a copyright, make it a `pad="band"` strip rather than a full section — an honest hairline is better than a padded void.
- Two heavy video sections back-to-back does not occur; the corpus alternates video with a solid-colour panel.
- Do not add accessibility, testing, SEO, or state-management sections. Out of style. If the user asks, say the corpus does not cover it rather than inventing a convention.

### 1.13 Footer shapes — pick one, never default one

§1.12 above decides what goes *in* the footer. This decides what the footer *is*. Without an
enumerated set the footer is the one block that comes back identical on every site, because it
is specified last, carries no archetype menu of its own, and is the block a builder is most
willing to fill from habit. Name the shape by its ID in the spec the same way a hero layout
family is named — `Footer: Ft1 masthead`, not just prose.

| ID | Shape | What it is | Reach for it when |
|---|---|---|---|
| **Ft1** | **Masthead** | Wordmark and tagline anchor one band; the primary CTA on the same row where there is one; hairline, then a meta row of copyright, contact and one or two links. | The site has few real destinations and the footer's job is one last action. Default for editorial and premium. |
| **Ft2** | **Inline single line** | One horizontal line of credits, address and copyright, hairline above, no columns at all. | Modern-minimal or technical moods where even Ft1's band reads as too much. The quietest option on the menu. |
| **Ft3** | **Index columns** | Three or four short link columns under small-caps headings. | Only when the pages genuinely exist — §1.12's rule stands, and this is the shape it's warning about. |
| **Ft4** | **Statement close** | One large display sentence dominates — a closing line, not a sitemap — wordmark and minimal links beneath in muted type. This is the closing-CTA shape: the footer *is* the final CTA, so a page choosing it drops the separate CTA section above. | Atmospheric or premium moods, or any page that would otherwise end with a CTA section and then a footer repeating the same sentence. |
| **Ft5** | **Newsletter-first** | The signup form is the primary footer element; everything else is small muted type beneath. | Audience-building is a real, stated goal — not a default add-on to another shape. |
| **Ft6** | **Marquee** | The brand name at display scale as an infinite ticker, or oversized static type cropped by the viewport edge, meta row beneath. Build the loop with effects-and-type §2.9 — the seamless recipe, not a `w-max` track. | Editorial, agency, portfolio, anything type-led and playful or brand-forward. |
| **Ft7** | **Split with media** | Two columns: a reused hero asset or a wide low-contrast still on one side, links and CTA on the other. | An asset is already loaded and worth reusing. asset-playbook Slot 16; never introduce a second hero-weight file for the least-viewed block. |
| **Ft8** | **Hairline band** | `pad="band"`, one line: mark, copyright, two links. | Single sections, thin sites, and any case where the honest answer is that there is nothing more to put there. §1.12 already prefers this over a padded void. |

**⚠️ Ft3 with a social row — wordmark and tagline on the left, two or three short link
columns on the right, hairline, copyright — is the single most reliable "an AI built this"
footer, and it is what every shape on this menu exists to displace.** It is not banned
outright: a genuine documentation root or a hub site with real Product/Company/Resources
sections earns it. What is banned is reaching for it *by default*, on a five-page marketing
site with nothing to put in three of the four columns, because it was the shape that needed
no decision. If Ft3 is the shape you are about to write and the site has fewer than about
eight real destinations, stop and pick again from Ft1, Ft2, Ft4, Ft6 or Ft8 instead.

**Mood routing — a starting point, not a lookup table to apply blindly:**

| Mood | Default | Also reasonable |
|---|---|---|
| Premium, editorial, elegant | Ft1 | Ft4, Ft2 |
| Technical, minimal | Ft2 | Ft1, Ft5 |
| Playful, brand-forward | Ft6 | Ft4, Ft5 |
| Commerce | Ft5 | Ft3, Ft2 |
| Documentation root or hub | Ft3 | Ft1 |

**Across a multi-page site, the footer is one component, chosen once.** Within one project
this table is consulted a single time; every route shares the result. Across *different*
projects for the same user, rotate away from whichever shape the last build used rather than
reaching for the mood's default every time — two premium-mood sites in a row both landing on
Ft1 is the same monoculture Ft3 produces on its own, just one level up.

Three rules on top of the menu:

- **The footer shape must not repeat the layout family of the block directly above it.** A
  closing CTA in a two-column split followed by a two-column split footer reads as one block
  that failed to end. This is the family-reuse rule applied to the last join on the page.
- **Choosing Ft4 (statement close) deletes the separate CTA section.** Pick one or the other;
  a page carrying both repeats its own last sentence.
- **State the footer's tone in the sequence, then apply prompt-anatomy §3.5.** A shared footer
  keeps its own top pad unless the block above it is the same tone on *every* route. That join
  arithmetic is the most common footer defect and it stays invisible until you look at a page
  other than the home page.

---

## 2. SECTION SPEC CHECKLIST

Per section, pin all seven. A section missing any one of these is not buildable.

1. **Purpose** — one line: what the visitor should understand or do here. Also the negative: what this section is *not* (`no cards-as-hero`, `no stat strips`).
2. **Copy, verbatim** — every headline, subhead, eyebrow/badge, button label, nav item, stat, caption, placeholder, in quotes, with punctuation, emoji and typos preserved. Never paraphrase, never write "e.g." Line breaks are content: `"we'd love to\nhear from you!"`.
3. **Layout structure** — DOM order top→bottom; the grid or flex string in full (`grid grid-cols-1 md:grid-cols-[2fr_1fr_2fr] gap-6`); container `max-w-[…]`; section height (`min-h-svh`, `calc(100vh - 96px)`, `min-h-[720px]`); padding as a full responsive Tailwind string; z-index for every layer that overlaps.
4. **Media** — exact URL (never a placeholder; if no URL exists, build it from CSS/SVG/DOM instead), fit (`object-cover` vs `w-full h-auto block`), aspect ratio, any scale/crop (`scale-[1.2]` and *why*), and the scrim decision stated explicitly — either the overlay values or `NO dark overlay, NO gradient overlay, NO semi-transparent layer`. Silence on the scrim is the one gap the corpus treats as an error.
5. **Typography** — family, weight, size (breakpoint ladder / `clamp()` / fixed px), `line-height`, `letter-spacing`, colour + opacity step. Display type gets sub-1 leading and negative tracking; micro-labels get positive tracking and uppercase.
6. **Interaction and motion** — entrance (keyframe, duration, easing, stagger ladder in ms), hover (name every transition, or state `Only transitions: …`), scroll-linked behaviour with its trigger range, and any state (`useState` booleans and indices only). If static, say so: `No animations are defined in this component — it is purely static styling.`
7. **Responsive collapse** — what happens at each breakpoint: reordering, hiding (`lg:hidden` / `hidden lg:block` twins), grid-column change, type step-down, padding step-down, and whether a mobile-specific variant of the block exists. Name the breakpoints even when they are Tailwind defaults.

Two habits that make the above land: annotate the heading itself with position/z-index/breakpoint (`### Hero Content (z-[2], relative)`, `### Desktop Floating Product (lg+ only)`), and give the reason beside the number (`scale-[1.2] on large screens for a slight crop — the interesting content is in the lower portion of the frame`).

---

## 3. MULTI-PAGE SITES (AUTHORED — NOT IN CORPUS)

The corpus has **zero** routed multi-page sites: no React Router, no `/about` or `/pricing`, no `<Link to=…>`, no route transitions. Everything below is authored guidance written to be consistent with corpus conventions, for the default stack **React + TypeScript + Vite + Tailwind**. Say plainly that it extends beyond observed practice if the user asks what is grounded.

### 3.1 Page sets by archetype

| Archetype | Pages | Notes |
|---|---|---|
| **Marketing site** | `/` · `/pricing` · `/about` · `/contact` · `*` (404) | Minimum viable set. `/` carries the full section menu from §1; the rest are 2–4 sections each. |
| **Agency / studio** | `/` · `/work` · `/work/:slug` · `/services` · `/about` · `/contact` · `*` | `/work` is a grid; `/work/:slug` is the case study and should be the most designed page after `/`. |
| **E-commerce** | `/` · `/shop` · `/product/:slug` · `/cart` · `/about` · `*` | `/product/:slug` needs gallery, variants, quantity, add-to-cart, stock state — none of which have corpus precedent. Specify them from scratch. |
| **SaaS with app shell** | Marketing: `/` · `/pricing` · `/docs` (flag as unsupported, §1.11) · `/login`. App: `/app` · `/app/:section` · `/app/settings` | Two shells, not one: a marketing shell (transparent nav over hero, big footer) and an app shell (fixed sidebar, dense topbar, no marketing footer). Never share one shell across both. |
| **Portfolio** | `/` · `/projects/:slug` · `/about` · `*` | Keep it to three; portfolios lose force when spread thin. |

Add `*` (404) to every set — the corpus has a strong 404 pattern (§1.10) to inherit.

**Large sites — think in templates, not pages.** These page sets are recommendations, not
minimums, and there is no required page count. Past roughly six pages, specifying each
one individually produces a prompt that repeats itself into unusability and drifts out of
consistency. Instead identify the templates — a twenty-page site is typically `home`,
`listing`, `detail`, `simple content page`, `form page`, `404` — specify each template
once with its section blocks, then supply a content list naming which pages use which
template and what changes per page (title, copy, media, accent). Six specifications plus
a table beats twenty near-duplicate blocks, and it is what keeps page 17 looking like
page 2.

### 3.2 Routing — react-router-dom

Add `react-router-dom` to the dependency block. It is the only addition to the corpus whitelist that a multi-page site requires; keep the rest of the ban intact (`No other UI libraries.`).

Specify the route table as a literal shape, not prose:

```tsx
// src/App.tsx
<BrowserRouter>
  <Routes>
    <Route element={<SiteShell />}>          {/* persistent nav + footer */}
      <Route index element={<Home />} />          {/* /            */}
      <Route path="pricing" element={<Pricing />} />
      <Route path="work" element={<Work />} />
      <Route path="work/:slug" element={<CaseStudy />} />
      <Route path="about" element={<About />} />
      <Route path="contact" element={<Contact />} />
    </Route>
    <Route element={<AppShell />}>           {/* sidebar, no marketing footer */}
      <Route path="app" element={<Dashboard />} />
      <Route path="app/settings" element={<Settings />} />
    </Route>
    <Route path="*" element={<NotFound />} />     {/* full-bleed, own shell */}
  </Routes>
</BrowserRouter>
```

Also pin:

- **Scroll restoration** — route change scrolls to top; a `<ScrollToTop />` effect on `useLocation().pathname` calling `window.scrollTo(0, 0)`. Use `useLayoutEffect`, not `useEffect`: in an effect the new page paints once at the old scroll position and then jumps, which is visible and reads as the page having loaded twice. Without it entirely, every deep page opens mid-scroll.
- **Active nav state** — `NavLink` with an explicit active treatment (e.g. `aria-current="page"` plus full opacity while inactive links sit at `/60`). Give the exact opacity step, not "highlighted".
- **Route transitions** — the default is `No route transition — pages swap instantly.` and on most marketing sites that is also the right answer. A route change is not an animation opportunity; it is the one moment the visitor is waiting on the interface, and anything added there is subtracted from how fast the site feels. If you do specify one, it is an opacity-only fade *in* on the arriving content, 120ms at most, with no exit animation — and never `key={pathname}` on the outlet, which forces an unmount and remount so the fade starts from a blank frame instead of from the old page.
- **Navigation must not stage.** Three separately-reasonable decisions compose into a page that appears to load twice, and a spec that contains all three ships that bug: a keyed route transition, per-route code splitting, and entrance animations that wait on an `IntersectionObserver`. Each one delays the first useful frame after a click — the remount blanks the outlet, the split fetches a chunk, and the observer cannot fire until after the first paint, so every section on the new route starts at `opacity: 0`. Together they produce a blank screen, then a flash at the wrong scroll position, then a fade. Pick at most one, and state in the document that **the arriving route's first viewport is painted with its content already visible.**
- **Every internal navigation goes through the router.** An in-app destination is reached with `Link` / `NavLink`, or `useNavigate` for a programmatic move — never a raw `<a href="/route">` and never a `window.location` assignment. A raw anchor or a location write to an internal route triggers a full document reload: the browser tears down the app, holds the current page on screen for a beat, then refetches the whole bundle and remounts from scratch — which is read as *"the old page loads first, then it navigates."* It bites hardest on buttons and cards that navigate, because a `<Button>` or a clickable card is easy to wire as `onClick={() => window.location = …}` or to wrap in an `<a href>`; say explicitly that these route through the client router. Genuinely external and non-navigation targets — `mailto:`, `tel:`, file downloads, off-site URLs — stay plain anchors and are the reason the check is *internal* paths only. The same rule holds for other client routers under their own primitive (`next/link` and equivalents); only a true single-page site with no router is exempt, having no internal routes to reach.
- **File layout** — `src/pages/*.tsx` for routes, `src/components/*.tsx` for shared blocks, `src/shell/SiteShell.tsx`. Ship the ASCII tree; ~10% of corpus files do, and it earns its place once there are pages.

### 3.3 The shared shell

One component owns the persistent chrome and renders `<Outlet />` between nav and footer:

```tsx
// src/shell/SiteShell.tsx
<div className="min-h-svh bg-[#F5F5F5] text-[#111]">
  <Navbar />                {/* fixed z-50, or absolute over hero — see below */}
  <main><Outlet /></main>   {/* every page's sections render here */}
  <Footer />
</div>
```

Decisions the prompt must make about the shell:

- **Nav positioning conflict.** A transparent nav absolutely positioned over a full-bleed hero works on `/` and breaks on `/pricing`, where there is no hero behind it. Resolve it one of two ways and state which: (a) nav is always `fixed` and gains a background after `scrollY > 24` (`bg-white/70 backdrop-blur-xl` + a `1px` hairline border, `200ms` transition), or (b) nav is transparent only on routes with a full-bleed hero and solid elsewhere, driven by a `variant` prop the page sets.
- **Top offset.** Pages without a full-bleed hero need `pt-[88px]` (or whatever the nav height is) so content clears the fixed nav. Give the number once, in the shell spec.
- **Page geometry.** Three lines that belong in the shell spec because getting them wrong breaks every route at once: `html` gets `overflow-x: clip` and nothing else gets an `overflow-x` at all; sections are full-width with the container **inside** them, so full-bleed needs no `100vw` or `w-screen`; and every `position: sticky` element states its own `top` offset relative to the nav height. The habitual `html, body, #root { overflow-x: hidden }` reset gives the site a double scrollbar and disables sticky positioning site-wide. effects-and-type §2.13.
- **Shared primitives take variants, not `className` overrides.** A button, chip or eyebrow that appears in a second colourway on one panel gets an enumerated `tone` prop in the primitives block. Passing conflicting colour utilities through `className` resolves by stylesheet order and the loser renders invisible. prompt-anatomy §3.4.
- **Footer.** Identical on every marketing route. If it reuses hero media, say which page's media it borrows.
- **404 sits outside the shell** when it is full-bleed and `No scrolling` — that is the corpus 404 pattern, and it cannot live inside a shell with a footer.

### 3.4 Constant vs per-page

**Must be identical across all pages** — this is what makes it one site:

- Design tokens: every hex, HSL triplet and CSS variable. Define once in `index.css`; no page introduces a new colour.
- Type scale: the same families, the same size ladder, the same tracking/leading rules per role (display, heading, body, micro-label).
- Spacing rhythm: one section padding string and one container width, each defined once as a primitive with enumerated props — `<Section>` and `<Container>` — and never restated inline. These are the two values a weak builder drops in full, taking every gutter and every gap on the site with them. prompt-anatomy §3.4, self-verification §4.
- Nav and footer: same markup, same order, same items.
- Motion language: one easing curve (`cubic-bezier(0.22, 1, 0.36, 1)`), one entrance pattern, one stagger step (e.g. `80ms`), one hover duration.
- Radius and shadow families: one radius set, one shadow set.

**Should differ per page**, or pages read as clones:

- Hero treatment and height (§3.5).
- Dominant layout: `/` alternates full-bleed and contained; `/pricing` is a centred card row; `/about` is an asymmetric two-column (`grid-cols-[400px_1fr]`, `gap-24 xl:gap-48`); `/work` is a grid; `/contact` is a narrow column (`max-w-3xl`).
- Media weight: one video-heavy page maximum. Other pages use stills, type, or CSS-built visuals.
- Background rhythm: give each page a different sequence of panel colours drawn from the same token set — not different colours.
- Accent usage: reserve the loudest accent for `/` and the final CTA; use it sparingly elsewhere.
- Section count: `/` is the longest. Interior pages run 2–4 sections. Resist padding them out.

### 3.5 Per-page hero treatment

| Page | Hero |
|---|---|
| `/` | Full-bleed, `min-h-svh`, video or large image, the loudest type on the site. The one place the full §1 hero pattern applies. |
| `/pricing` | No media. `pt-[160px] pb-16`, centred headline + one-sentence subhead + the billing toggle. Cards start above the fold. |
| `/about` | Half-height (`min-h-[60svh]`), one still image or a solid panel, headline left-aligned. Never reuse the `/` video. |
| `/work` | Type-only band, `pt-[180px]`, then the grid immediately. The work is the imagery. |
| `/work/:slug` | Full-bleed single hero image with the project title overlaid; height `70svh` so the case study body is visibly next. |
| `/contact` | Shortest of all. Headline + line of copy, `pt-[140px]`, then the form. |
| `/app/*` | No hero. Page title in the topbar, content starts immediately. |

Rule of thumb: exactly one page gets a `100svh` hero. Every other page's hero is shorter than it, and the ladder down should be visible.

### 3.6 Prompt economy — specify the shell once

A multi-page prompt that respecifies tokens, nav and footer per page becomes unusable — it will run to thousands of lines and the model will drift between contradictory restatements.

Structure the prompt like this:

1. **Opener** — one sentence: build verb + "multi-page site" + brand in quotes + stack including `react-router-dom` + the library ban.
2. **PART 1 — GLOBAL** (specify once, in full, at corpus precision):
   `Stack / dependencies` · `Fonts` · `Color tokens / CSS variables` · `Global CSS` · `Type scale` · `Spacing rhythm and container` · `Motion language` · `Shared primitives` (buttons, cards, the glass class) · `Asset URLs (all pages, hoisted)` · `Route table` · `SiteShell: Navbar` · `SiteShell: Footer` · `Scroll restoration and route transition`.
3. **PART 2 — PAGES**, one heading per route: `## PAGE: / (Home)`, `## PAGE: /pricing`. Under each, only the sections unique to that page, each following the §2 checklist, and each referring back by name: *"container: the global container", "entrance: the global stagger at 80ms", "accent: `--accent`"*. Never restate a token value inside a page block.
4. **PART 3 — CLOSING**: negative-constraint block (`Do not introduce a colour outside the token set. Do not vary the section padding. Do not add a route transition other than the one specified.`) then a per-page section-count recap as a table.

Two hard rules: a value appears exactly once in the whole prompt, and every page block ends with its responsive collapse. If a page needs a token that does not exist yet, add it to PART 1 rather than inline.

---

## 4. REDESIGN OF AN EXISTING SITE (AUTHORED — NOT IN CORPUS)

The corpus does pixel-faithful **recreation** — `Recreate this page pixel-faithfully`, `Reproduce all values verbatim; they are not approximations`. It never redesigns a named existing site. Recreation and redesign pull in opposite directions: one forbids invention, the other requires it. A prompt that mixes the two registers produces a muddle.

### 4.1 Establish first

Do not write a line of spec until these four are answered. Ask if unknown; do not guess.

1. **What stays.** Brand marks, colours, typefaces, product screenshots, section order, URLs, existing copy — enumerate them. These become the constraint block, phrased as flatly as the corpus phrases prohibitions.
2. **What goes.** Name the specific things being removed, not a mood. `Remove the carousel. Remove the four-column footer. Remove the stock photography.`
3. **What the current site gets wrong.** One or two diagnoses, each with the fix implied: *"headline competes with the hero image because both are centred and the same visual weight"*, *"nine nav items"*, *"body copy at 14px/1.4 across a 1400px measure"*. Vague diagnoses ("looks dated") produce vague redesigns.
4. **Are copy and IA in scope?** Four combinations, and they produce different prompts:
   - copy fixed, IA fixed → a pure visual reskin; every string and section stays, only tokens/type/layout change
   - copy fixed, IA open → resequence and merge sections, reuse strings verbatim
   - copy open, IA fixed → rewrite headlines within the existing section order
   - both open → effectively a new site; go to §1 and pick an archetype menu, keeping only brand constraints

### 4.2 Write it as current → target → constraints

Three-part body, in this order:

- **CURRENT STATE** — factual description of what exists today, at enough resolution to be recognised. Section order, current palette hexes, current type stack, what the hero contains. Neutral tone, no critique here.
- **TARGET STATE** — the new spec at full corpus precision: tokens, fonts, section order, per-section §2 checklists. This is the bulk of the prompt and it reads exactly like a normal corpus prompt.
- **CONSTRAINTS THAT MUST SURVIVE** — the §4.1(1) list, as a negative block: `Keep the wordmark SVG exactly as-is — do not redraw it. Keep the five nav items and their order. Keep all headline and body copy verbatim; this is a visual redesign only. Keep the /pricing tier names and prices. Do not introduce a colour outside the new token set.`

Add one line naming the intent so the model does not default to recreation: `This is a redesign, not a recreation. Where CURRENT STATE and TARGET STATE conflict, TARGET STATE wins; where CONSTRAINTS conflict with TARGET STATE, CONSTRAINTS win.` That precedence sentence is the single most useful line in a redesign prompt.

### 4.3 URL vs screenshot vs memory

| Input | Handling |
|---|---|
| **Screenshot** — the strongest input for visual values | Read layout, palette, type scale and spacing off the image, and measure rather than estimate: the distance from the viewport edge to the first character, where a column starts and stops, how tall a band is relative to the fold. State plainly what it cannot tell you — hover states, scroll behaviour, motion, breakpoints below the captured width, and anything below the crop. Ask for those or specify them as new design in TARGET STATE, labelled as new. A screenshot gives no asset URLs: every image either gets a supplied URL or is rebuilt from CSS/SVG/DOM. Never emit a placeholder instruction. |
| **URL** | Fetch it, and be exact about what a fetch does and does not return. It returns **visible copy and rough section order** — take verbatim strings from it, since that is the one thing it gives reliably. It does **not** return computed styles: no resolved hexes, no font families, no container widths, no asset URLs. Those need a browser running the cascade, custom properties and media queries, and a JS-rendered page may return almost nothing. So do not write a hex, a font or a width into CURRENT STATE on the strength of a fetch. Either fetch the stylesheet directly and quote what is literally in it — flagged as authored CSS, not computed output — or ask the user for the brand values, or request a screenshot, which is the input that actually carries visual fact. If the fetch fails, say so and fall back to the memory row. |
| **From memory / description** | Do not assert values you have not seen. Write CURRENT STATE as the user's description, attributed (`per the description: three-column feature grid, blue primary, sans-serif throughout`). Keep it short and put the precision in TARGET STATE, where invention is legitimate. Flag guessed values explicitly rather than passing them off as observed. |

**The failure this table exists to prevent is false precision.** CURRENT STATE is the one block
in a redesign prompt that claims to be factual, so a fabricated hex there is worse than an
admitted gap: it survives into the constraint block, the builder preserves it as though the
user asked for it, and nobody can tell which values were observed. Where a value was not
observed, say which input would supply it — that sentence costs one line and is the difference
between a document that is honest about its inputs and one that is confidently wrong.

If the user supplies a URL or screenshot of a site they do not own, treat the visual design as reference only and do not reproduce their logo, photography or copy as assets in a new brand's site.

---

## 5. APP AND DASHBOARD UI (AUTHORED — NOT IN CORPUS)

The corpus is marketing-page-heavy and stops at the happy path. Its dashboards are decorative props — hand-coded DOM behind glass, `custom coded, NOT an image`, `not a charting library` — with hard-coded numbers like `$8,450,190.32`. It has **no skeletons, no error boundaries, no empty states**; its only loading UI is a decorative splash. Real product UI therefore needs states the corpus never specifies. Add them explicitly.

Per data-bearing view, pin five states — each with its own copy, layout and height behaviour:

- **Loading** — skeleton or spinner, which one, and the container height it holds so the layout does not jump. Row count for skeleton tables. Pin a minimum display duration if flicker is a risk.
- **Empty** (no data yet, valid state) — headline, one line of explanation, one primary action, optional illustration. Verbatim copy, as always.
- **First-run** (empty *and* the user has never acted) — differs from empty: it teaches. Onboarding checklist or a sample-data toggle, and the condition under which it stops showing.
- **Error** — inline vs full-view, the message string, a retry affordance, and whether partial data stays on screen. Never a bare "Something went wrong" without a next action.
- **Partial / filtered-empty** — "no results for «query»", with a clear-filters action. Distinct from empty; users read them differently.

**Say how each state announces itself, not only how it looks.** These five swap content in place, which is the case a screen reader misses entirely: give the region that holds them `aria-live="polite"` and `aria-busy` while loading, and the error message `role="alert"`. A view that silently replaces a table with "no results for «query»" has told a sighted user everything and a screen-reader user nothing. Same rule as the form in effects-and-type §2.20.

**The error state above is a caught failure; specify the uncaught one too.** This is the corpus gap named at the top of this section, and product UI is where it earns its keep: **one error boundary per data-bearing panel, not one at the app root.** A root-level boundary turns a single failed chart into a blank application, which is strictly worse than the panel it was meant to protect. The boundary's fallback is that panel's own error state — the message string and retry affordance already specified above — so a throw and a failed fetch look the same to the user and the surrounding shell, nav and sibling panels stay usable. Marketing pages need this only around a lazy island; motion-and-loading §8 has that case.

Also specify:

- **Data density** — row height (`44px` comfortable / `32px` compact), whether a density toggle exists, font size for tabular data, and `font-variant-numeric: tabular-nums` on numeric columns.
- **Table / list behaviour** — column set and alignment (numbers right, text left), sortable columns and the default sort, sticky header, pagination vs infinite scroll with page size, row selection and what the bulk-action bar contains, row click target vs inline actions, truncation rule for long cells, and the mobile collapse — a table becomes stacked cards or a horizontally scrolling region with a pinned first column; pick one and say which.
- **App shell** — sidebar width collapsed/expanded, topbar height, where breadcrumbs live, and that the marketing footer does **not** appear (see §3.3).

Keep the motion language quieter than the marketing pages: shorter durations (`120–180ms`), no entrance staggers on data, no scroll-linked video. Product UI that animates like a landing page feels slow after the third visit.
