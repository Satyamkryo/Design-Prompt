# Anti-slop — the tells that make a finished page read as machine-made

**Authored — not in corpus.** These rules come from repeated observation of what AI builders
produce when left unconstrained, not from the 88 prompt files. The corpus is a set of prompts
that produced designs worth keeping, so it cannot tell you what a builder adds *on its own
initiative* — no corpus file was ever built without one. That is the gap this file fills. Label
it as authored if you ever quote it as house style, the same as site-blueprints §0 and §3–5.

A spec can pin every value and still come back looking generated. prompt-anatomy §3.4 covers
one way that happens — the value is silently discarded. This file covers the other way: every
value lands, and the builder *adds a decoration layer on top* to make the page look designed.
Eyebrows above every heading, `·` between every metadata pair, a `Scroll` cue under the hero,
`001 / CAPABILITIES` over the feature grid, a weather strip in the nav. None of it was asked
for, none of it is a bug, and together it is the single most reliable signature of AI output.

## Contents

- [1. Two kinds of prohibition](#1-two-kinds-of-prohibition)
- [2. Routing — where each rule has to end up](#2-routing--where-each-rule-has-to-end-up)
- [3. The tells with thresholds](#3-the-tells-with-thresholds)
- [4. The decoration tells — prohibition lines](#4-the-decoration-tells--prohibition-lines)
- [5. Copy tells](#5-copy-tells)
- [6. The three consistency locks](#6-the-three-consistency-locks)
- [7. The observable tells — checked at a width](#7-the-observable-tells--checked-at-a-width)
- [8. Where this file disagrees with the corpus](#8-where-this-file-disagrees-with-the-corpus)
- [9. Anti-slop rules considered and rejected](#9-anti-slop-rules-considered-and-rejected)

---

## 1. Two kinds of prohibition

prompt-anatomy §4.2 already carries a prohibition list, and it is a different list. Keep both,
and know which you are reaching for.

| | prompt-anatomy §4.2 | This file |
|---|---|---|
| **Source** | Lines the 88 corpus prompts literally wrote | LLM output observed across repeated production builds |
| **Removes** | A **default** the builder would reach for | A **flourish** the builder adds to look designed |
| **Example** | `No purple, no Inter/Roboto, no cards` | No eyebrow above every heading, no `Scroll` cue, no `01 / INDEX` |
| **Failure it prevents** | The page looks like the wrong design | The page looks like nobody chose it |

The second failure is the harder one to diagnose, because nothing is broken. Every hex code is
right, the layout matches, and the page still reads as generated — which is the complaint in
SKILL.md's failure table as *"the design is competent, on-brief, and says nothing."* The
differentiator question in SKILL.md Step 2 fixes the copy half of that. This file fixes the
decoration half.

**Two of these rules sit outside what the corpus attests, deliberately.** prompt-anatomy §6
records that no corpus file discusses contrast ratios or WCAG, and that several of its designs
are deliberately contrast-hostile. §7 below adds contrast thresholds anyway, and the precedent is
already in the skill: SKILL.md's quality floor carries **Contrast over media** as one of its
bullets, and self-verification §5 carries a keyboard-reachability item — both on the stated
grounds that the corpus omits them and each is cheap. This is an addition beyond the boundary,
not a contradiction of it. But do not cite these thresholds as house style, and where a design is
deliberately contrast-hostile as a decision the user made, the decision wins and you say so in
the chat reply.

**Do not paste this file into a prompt document.** It is a menu. Pick the lines that apply to
the design you are specifying, phrase them in the document's own voice, and drop the rest — a
prohibition list that bans things the design was never going to do teaches the builder that
the list is boilerplate. Ten sharp lines beat forty inherited ones.

---

## 2. Routing — where each rule has to end up

This is the whole point of the file. A taste rule is easy to state and easy to leave inert: most
of them are written for someone who is about to write the code themselves, where "do not do X" is
enough. This skill writes a document and hands it to a builder it will never speak to again. A
rule that stays in your head changes nothing.

Every rule below is tagged with one of three destinations:

| Tag | Destination | Why there |
|---|---|---|
| **[decide]** | A choice you make while writing the spec | The tell is avoided by specifying something better, not by banning something. A prohibition here would be noise. |
| **[prohibit]** | A line in the document's `## Do not` block | The builder's default is the tell. Only an explicit negative removes it — see prompt-anatomy §4.1 on why positives do not. |
| **[count]** or **[observe]** | A numbered item in `## Done means` | The tell has a threshold, so it is checkable. Counts work on a one-shot builder, observations need a render loop. self-verification §1. |

A rule can carry two tags. The strongest form of any frequency rule is **[prohibit]** for the
instruction plus **[count]** for the threshold, because the prohibition tells the builder what
to do and the count is the only thing that catches it having done otherwise.

---

## 3. The tells with thresholds

These are the highest-value imports, because each one converts a taste judgement into
arithmetic that a builder with no eyes can run against its own output. Add them to the count
list in the closing block — self-verification §4 — using its existing format.

### 3.1 Em-dash: zero  **[prohibit] [count]**

The em-dash is the most reliable single-character signature of LLM text, and it survives every
other constraint because it reads as good typography.

**Scope this precisely or it does damage.** The ban is on **strings the built page renders** —
headlines, subheads, eyebrows, button labels, body copy, quotes, attribution, captions, alt
text, nav items, footer text, placeholder text. It is *not* a rule about this skill's own
prose, and it is *not* a rule about the prompt document's prose. Both of those are written for
a human and an agent to read, both use em-dashes throughout, and both should keep doing so.
Only the page copy is in scope.

Replacements, in order of preference: two sentences with a full stop, a comma, a colon,
parentheses, a line break. En-dash (`–`) is banned in the same breath when used as a
separator; date and number ranges take a plain hyphen (`2018-2026`, `£40-80k`).

**One exception, and it is not optional.** site-blueprints §2 item 2 requires copy to be quoted
verbatim, *"with punctuation, emoji and typos preserved,"* and SKILL.md forbids rewriting a
user's words. So the ban applies to copy **you** write. Copy the user supplied, and copy being
preserved through a redesign, is reproduced as given, em-dash included. If their em-dash bothers
you, say so in the chat reply and let them decide; do not silently edit their sentence. State
the exception in the document too, otherwise a builder handed both rules resolves the conflict
by guessing.

```
- `—` and `–`  → ZERO occurrences in any string the page renders. This house style ships no
                 code comments at all (prompt-anatomy §6), so every occurrence is visible text.
                 Exception: copy the user supplied, reproduced verbatim.
```

State it in the document as two lines, not one, because the exception has to travel with the
rule: `No em-dashes or en-dashes in any copy written for this page. Use a full stop, a comma, or
a plain hyphen.` then `Strings marked VERBATIM below are the client's own words and are
reproduced exactly, punctuation included.` A builder given only the ban will strip an em-dash
out of a quoted sentence the user wrote, and a builder given only the exception will read the ban
as advisory. **Mark the verbatim strings** — the builder cannot otherwise tell which copy came
from the user, because site-blueprints §2 item 2 has every string quoted the same way.

### 3.2 Eyebrow ceiling  **[prohibit] [count]**

An eyebrow is the small uppercase wide-tracked label above a section headline. effects-and-type
§4.5 rule 3 documents how to style one, and calls the convention near-universal — that is about
the *styling* of one label and it stands. This is a cap on *how many*, and the two compose: a
well-styled label, used sparingly.

Every AI-built page puts an eyebrow above every section heading, which produces an identical
vertical rhythm on pages that otherwise share nothing. Cap it:

- **At most one eyebrow per three sections.** The hero's counts as one. Nine sections allow
  three.
- If a section has one, the next two do not.
- The replacement is nothing. The headline carries it, and a section's position on the page
  already says what it is.

**Counting this needs two counts, not one**, and both obvious single-count approaches fail.

Counting the substring `uppercase tracking` is brittle in exactly the way self-verification §4
warns about: this house style writes micro-labels both ways round (`text-[11px] uppercase
tracking-[0.2em]` but also `text-xs tracking-[0.3em] uppercase`, effects-and-type §4.5 rule 3),
so the count returns zero on correct code. Defining an `<Eyebrow>` primitive and capping its
occurrences instead fails worse and more quietly: a builder that never creates the primitive and
hand-writes a label above every heading scores zero occurrences and **passes**. A false pass on a
check whose entire job is catching silent failure is worse than the false fail it replaced.

So do both, and make the primitive mandatory in the document the way `<Container>` and
`<Section>` already are (prompt-anatomy §3.4):

```
- ‹the exact eyebrow class string› → at most ONE definition, in `Eyebrow.tsx` or as one `const`
                                     in a single-file build. Zero if the page uses no eyebrow.
- `uppercase` co-occurring with    → ZERO outside the primitive definitions this document names.
  `tracking-` in one class            List the exempt files: `Eyebrow`, plus `Button` or `Badge`
  attribute, either order             if their labels are uppercase. The exemption list is what
                                     keeps this from becoming a false fail — effects-and-type
                                     §4.5 rules 3 and 6 specify uppercase micro-labels that are
                                     not eyebrows, and some designs set uppercase globally.
                                     **Drop this count entirely** on a design that specifies
                                     all-uppercase type; there it measures nothing.
- `<Eyebrow`                       → at most ceil(sectionCount / 3). ‹n› sections, so at most
                                     ‹ceil(n/3)›. The hero's counts.
```

The primitive also gives the eyebrow one styling definition instead of one per section, which is
the same argument prompt-anatomy §3.4 makes for the container and the section padding.

### 3.3 Layout-family repetition  **[prohibit] [observe]**

Once a section uses a layout family — three-up cards, split text/image, full-width quote,
bento, marquee, stacked centre — reusing it is a decision, not a default. "Selected work" must
not be built like "What we do."

**One threshold, because the three obvious ones do not compose.** It is tempting to state this as
"a family appears at most once", plus "eight sections use at least four families", plus "at most
two consecutive split-text/image sections" — but the first makes the other two unreachable, since
a family that never repeats cannot appear twice consecutively and eight non-repeating sections
already yield eight families. Write one threshold instead:

> **No layout family appears more than twice on a page, and never three times in a row.**

For eight sections that produces at least four distinct families on its own, so the second rule
falls out rather than needing to be stated. It permits the zigzag — two alternating split
text/image rows are fine and the third is the failure — and it permits the one marquee pairing
this house style actually ships, a body marquee plus the footer wordmark reuse from
site-blueprints §1.12, which a cap of one would have forbidden. §8.6 has that argument in full.

**The three-up equal card row deserves separate mention**, because it is the most recognisable AI
layout there is: three identical cards, equal width, one icon each, same treatment. It is also
corpus-attested — site-blueprints lists a 3-column feature grid as an Essential block for several
archetypes — so it is not banned, and this is a frequency rule rather than a prohibition.
prompt-anatomy §4.2 carries `No cards, no purple, no Inter/Roboto` and `no cards, no pills, no
glow, no purple` as corpus prohibition lines, and SKILL.md's Step 6 example adds `no card grids`;
that is what those lines are reacting to. Use the grid when the archetype calls for it, then
differentiate the cells — unequal spans, one cell carrying an image, or the visual variation
§3.7 requires. Three identical cards is the version that reads as filler.

This composes with site-blueprints §1.12, which already forbids two heavy video sections
back-to-back — same instinct, applied to one specific pair. Write the family beside each
section in your working list, next to the narrative beat from §0.3. A family used a third time
is the same signal as two sections sharing a beat: one of them is decoration.

**This is an observation, not a count**, and it goes in the observable half of the closing
block — "no two sections read as the same block with different words in it" at 1280px. A count
phrased as *"‹n› sections, ‹m› distinct families, m ≥ 4"* looks mechanical and is not: the
builder cannot grep for a family, so it reports a pass. The one genuinely countable piece is the
grid string, because the document writes it:

```
- ‹the grid string of each family›, e.g. `md:grid-cols-2`
                       → exactly the number of sections this document assigns that family.
                         ‹family› is specified for ‹n› sections, so ‹n› occurrences. More
                         means a section was built from its neighbour rather than from its
                         own spec.
```

### 3.4 Marquees: two is the ceiling  **[decide] [observe]**

A tempting version of this rule caps marquees at one per page and calls a second lazy filler.
**That cap is wrong for this skill, and §8.6 records why** — five places here assume two or more,
including a self-verification item that checks two marquees of different content length run at
different speeds, and site-blueprints §1.12's note that the footer frequently reuses hero media
as a wordmark marquee.

What survives is the reason rather than the number: **each marquee has to do a different job.** A
logo strip at position 2 and a wordmark marquee in the footer are two jobs. Two content marquees
in the same page body are one job done twice, and the second is filler. Three is filler
regardless. §3.3's family rule already catches most of this — a marquee is a layout family, so a
second one in the body is a repeated family — which is the better place to enforce it, because it
needs no separate count.

### 3.5 Hero text elements: at most four  **[decide] [prohibit]**

The hero is one moment, not a summary of the page. Allowed, four maximum:

1. An eyebrow **or** a brand strip — zero or one, never both
2. Headline, at most two lines
3. Subtext, at most 20 words and at most four lines
4. CTAs — one primary, at most one secondary

Banned inside the hero, all of which move to their own section directly below: a tiny tagline
under the CTAs (`Works with GitHub, GitLab and self-hosted Git`), a trust micro-strip (`Used by
engineering teams at…`), a pricing teaser, a feature bullet list, an avatar row, a logo wall.

This is the content-side companion to self-verification §3 item 5, which checks that the hero
*fits* at 1280×800. A hero that fails the fold check almost always fails it because of a fifth
text element, so fixing the count usually fixes the geometry. Two related caps:

- **Hero top padding maxes out at `pt-24` on desktop.** More than that and the content floats
  halfway down the viewport, which reads as a layout bug rather than as space. If the hero
  needs more air, increase the type scale or the asset size.
- **Plan type scale and asset size together.** `text-6xl md:text-7xl` only when the headline is
  three to five words. A longer headline starts at `text-4xl md:text-5xl lg:text-6xl`. A
  four-line hero headline is a font-size error, never a copy-length error.

### 3.6 One label per intent  **[decide] [count]**

Two CTAs with the same intent and different words is a tell and a usability failure at once.
`Get in touch` + `Let's talk` + `Start a project` + `Reach out` are one intent and must be one
string, used identically in the nav, the hero and the footer. Same for `Try free` / `Get
started` / `Sign up free`, and `View work` / `See selected work` / `Browse projects`.

This is the string-level half of the primary action from SKILL.md Step 2, question 2. That
question fixes *which* action is primary; this fixes the *words*, and without it a document
that correctly names one primary action still ships four labels for it.

```
- ‹the exact primary CTA label› → appears ‹n› times, once per placement this document names.
- ‹`Get in touch`› ‹`Let's talk`› ‹`Start a project`› ‹`Reach out`›
                                → ZERO. List the alternatives you rejected, literally. "No
                                  other wording for the same intent" is not something a
                                  builder can search for, so it will report a pass.
```

### 3.7 Grid cells equal the content count  **[decide] [count] [observe]**

A bento or feature grid has exactly as many cells as there are things to put in them. Three
items is a 1+2 or 2+1 or asymmetric trio, not a 2×2 with a blank. An empty cell in the middle
or a padded final tile means the grid shape was chosen before the content was counted.

Also: **at least two cells in any multi-cell grid carry real visual variation** — an image, a
brand-appropriate gradient, a pattern, a tinted panel. A grid of six text-only cards in the page
background colour reads as filler even when the type inside it is good.

Counting "cells equal items" does not work: any `.map()` over the content satisfies it while
leaving the hole intact, because the hole is a consequence of the column count, not the cell
count. Pin the column count instead, per grid, and the failure becomes unexpressible:

```
- ‹the pinned column class per grid›, e.g. `grid-cols-1 sm:grid-cols-3`
                       → exactly as written in this document, including the mobile step. A
                         3-item grid is specified `grid-cols-1 sm:grid-cols-3`, never
                         `grid-cols-2` with a trailing gap.
```

The visual-variation half stays observable: at 1280px, at least two cells are not text on the
page background. A tinted panel satisfies that on a dark page — which is worth knowing,
because it is also the loophole: four icon cards on a raised tone technically pass while
showing the visitor nothing. §3.8 closes it.

### 3.8 Icons where the product should be  **[decide] [observe]**

The default shape for any "here is what we offer" section is a row of cards, each with a small
icon, a two-word title and one line of copy. It is the single most-produced section on the web,
it is what a builder reaches for when the spec says *"a feature grid"*, and on a lot of briefs
it is correct: a capability, a guarantee, a process step and a policy are all abstract, and an
icon is a reasonable stand-in for a thing that has no appearance.

It is wrong whenever the subject has an appearance. If the brief is food, hospitality, travel,
fashion, interiors, fitness, beauty, automotive, or any physical product, the visitor came to
look at the thing, and a section that explains it with a 20px pictogram has spent a full
viewport not showing it. The failure is largest where the document has already commissioned the
photography: a menu grid of twelve dishes further down the page, and above it a "what's cooking"
section illustrated with a flame outline and a truck.

**Decide it from the assets table.** If that table contains six or more photographs of the
product itself, then the product gets shown in the first section that describes it — as a
half-and-half split with one strong image, a three-up of real photographs with the copy
underneath, or an overlap composition. At most one section per page may explain a photogenic
product with icons instead of showing it, and it is not the section directly above the gallery.

Icons keep two jobs on such a page and both are small: inline inside a line of text, and as
20px marks in a trust band or a spec row. Neither is a card.

Observable at 1280px: on a page whose subject photographs, no more than one section consists of
cards whose only visual content is an icon.

---

## 4. The decoration tells — prohibition lines

§4.1 to §4.6 are all **[prohibit]**: they have no threshold, so they belong in the `## Do not`
block and nowhere else. Take the ones that apply to the design in front of you. §4.7 and §4.8
are tagged individually because they are not prohibitions.

### 4.1 Numbering, labels and micro-meta

- **No section-number eyebrows.** `00 / INDEX`, `001 · Capabilities`, `06 · how it works`,
  `Index of Work, 2018-2026`. An eyebrow names a topic in plain language or does not exist.
- **No `01 / 4` pagination** on images, bento tiles or carousel slides the visitor can count.
- **No version labels in the hero.** `V0.6`, `BETA`, `EARLY ACCESS`, `INVITE-ONLY PREVIEW`.
  Legitimate only when the brief is specifically about launch status.
- **No `Brand · No. 01` sub-eyebrows** under the hero headline.
- **No micro-meta sentence under a section heading.** *"Each of these is a feature we ship
  today, not a roadmap promise."* Eyebrow, headline, body is the whole pattern.
- **No generic step labels.** `Stage 1 / Stage 2`, `Phase 01 / Phase 02`, `Pass One / Pass
  Two`. The step's content is its label: `Install`, `Configure`, `Ship`.

### 4.2 Separators and dots

- **The middle dot is rationed to one per line.** `·` is not the default separator. Four of
  them in a metadata strip (`foo · bar · baz · qux`) is a tell; use line breaks, a hairline, or
  columns. **Exception: a marquee separator.** asset-playbook §8 item 13 and effects-and-type
  §2.9 both require a separator trailing every item in a marquee track, because the wrap has to
  keep it — that is structural, not decoration, and it is exempt.
- **Zero decorative status dots.** A coloured dot before every nav item, list row or badge.
  Allowed only when it carries real semantic state — live availability, server status — and
  then once per section at most.

### 4.3 Locale, time and scroll cues

- **No locale, city, clock or weather strip.** `Lisbon 14:23 · 18°C` in the nav, `Lisbon,
  working with founders` in the hero. Allowed only for a genuinely timezone-distributed studio,
  a travel brand, or a real physical venue. A contact address in the footer is not this.
- **No scroll cues.** `Scroll`, `↓ scroll`, `Scroll to explore`, animated mouse-wheel glyphs.
  A visitor who has not scrolled yet is looking at the hero and knows what scrolling is.
- **No decoration text strip at the bottom of the hero.** `BRAND. MOTION. SPATIAL.`, `TYPE /
  FORM / MOTION`, `ESTD. 2018 · LISBON`. Legitimate only when the strip carries real navigable
  links or real status.

### 4.4 Labels on and under images

- **No pills or tags overlaid on photographs.** `Brand · 02`, `PLATE · BRAND`, `Field notes`.
  Either let the image carry itself or put a caption below it, outside the frame.
- **No decorative photo credits.** `Field study no. 12 · Ines Caetano`, `Frame XII · 35mm`
  under a sourced or generated image. A credit is for a real photographer of a real photo with
  permission. Otherwise use a one-line functional caption or none.
- **No poetic section labels** on quote, journal or sidebar blocks: `From the field`, `Field
  notes`, `Currently on the bench`, `On our desks`. Use `Testimonials`, `Latest writing`, or no
  label.
- **Logo wall is logos only.** No industry label under each mark — not `Stripe` + `payments`,
  not `Vercel` + `hosting`. The mark is the credibility; the label adds nothing the visitor
  does not already know. Brand name as `alt` text, optionally a link, nothing else.

### 4.5 Fake fixtures

- **No version footers on a marketing page.** `v1.4.2`, `Build 0048`, `last sync 4s ago ·
  main`. These are devtool furniture, not landing-page content.
- **No live-scarcity counters as decoration.** `Reservation 412 of 800`, `2 slots left`, unless
  the brief is a real limited run with real numbers.
- **No fake version stamps inside a product preview.** If the design shows a UI, the UI does
  not need `v0.6.2-rc.1` in its corner to look real. It needs to look like the product.

### 4.6 Lines, tracks and rotated type

- **No crosshair or hairline grid lines as decoration.** Lines that organise real content are
  structure; lines drawn to make the page feel designed are the tell. effects-and-type §2.21
  gives the corpus's structural-line recipes — those are the legitimate use, and the test is
  whether removing the line changes what the visitor can parse.
- **No `border-t` and `border-b` on every row of a long list.** Pick one edge and use it
  sparsely. See §5's note on long lists for what to build instead.
- **No progress or scoring bars with a filled background track** as a comparison visual on a
  marketing page. A number plus a small glyph, or a bar with no track.
- **No vertical rotated text.** `INDEX OF WORK` turned 90°. Agency-portfolio cliché unless the
  brief is explicitly experimental and the rotation carries the composition.
- **No `<br>`-split-and-italicised headline** as a default flourish (`for thirty<br>*years.*`).
  A headline reads naturally first. See §8.3 for how this interacts with the corpus's
  serif-accent-word move, which is a different thing and is not banned.

### 4.7 Section headers  **[prohibit]**

- **No split header.** A big left headline with a small explainer paragraph in the right column
  — headline at `col-span-7`, body floating at `col-span-5` — is banned as a default. A section
  has one focused message. If it genuinely needs a headline and an explainer, stack them:
  headline, then body at `max-w-[65ch]` below it. Reach for the split only when the right column
  carries a visual or an interactive element rather than filler prose.
- **No floating corner paragraph.** The same pattern's worse form: a giant left-aligned headline
  with a small paragraph parked in the section's top-right corner, aligned to nothing else on the
  page. That misalignment is the tell. Put the text under the headline, or build a real two-column
  header where both columns share a baseline.

### 4.8 Motion nobody asked for  **[decide]**

Motion is not exempt from having a reason. Before specifying an animation, answer in one sentence
what it communicates. The valid answers are hierarchy (pulling attention to the right thing),
sequence (revealing content in an order that matches the argument), feedback (acknowledging an
action), and state change (showing something became different). "It looked good" is not one, and
a scroll trigger added because the stack supports scroll triggers is the same reflex as an eyebrow
added because the section has a heading.

This is the qualitative half of the MOTION dial in SKILL.md Step 4. The dial says how much; this
says each instance still has to earn its place. A page at MOTION 8 with nine unmotivated reveals
is worse than the same page at MOTION 4 with three that mean something, because the reveals become
the thing the visitor notices instead of the content.

---

## 5. Copy tells

The differentiator question in SKILL.md Step 2 makes the copy *true and specific*. These rules
make it not sound machine-written. All **[decide]**, since copy is written in the document
rather than delegated — a prohibition here would be a note to yourself in the builder's file.

- **Invented brand names must sound real.** `Acme`, `Nexus`, `SmartFlow`, `Cloudly`, `Zenith`
  are placeholder-grade. When you are naming something the user did not name, pick a name with
  the texture of a real company in that category, and say in the chat reply that you invented
  it.
- **No `Jane Doe` / `John Doe` / `Sarah Chen` testimonial names.** Use specific,
  locale-appropriate names, and pair each with a role and company, never a bare first name.
- **No filler verbs.** `Elevate`, `Seamless`, `Unleash`, `Revolutionise`, `Next-gen`,
  `Supercharge`, `Empower`. Concrete verbs describing what the product does.
- **No fake-perfect numbers, and no fake-precise ones either.** `99.99%`, `50%`, `1,234,567`
  read as invented; so do `92%`, `4.1×`, `5.8mm`, `13.4 lb` when the brand never claimed them.
  A number either comes from something the user supplied, or it is a marked placeholder, or it
  does not appear. This is the same rule as SKILL.md's ban on inventing facts, applied to the
  decorative use of digits.
- **One copy register per page.** Technical mono (`47 tasks · 0.6 ctx-switches/day`), editorial
  prose and marketing punch do not mix in one composition unless the brand voice genuinely does
  that.
- **Read every visible string back before you ship.** Headlines, subheads, eyebrows, button
  labels, body, captions, `alt` text, empty-state text, error messages. Cut anything that is
  grammatically broken, has an unclear referent, or is trying to sound thoughtful — forced
  metaphors, mock-humble craftsman phrasing, cute wordplay that does not survive a second read.
  Plain and boring beats clever and wrong. This is the one item on this list that catches
  problems no rule anticipated, and it costs one pass.
- **Quotes are at most three lines** of body text, and testimonial attribution is name plus
  role plus optional company. Cut the source quote to fit rather than shrinking the type.
  Quote marks and apostrophes are typographic (`"` `"` `'`) or absent entirely, never straight
  ASCII — the straight pair is the cheapest typographic tell on a page that otherwise specifies
  tracking to three decimal places. **Fix this by typing the right character into the copy
  string in the spec**, not by adding a rule. Every string is quoted verbatim (site-blueprints §2
  item 2), so whatever you write is what ships. Do not try to make it a count: `'` and `"` occur
  in every string literal in the file, so a zero-count fails correct code everywhere.
- **No coy social-proof headers.** `Quietly trusted by`, `Quietly in use at`, `Loved by teams
  at`. Use `Trusted by`, `Used at`, `Customers include`, or drop the heading and let the logo
  row carry it.
- **Long lists need a different component, not a longer list.** Over five items, a `<ul>` with
  `divide-y` rows is the lazy default and a ten-row spec table with a hairline under every row
  is the worst case. Reach for: two-column grouped split, card grid with a value per card,
  tabs or an accordion if the items are categorisable, horizontal scroll-snap pills, a marquee
  for breadth that needs no individual attention, or three or four featured items with the rest
  behind a disclosure.

---

## 6. The three consistency locks

All **[decide]**, all cheap, all **[observe]**-able. design-prompt already commits to one
dominant material idea (effects-and-type §1) and one token block. These three say the
commitment holds all the way down the page, which is where it usually breaks — the token block
is written once and section seven then hand-writes something adjacent to it.

| Lock | Rule | The failure it catches |
|---|---|---|
| **Theme** | One theme for the whole page. If the page is dark, every section is dark. | A warm-paper section between two `bg-zinc-950` sections. The visitor feels they changed website mid-scroll. Section-level tints inside one family (`bg-zinc-950` next to `bg-zinc-900`) are fine. |
| **Accent** | One accent colour, used identically everywhere. | A warm-grey page with a blue CTA in section 7, a rose page with a teal badge in the footer. |
| **Shape** | One corner-radius system. | Pill buttons in a sharp-cornered layout. Mixed radii are allowed only with a stated rule — `buttons pill, cards 16px, inputs 8px` — followed everywhere. |

The token starter in effects-and-type §5 is where all three get declared (`--accent`,
`--radius`, `--radius-card`, `--radius-pill`). The lock is the instruction that nothing
downstream re-decides them, which is the same argument SKILL.md's failure table makes about a
token declared and then never used.

One theme deliberate exception: a full theme switch as a composition device, once per page,
with a real transition. Random alternation is not that.

---

## 7. The observable tells — checked at a width

All **[observe]**. Add to `## Done means` as items with a named width, per self-verification §6.
Each of these is a real failure that a code review passes and a screenshot catches.

| Check | Threshold | Remedy to state inline |
|---|---|---|
| **Button label contrast** | Every CTA label is legible against its own background at 1280px, WCAG AA — 4.5:1 normally, and 3:1 only for genuinely large text, which means 24px and above, or 18.66px and above if bold. A 16px button label does not get the relaxed threshold. | White label on a white button, a ghost button on a photograph with no scrim or stroke. Give the primitive a `tone` prop that sets background and label together, per prompt-anatomy §3.4 — this failure is that section's blank-rectangle bug in a different costume. |
| **CTA label fits one line** | No button label wraps at 1280px. | Shorten to three words maximum for a primary CTA, or widen the button. Do not put a `max-w` on a CTA. |
| **Form contrast** | Inputs, placeholders, labels, helper text, focus rings and error text all pass AA against the section background. | Light placeholder on near-white, label greyed past 4.5:1. Labels sit above inputs, errors below, and no placeholder does a label's job. |
| **Nav is one line** | At 1024px the nav renders on a single row, and its height is at most 80px. | Condense labels, drop secondary items, or collapse to a menu earlier. A two-line desktop nav is broken, and a 15%-of-viewport agency nav is a choice nobody made deliberately. |
| **Italic descenders are not clipped** | Every italic word containing `y g j p q` at display size shows its full descender at 1280px. | `leading-[1.1]` minimum, plus `pb-1` on the wrapping element. This is the one item here that this skill is *more* exposed to than most: the corpus's signature move is Instrument Serif loaded italic-only for exactly one accent word (effects-and-type §4.2), and `leading-[0.9]` display type is also house style, so the default output sits precisely on the bug. |

---

## 8. Where this file disagrees with the corpus

Six head-on collisions between the rules in this file and the corpus-derived rules elsewhere in
this skill. The resolution for all six: **the 88-file corpus wins on what the house style is, and
this file wins on how often it may be reached for.** An anti-slop argument does not overturn
observed evidence, but it can legitimately say a good move is being overused.

### 8.1 Inter

Inter is the reflex body face for an unconstrained model, which is a real argument for avoiding
it. But the corpus uses Inter as the body face in ~45 of 88 files, and prompt-anatomy §4.2 records
prompts saying both `No cards, no purple, no Inter/Roboto` *and* `Do not replace Inter with
another display font`.

**Resolution:** Inter stays the default body face. What transfers is the discipline — Inter
because the mood table pointed there, not because it was the first face that came to mind. If
the brief is premium consumer, agency, or anything with a strong voice, check
effects-and-type §4.2 for a better-fitting pairing before defaulting.

### 8.2 Instrument Serif

Instrument Serif and Fraunces are the two display serifs an unconstrained model reaches for, which
is a strong case for banning both. The corpus uses Instrument Serif as its default accent face in
~20 of 88 files, and effects-and-type §4.2 lists `Inter + Instrument Serif` as the safe
premium-editorial default.

**Resolution:** not banned. It is the house accent and it works. What transfers is that the tell
is not the font but the same font arriving for every brief, and the operative habits live in one
place — effects-and-type §4.1, which states them as mood-table-first, rotate where you can, and
justify the accent word. That includes what to do when you cannot know what you specified last
time, which is most of the time. Stated once there rather than twice here, because a rule written
in two places drifts in two directions.

### 8.3 The serif accent word

There is a good case that mixed-family emphasis is amateur and that emphasis belongs in the italic
or bold of the same face. But effects-and-type §4.2 calls the serif-italic accent word *"the most
recognisable move"* in the corpus, present in ~15 files.

**Resolution:** the corpus wins; the move stays. What is worth keeping from the objection is
the narrower version — the accent word has to be a word that *deserves* emphasis. `Get
Inspired with Us` puts the serif on `Inspired`, which is the load-bearing word. A serif dropped
on an arbitrary word to add visual interest is the failure, and so is a second accent face
appearing later on the same page. One accent face, on words that carry weight.

### 8.4 Dark mode

A common anti-slop position makes dual-mode mandatory for any consumer-facing page.
effects-and-type §5 closes with the opposite: *"State `No dark mode — light only` (or the reverse)
rather than implying a toggle; the corpus never ships one."*

**Resolution:** the corpus wins. One locked theme, stated explicitly. A landing page is not an
app, and a toggle nobody asked for doubles the surface every value in the document has to be
correct across. What transfers is §6's theme lock, which is the same instinct — pick one and hold
it.

### 8.5 Design systems for regulated briefs

The strongest version of the anti-slop argument maps briefs to official packages: `govuk-frontend`
for UK public sector, `uswds` for US, Carbon for IBM-style enterprise, Fluent for
Microsoft-adjacent. prompt-anatomy §6 actively bans component libraries and gives a closed
whitelist.

**Resolution:** the whitelist holds — do not import a design system into a prompt document.
But the underlying point is real and design-prompt has no answer to it: for a public-sector,
regulated, or accessibility-critical brief, a hand-rolled Tailwind approximation of a
mandated design system is the wrong deliverable, and quietly producing one is worse than
saying so. Use the mechanism site-blueprints §1.11 already provides for unsupported
archetypes: say in the **chat reply** that the brief looks like one where `govuk-frontend`,
USWDS, Carbon or Fluent is expected, that this skill specifies Tailwind builds and will
produce an approximation, and let the user decide. Do not put that caveat in the file.

### 8.6 One marquee per page

The tempting cap is one marquee, on the grounds that a second reads as lazy filler. Five places in
this skill assume two or more, and they are not casual mentions — they are specifications written
to make two marquees work correctly together:

- self-verification §5: *"Two marquees of different content length run at visibly different
  speeds."*
- effects-and-type §2.9: *"Duration is derived from distance, never shared between marquees."*
- prompt-anatomy §3: marquee duration *"derived per marquee from group width … never share one
  value across two marquees."*
- site-blueprints §1.12: the footer *"frequently reuses hero media (… a wordmark marquee)"*,
  which is a second instance by construction whenever the body already has one.
- SKILL.md's failure table repeats the shared-duration bug as its own row.

**Resolution: the cap is two, and the corpus wins.** A logo or content marquee at position 2
plus a wordmark marquee in the footer is house style, not filler. What transfers is the reason
rather than the number — each marquee does a different job, and a second body marquee doing the
same job as the first is caught by §3.3's family rule without needing a marquee-specific count.
Do not re-tighten this to one; it would contradict five places and break a working recipe.

---

## 9. Anti-slop rules considered and rejected

Plausible-sounding rules that do not belong in this skill. Recorded so nobody adds them later
thinking they were an oversight.

| Rejected rule | Why |
|---|---|
| Use `picsum.photos/seed/...` as the fallback image source | asset-playbook §2 rule 6 bans Lorem Picsum by name and uses real-looking project paths instead. SKILL.md Step 5's fallback is better anyway: a flat token-coloured block at the correct aspect ratio, which cannot arrive with the wrong subject in it. |
| Discourage `lucide-react` in favour of Phosphor / HugeIcons / Tabler | lucide is this skill's corpus-backed default and appears in the standard opener string (prompt-anatomy §1.2). Swapping a default that 88 files agree on for a preference is not an upgrade. The half worth keeping is *one icon family per project, one `strokeWidth` set globally* — state it in the token block. |
| Make `motion/react` the animation default | motion-and-loading §1 already decides this per design, with GSAP + ScrollTrigger for scroll-linked work and no library at all for a static section. That decision table is more specific than a single default. **Do** keep the adjacent rule: never drive the same property from two animation systems in one tree, which motion-and-loading §2 states as one owner per property. |
| Ban div-built product previews outright | It conflicts with ai-asset-generation §1, which says to build a dashboard or app screenshot in real markup because a generated one comes back with garbled labels. Both positions are right about different things, so the synthesis is below rather than a ban. |
| Carry a block library, install commands, or package lists | Infrastructure for a skill that writes code. A prompt document names values, not packages to install. |

**The product-preview synthesis.** Build the preview in real markup — that part of
ai-asset-generation stands, and a generated UI image is unusable because image models cannot
render legible interface text. What that ban is actually catching is the *decorative*
version of that markup: a cartoon of an interface, with invented task rows, a fake sidebar,
`v0.6.2-rc.1` in the corner and `last sync 4s ago` in a status bar, none of which correspond to
anything the product does. So: specify the preview as a real, reduced instance of the actual
product surface, with real labels drawn from the brief, at the same type and colour tokens as the
rest of the page — and no version stamps, sync timestamps or fake activity feeds inside it. If you
cannot describe what the product's UI actually shows, use editorial photography and drop the
preview, because a preview of an imaginary interface is the tell.
