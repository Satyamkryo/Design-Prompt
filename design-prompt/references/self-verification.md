# Self-verification — the closing block that makes the builder check its own work

Read this when writing the `## Done means` block, which is every time.

A spec can be obeyed perfectly at the value level and still come out wrong at the spatial
level. Every hex code, class string, easing curve and copy string lands, and the page is
still broken — because the thing that broke was the container, and a missing container
looks like nothing at all in the code. There is no error, no warning, no red squiggle.
The only place it exists is on screen.

That is what the closing block is for, and why a vague one is worse than none: it teaches
the builder that it has already checked.

## Contents

- [1. Two channels — write for both](#1-two-channels--write-for-both)
- [2. Shape and position of the block](#2-shape-and-position-of-the-block)
- [3. The seven structural checks](#3-the-seven-structural-checks)
- [4. Countable invariants — the half that works on a one-shot builder](#4-countable-invariants--the-half-that-works-on-a-one-shot-builder)
- [5. Conditional checks by feature](#5-conditional-checks-by-feature)
- [6. How to phrase an item](#6-how-to-phrase-an-item)
- [7. What this is not](#7-what-this-is-not)

---

## 1. Two channels — write for both

Builders differ in one way that decides whether a check can run at all: whether the thing
reading the document can see the page it produced.

| Builder class | Examples | Can it verify visually? | Give it |
|---|---|---|---|
| **Scaffold + loop** | Lovable, Bolt, Replit Agent, Cursor or Kiro with a browser tool | Yes — renders, screenshots, iterates | **Observable checks** at named viewport widths |
| **One-shot generator** | Google AI Studio Build, a plain chat window, most single-turn builds | No — emits files once and stops | **Countable invariants** it can verify by reading its own output |

Both halves go in every document, because you do not know which tool the user will paste
into. An observable check handed to a builder with no eyes is decoration; a count handed
to a builder with eyes is still useful. The cost of including both is about twelve lines.

This split is not theoretical. One 11-part spec, containing the literal strings
`mx-auto max-w-[1340px] px-5 sm:px-8 md:px-12 lg:px-16` and
`py-20 sm:py-24 md:py-32 lg:py-40` in its global block, was built by two platforms. The
scaffolding builder applied both. The one-shot generator applied neither — every heading
started at x≈0 with ~35px shaved off the left of the buttons, and every section butted
into the next hard enough that one section's link row overlapped the next section's
eyebrow. Its checklist had ten items and passed all of them, because not one of them
mentioned a gutter or a gap.

---

## 2. Shape and position of the block

Last block in the document, after the prohibitions. Heading `## Done means`
(`## Acceptance` · `### Done means` · `## Before you call it finished`).

- **Size it by formula, not by a fixed range.** The structural checks from §3 that apply at
  this scope, plus one item per applicable feature from §5, plus the count list as a single
  final item. That lands between eight and fifteen for most documents. The counts are one
  item containing a list, not one item each — otherwise a product-UI spec with six
  applicable features overruns any budget and gets skimmed. Never pad the list to hit a
  number: an inapplicable item teaches the builder that items are ignorable.
- **Open with the channel instruction**, one line: *"Check items 1–N against the running
  page at the stated widths, not against the code. Then run the count list in the last item
  against the code you have written. Report each item by number."*
- **Every item is numbered, and the list is closed.** A fixed, finite list is what lets you
  say *report each item by number* — the only phrasing that reliably stops a builder from
  answering "all checks pass" without having checked anything.
- **Every item is one claim plus its remedy.** A builder that finds a failure and has not
  been told the fix will improvise, and the improvisation is usually worse than the bug —
  this is the same mechanism that makes an asset row without a stated fallback produce a
  competitor's logo on the page.
- **Every visual item names the width it is checked at.** "Responsive" is not a width.
- **Numbers, not adjectives.** `≥64px of clear space` is checkable. `comfortable spacing`
  is not, and a builder will always rate its own output comfortable.

---

## 3. The seven structural checks

Ordered by blast radius — a page can survive a wrong easing curve, not a missing
container. Include all seven in any document larger than a single static section. For a
single section, items 1, 3, 5, 6 and 7 apply as written; item 2 drops "on every route" and
is checked on the one page; item 4 keeps the no-overlap half and drops the between-section
gap, since there is nothing to sit between.

| # | Check | Threshold | Remedy to state inline |
|---|---|---|---|
| 1 | **Every section renders its text** | Load the page with the animation library prevented from initialising — comment out the `gsap.registerPlugin` / provider line, or throw inside the init. Every section still shows its heading and body. *(Do not test this by disabling JavaScript: the stack here is a Vite React SPA, so with JS off the page renders nothing and the check tells you only that.)* | No element rests at `opacity: 0` in CSS. Animate with `gsap.from()` or a class the script adds, so the resting state is the visible one. |
| 2 | **One vertical scrollbar, no horizontal one** | At 1280px and again at 1920px, on every route. | Two vertical tracks means `overflow-x: hidden` reached `body` or `#root`; use `overflow-x: clip` on `html` alone. A horizontal track means a `100vw`, a `w-screen`, or a breakout margin survived. |
| 3 | **Content never touches the viewport edge** | At 1280px the distance from the viewport's left edge to the first character of every heading, paragraph and button label equals the container's stated padding — not zero. At 1920px the left and right gutters are equal to within 2px. **Run the centring half above the container's own max-width.** A missing `mx-auto` is invisible at any viewport narrower than the max-width: at 1280px a `max-w-[1360px]` container renders identically whether or not it is centred, because there is no free space to distribute. Only a viewport wider than the token — 1920px against a 1360px container — separates the two, where the correct build shows two equal margins and the broken one shows content pinned left with the whole surplus on the right. Measure the first character, not the box: a padded container and an unpadded one look alike until something is measured against the viewport edge. | The section is full width and the max-width container lives inside it. Every block is wrapped in the container primitive; nothing is hand-assembled. Where the gutter is zero and the width is still capped, the builder reproduced the max-width token and dropped `mx-auto` and the `px-…` ladder — ship the primitive as a file rather than a string, prompt-anatomy §3.4. |
| 4 | **Sections do not touch or overlap** | At 1280px there are at least 64px of clear vertical space between the last text baseline of one section and the first text baseline of the next. No two text elements' boxes intersect anywhere on the page. | The section-padding string is missing from the wrapper. Apply the padding primitive to every top-level block; do not vary it per section. |
| 5 | **The first viewport's content fits inside it** | At 1280×800, every element of the hero content stack — including the bottom-most row — is fully visible without scrolling. | `min-h-[100dvh]`, never `h-[100dvh]`, on any section whose content is a stack of more than three rows. A fixed height clips the last row on a short laptop. Then check the cause rather than the symptom: the hero carries at most four text elements — eyebrow or brand strip, headline of at most two lines, subtext of at most 20 words, one primary CTA and at most one secondary — with top padding no greater than `pt-24`. A fifth element is the usual reason this check fails, and the tagline, trust strip or pricing teaser that caused it belongs in its own section below. anti-slop §3.5. |
| 6 | **Every media box shows something deliberate** | No box is zero-height, no broken-image glyph, no stretched or squashed subject, and no empty gap where a well was specified. Each shows either the intended file or the named fallback block at the correct aspect ratio. | The well is `aspect-[…] overflow-hidden` with a fixed `object-fit`, so it holds its shape with any source or none. Where no file exists, render the flat token-coloured block with its asset ID as a label — never an arbitrary substitute, never nothing. |
| 7 | **Text over media stays readable** | Every headline and label sitting on a photo or video is legible at 1280px with the scrim as specified. | The scrim values are fixed in the spec. If text is still hard to read, change the image, not the scrim — a heavier scrim to rescue a bright photo flattens the design it was chosen for. |

Items 3 and 4 are the two that get skipped, and they are the two with the widest blast
radius after item 1, because they are the only ones a reader notices before reading a
single word.

---

## 4. Countable invariants — the half that works on a one-shot builder

A builder that cannot look at the page can still count strings in the files it just
wrote. Turn the spatial system into arithmetic and it becomes verifiable without eyes.

**Copy each string into the count list character-for-character from your own global
block.** The list below is a template, not a set of values — `‹container›`, `‹pad›` and the
section counts are placeholders you substitute as you write. A count keyed to a string that
differs from the one in the spec by a single utility returns zero matches on correct code,
which is worse than no check: it reports a bug that is not there and trains the builder to
ignore the block. This is the one place in the document where a near-miss value fails
loudly rather than quietly, so verify the two strings match before you ship the file.

State the counts explicitly, because the document already fixes every one of them:

```
Before you finish, search the code you have written and confirm each count. Every number
below is fixed by this document; a mismatch means a block was assembled by hand instead
of from the primitives.

- ‹the exact container string›     → appears in exactly ONE file, `src/components/ui/Container.tsx`.
                                     Any second occurrence is a bug, including a
                                     "just this once" inline copy.
- `<Container`                     → at least once per section: ‹n› on `/`, ‹n› on ‹route›, …
- ‹the exact section-pad string›   → exactly ONE file, `src/components/ui/Section.tsx`.
- `<Section`                       → wraps every top-level block on every page. A `<section>`
                                     or `<div>` holding a heading and not wrapped in one is a bug.
- `overflow-x`                     → exactly ONE occurrence, as `clip`, on `html`.
- `100vw`, `w-screen`, `calc(-50vw` → ZERO occurrences.
- `vw` inside any `gap-`, `p-`, `m-` or `space-` utility → ZERO occurrences, with one
                                     exception: a deliberate asymmetric inset such as
                                     `pl-[20vw]`, which SKILL.md's VARIANCE dial calls for
                                     above 4. Name that inset in the spec so the count reads
                                     as sanctioned rather than as the bug it resembles.
- standalone `h-screen`, `h-[100dvh]`, `h-[100vh]` → ZERO occurrences, with one exception
                                     named in this document: a section that genuinely must
                                     not scroll, such as a 404. Every other full-height
                                     section is `min-h-[100dvh]`, so a tall content stack
                                     cannot be clipped by the fold on a short laptop.
                                     **Count the standalone form only.** `h-[100dvh]` is a
                                     substring of the `min-h-[100dvh]` this same bullet
                                     requires, so a bare search matches every correct usage
                                     and the count can never pass. Match on a boundary —
                                     `(^|[\s"'])h-\[100dvh\]` — or count `min-h-[100dvh]`
                                     separately and subtract. Same for `h-screen` inside
                                     `min-h-screen`.
- ‹the container max-width token›   → exactly ONE occurrence, inside `Container.tsx`. A
                                     second occurrence at a call site is a hand-rolled
                                     container, and a hand-rolled one arrives without
                                     `mx-auto` and without the gutter.
- `mx-auto` and `px-5` in `Container.tsx` → BOTH present, on the same element as the
                                     max-width token. Verify the container as three separate
                                     fragments — `mx-auto`, the `max-w-[…]` token, `px-5` —
                                     not as one long literal. A long string invites a
                                     "close enough" match, and the fragment that goes missing
                                     is never the max-width; it is the centring and the
                                     padding. This is the single highest-yield count in the
                                     list, because its failure moves every element on
                                     every page.
- ‹the entrance and reveal count the  → at or above the MOTION floor for the band SKILL.md
  MOTION dial commits to›               Step 4 set: 4–7 means one hero entrance timeline plus
                                      one reveal group per below-fold section; 8–10 adds at
                                      least two scroll-linked transforms and one signature
                                      moment. **8 is the default for a marketing page**, so
                                      most documents owe the two scroll-linked transforms —
                                      count them by name (a scrub, a pin, a parallax pair)
                                      rather than trusting the number in the header. A
                                      document stating MOTION 8 and specifying two fades set
                                      a dial it did not spend, which is how a spec promises
                                      movement and ships a static page. The floor is
                                      a minimum, not a licence — anti-slop §4.8 still makes
                                      each instance name what it communicates, so nine copies
                                      of one fade does not satisfy it.
- `sticky top-0`                   → ZERO occurrences; every sticky element declares its
                                     offset against the nav height.
- `opacity-0` in a className without a GSAP or observer counterpart → ZERO occurrences.
- `aspect-[`                       → once per media well: ‹n› wells are specified, so ‹n›
                                     occurrences. Every one renders either its file or the
                                     named fallback block — a well with neither is a
                                     zero-height gap in the layout.
```

The counts above are structural. These are the taste counts, and they catch the decoration a
builder adds on its own initiative rather than a value it dropped. **Each one is keyed to a
string this document itself writes** — that is the only way a taste rule becomes countable.
A count phrased against an idea rather than a string ("no two sections share a layout family",
"one label per intent") reads like a check and is not one: the builder cannot search for a
judgement, so it reports a pass. Where a rule resists this, it belongs in the observable half
instead, and §5 is where three of them ended up.

```
- `—` and `–`                      → ZERO occurrences in any string the page renders:
                                     headings, labels, body, quotes, attribution, captions,
                                     alt text, placeholders. One exception, and state it in the
                                     prohibition line too, not only here: copy the user supplied
                                     is reproduced verbatim. Mark those strings in the spec so
                                     the builder can tell which ones they are.
- ‹the exact eyebrow class string› → at most ONE definition, in `src/components/ui/Eyebrow.tsx`
                                     (or one `const` in a single-file build). Zero if the page
                                     uses no eyebrow at all.
- `uppercase` co-occurring with    → ZERO outside the primitive definitions this document names.
  `tracking-` in one class            List the exempt files explicitly — `Eyebrow`, plus `Button`
  attribute, either order             or `Badge` if their labels are uppercase. Without this
                                     count a builder that never creates the primitive and
                                     hand-writes a label above every heading scores zero on the
                                     line above and passes. Without the exemption list it fails
                                     correct code, because uppercase micro-labels also appear
                                     outside eyebrows. Drop the count on an all-uppercase design.
- `<Eyebrow`                       → at most ceil(sectionCount / 3). ‹n› sections are
                                     specified, so at most ‹ceil(n/3)›; the hero's counts.
- ‹the exact primary CTA label›    → appears ‹n› times, once per placement named in this
                                     document. Then list the alternative wordings for the same
                                     action that this spec does *not* use, literally, each at
                                     ZERO. anti-slop §3.6 has the sets. "No synonyms" is not
                                     something a builder can search for.
- ‹the grid string of each layout  → at most the number of sections assigned that family in
  family›, e.g. `md:grid-cols-2`      this document. ‹family› is specified for ‹n› sections, so
                                     ‹n› occurrences. Two extra occurrences means a section was
                                     built from a neighbouring section instead of from its spec.
- ‹the pinned column class for     → exactly as written, including the mobile step. A 3-item
  each grid›, e.g.                    grid is specified `grid-cols-1 sm:grid-cols-3`, not
  `grid-cols-1 sm:grid-cols-3`        `grid-cols-2` with a hole. Pin the column count per grid
                                     and the empty-tile failure cannot be expressed.
- `aspect-[`                       → appears only on the wells this document assigns an image or
                                     a video to. List them. A card holding an icon and two lines
                                     of text has no ratio, and a ratio there sets a height the
                                     content cannot fill. prompt-anatomy §3.5.
- ‹the section pad string›         → never on two consecutive blocks of the same tone unless the
                                     second carries `pt-0`. Give the tone sequence in the spec
                                     and the check is mechanical. The join that always fails is
                                     the closing CTA followed by the footer, both raised, which
                                     stacks two pads into 256px of empty page. Inspect the footer
                                     join on a route whose pre-footer section is a *different*
                                     tone from the footer, not only the home page: a shared
                                     footer left at `pt-0` for the home page's same-tone CTA
                                     leaves a cramped footer under a large empty band on every
                                     other route. prompt-anatomy §3.5.
- `key={pathname}`, `key={location` → ZERO occurrences. Remounting the outlet to fade it makes
                                     every navigation start from a blank frame.
                                     site-blueprints §3.2.
- `<a href="/`                      → ZERO occurrences on a routed site: an internal path in a
                                     raw anchor is a full-reload that shows the old page then
                                     navigates. Internal destinations use `Link`/`NavLink`/
                                     `useNavigate`; `mailto:`, `tel:`, downloads and off-site
                                     URLs keep their anchors and do not match this string.
                                     site-blueprints §3.2.
```

Four things make this work where prose does not:

**A count is falsifiable.** "Use the container on every section" is an instruction a model
can believe it followed. "The string appears in exactly one file and `<Container` appears
at least seven times in `Home.tsx`" is either true or not.

**It forces the primitive to exist.** The most common failure is not misusing the
primitive — it is never creating it, and inlining approximate classes at each call site.
An occurrence count of exactly one, in a named file, cannot be satisfied by inlining.

**It catches the silent-discard bugs specifically.** Every entry above is a bug that
produces no error: no gutter, no rhythm, two scrollbars, a dead sticky bar, an invisible
block. Those are precisely the ones that survive a builder's own review.

**A count string must never be a substring of a string the same spec requires.** This is the
one way a count turns from a check into a defect, and it is invisible when you write it,
because the banned token and the mandated token read as different things to a human and are
the same characters to a search. `h-[100dvh]` at zero occurrences sits inside every
`min-h-[100dvh]` the spec demands; `h-screen` sits inside `min-h-screen`; `p-4` sits inside
`sm:p-4` and `pt-4`. The count then cannot pass on correct code, and a builder that trusts it
either reports a false failure or, worse, "fixes" correct code by deleting the thing the spec
required — so the check actively destroys the property it was written to protect. Before
shipping a count list, run each banned token against every mandated string in your own
document and check that neither contains the other. Where one does, either write the boundary
form — `(^|[\s"'])h-\[100dvh\]` — or invert the count and assert the mandated string's
occurrences instead. Prefer inverting: asserting `min-h-[100dvh]` appears ‹n› times is
unambiguous, and a builder can satisfy it without a regex. anti-slop §3.2 hits the same
hazard from the other side.

Derive the counts from the document as you write it. If you cannot state how many sections
a page has, the page is under-specified and the count is the cheapest place to discover it.

---

## 5. Conditional checks by feature

Add one item per feature the design actually has. Skip the rest — a checklist padded with
inapplicable items is skimmed, and skimming is what it exists to prevent.

| Present in the design | Item to add |
|---|---|
| Entrance or scroll animation | With `prefers-reduced-motion: reduce` set in the OS, nothing translates, scales or parallaxes; every section is fully visible on arrival; colour and opacity transitions of ~150ms remain. |
| A visitor-facing motion toggle | Flipping it off actually stops the movement — scroll past the parallax or pinned section and nothing moves — and every element it had been animating is visible at rest rather than missing. Reload the page: the choice survived. Set the OS preference and never touch the control: motion is already off. The common failure is a toggle that flips an attribute while every ScrollTrigger keeps running, so the page claims to be still and is not. motion-and-loading §7.1. |
| A `React.lazy` island — Spline, a split route, a chart panel | Force the failure rather than trusting the boundary exists: throw inside the lazy component, or point its import at a path that 404s. The rest of the page still renders, and the slot shows the static visual named in its spec — the poster, the gradient, the panel's own error state. A blank page means the boundary is missing or sits at the root, and a bare "Something went wrong" means the fallback was written as an apology instead of as the design. `Suspense` alone does not catch this; only an error boundary does. motion-and-loading §8. |
| A marquee or ticker | Each one tiles with no visible gap at 1920px, and never drifts left and snaps back. Two marquees of different content length run at visibly different speeds. |
| A primitive used in more than one colourway | Every `<Button>`, badge, pill and eyebrow shows a legible label in every colourway it appears in, at 1280px, and no button label wraps to a second line. A blank or same-on-same rectangle means a colour was passed through `className` instead of a prop; a wrapped label means the copy is too long for a primary CTA — three words maximum — or a `max-w` was put on a button. |
| A form | Submitting empty moves focus to the first invalid field and shows the inline message; the success state replaces the form in place without the card changing height. At 1280px the inputs, placeholder text, labels, helper text, focus rings and error text are all legible against the section background — a light placeholder on near-white, and a label greyed until it disappears, are the two that recur. With a screen reader running, the error is announced when it appears and is reachable from the field it belongs to — `aria-invalid` plus `aria-describedby` on the input, `role="alert"` on the message — and the success block that replaces the form is announced rather than silently swapped in (`role="status"`, `aria-live="polite"`). A form whose only report of failure is a red outline reports nothing to the person who cannot see it. effects-and-type §2.20. |
| Sourced or generated photography | Every image matches the copy beside it, and no frame contains third-party branding — no logo, flag, mission patch, provider name on a hull, or lettering on a garment. |
| A hero video | At 375px the page requests no `.mp4` and no `.webm` — confirm in the network panel — and shows the poster still instead. |
| A nav | At 1024px the nav renders on a single row and is at most 80px tall — a second row means condensing labels, dropping secondary items, or collapsing to a menu at a wider breakpoint. If it is fixed or sticky, it and every sticky bar under it stick without overlapping each other, and every page without a full-bleed hero clears it without adding its own padding rule. |
| Product UI with data | Each specified state — loading, empty, first-run, error, filtered-empty — can be reached, and none of them changes the height of the surrounding layout or shows an empty container with no message. |
| Keyboard-reachable UI | From the top of the page: the skip link appears on first Tab, every nav and dropdown item is reachable, the mobile sheet traps focus and `Escape` closes it, and every focused element shows the specified outline. |
| Italic display type | At 1280px every italic word containing `y g j p q` shows its full descender. `leading-[1.1]` minimum on the heading plus `pb-1` on the wrapper; house display leading of `0.9` or tighter clips it silently. |
| Six or more sections | No layout family appears more than twice, and never three times in a row. Scrolling top to bottom at 1280px, no two adjacent sections read as the same block with different words in it. Assign a family per section in the spec first; a third use of one means it became the default rather than a choice. |
| Any multi-cell grid | At 1280px no cell is empty and no final tile is padding, and at least two cells carry real visual variation rather than text on the page background. The column class is pinned per grid in the spec, so a 3-item grid is `grid-cols-1 sm:grid-cols-3` and cannot leave a hole. |
| Any scroll reveal or entrance | Reloaded at 1280px and scrolled to the bottom then back up, every revealed block is visible and none replays. A reveal that re-fires reads as a glitch, and a block that stays invisible means the animation was the only thing setting its resting state. In the dev preview specifically — Lovable, AI Studio, or any React 18 Strict Mode build — each section plays its entrance exactly once on first scroll, not twice; a section that loads, resets and loads again means the reveal observer has no `return () => observer.disconnect()` and is running doubled by the development double-mount, and because one reusable wrapper usually drives every section it shows on all of them at once. motion-and-loading §3. |
| A pinned or scrub-linked section | Verify it in a live browser, scrolling slowly through the pinned range. **A screenshot, a PDF export or a full-page capture cannot verify this and will look broken** — the pin spacer renders as tall empty bands, and every stage freezes at whatever scrub position the capture happened to pass it at, so cards come out dim, offset and part-scaled, and a mid-sequence stage may not appear at all. Those are the specified states, not defects, and reading them as breakage is the predictable mistake. The one thing a capture does tell you is total scroll cost: if the pinned range spends much more than a viewport height per stage, the sequence is too long for what it reveals. motion-and-loading §4. |
| Any hover that moves an element | At 375px on a touch device, tapping a card or tile leaves nothing enlarged or displaced after the finger lifts. Transform hovers are wrapped in `@media (hover: hover) and (pointer: fine)`; colour and shadow hovers need no wrapper. |
| More than one route | Clicking a nav link shows the arriving page's first viewport with its content already visible, in a single frame — no blank body, no spinner, and no flash at the previous scroll position. Then click straight back; the return is equally immediate. Anything staged here comes from a keyed outlet, a split route, or an entrance animation waiting on an observer. |
| A subject that photographs | At 1280px, no more than one section consists of cards whose only visual content is an icon, and it is not the section directly above a gallery of the product. A food, travel, fashion or interiors page that explains itself with pictograms while holding twelve photographs further down has the medium backwards. |

The seven rows above come from [anti-slop.md](anti-slop.md) §3 and §7,
[motion-and-loading.md](motion-and-loading.md) §0, §3 and §7, and
[site-blueprints.md](site-blueprints.md) §3.2. Four other rules from those sections were folded
into existing items rather than added as new ones, because they fire on every page and §2 sizes
this block by formula — an item that is never conditional belongs inside another item, not beside
it. Button-label contrast and CTA wrap went into the colourway row, form contrast into the form
row, the nav single-line and height cap into the nav row, and the hero's four-text-element cap
into §3 item 5, whose fold failure it usually causes.

---

## 6. How to phrase an item

**Observable beats re-readable.** *"The container padding is applied"* can be satisfied by
re-reading the code that already omits it. *"At 1280px no heading starts closer to the left
edge than the container's stated padding at that width"* cannot. Resolve the breakpoint
yourself and write the number in — at 1280px a `px-5 sm:px-8 md:px-12 lg:px-16` ladder is
64px, not 20px.

**One width per visual item.** Two widths in one item gets checked at one of them.

**Name the remedy in the same breath.** *"…if it fails, the section is full width and the
container goes inside it"* — the reason and the fix, the same habit as the rest of the
document.

**No aesthetic language.** Drop *balanced*, *polished*, *clean*, *premium*, *feels right*.
A builder rates its own output favourably on all five. Keep only claims that a screenshot
or a string search settles.

**Close on the fidelity line, not on encouragement.** *"Values are asserted, not proposed:
reproduce the hex codes, class strings, easing curves, delays, aspect ratios and copy
verbatim."*

---

## 7. What this is not

This block is an acceptance checklist. It is not a test suite, and the document should not
grow one — no Vitest, no Playwright, no Testing Library, no test file in the tree. That is
outside what this style specifies, and a builder asked for tests will spend its budget
writing them instead of building the page.

It also does not close the loop by itself. A one-shot builder cannot fix what it finds
after it has stopped generating; the counts in §4 only help while it is still writing. The
loop that actually raises quality is external: build, screenshot at 375 / 768 / 1280 /
1920, audit against this block, patch, repeat. That belongs to whatever tool can drive a
browser, not to the prompt document — but the block is what gives that loop something
unambiguous to audit against, which is why it is worth writing well even though it cannot
enforce itself.

Say this to the user in the chat reply, not in the file: on a scaffolding builder the
checklist mostly self-enforces, and on a one-shot generator they should expect to paste
the failures back in once. One round of *"items 3 and 4 fail — every section is missing
the container and the padding string, fix and re-render"* recovers a build that otherwise
looks like the spec was ignored.
