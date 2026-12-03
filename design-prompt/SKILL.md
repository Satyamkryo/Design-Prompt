---
name: design-prompt
description: Use when the user gives a short, vague, or one-line frontend design request and the useful response is a detailed buildable prompt rather than code — "make a landing page for my SaaS", "design a hero section", "I need a website for my bakery", "redesign my portfolio", "enhance this prompt", "write me a prompt for a dashboard". Covers expanding a brief into a full spec with exact fonts, hex colors, Tailwind class strings, section-by-section layout, animation timing, and responsive behavior; deciding which photos and videos to acquire or generate and exactly where each asset sits in the layout with its aspect ratio and CSS treatment; planning full multi-page sites, single sections, or redesigns of an existing site. Also use when the user asks what images or videos a design needs, where an asset should go, or what to prompt an image or video model with. Produces a prompt document to hand to an AI builder — not the implementation, not a design critique.
---

# Frontend design prompt enhancer

A one-line request like "make me a landing page for my coffee shop" cannot be built
well, because every decision that matters is still open. This skill turns that line
into a document precise enough that an AI builder produces the intended design on the
first attempt, and tells the user exactly which media files to go and get.

The output is a prompt, not an implementation. Do not write application code unless the
user asks for it after seeing the prompt.

## What comes out

One markdown document, saved to `<slug>-design-prompt.md` in the working directory and
also shown in the reply. It contains the spec in the house style described in
[references/prompt-anatomy.md](references/prompt-anatomy.md), plus two blocks that
always appear and are labelled as their own sections:

- **Assets to acquire** — list each visual, its placement, target aspect ratio, orientation
  and weight. Identify the upload, stock source or AI generation instruction for that row.
- **Done means** — an acceptance checklist in two halves, so it works on a builder that
  can see its own output and on one that cannot: observable checks at named viewport
  widths, then countable string invariants in the emitted code. See
  [references/self-verification.md](references/self-verification.md).

### The file is for the builder, not the reader

Everything in the file must be something an AI builder needs in order to build. Anything
addressed to the *user* belongs in the chat reply instead, where they will actually read
it, and where it does not dilute the instructions.

| Goes in the file | Goes in the chat reply only |
|---|---|
| The spec: stack, tokens, fonts, layout, per-section detail, motion, responsive | The assumptions you made on their behalf |
| Asset table with placements, ratios and generation prompts | What you decided and why, tradeoffs you weighed |
| Prohibitions — the "do not" list | Reminders to replace demo data before launch |
| File and route structure | Questions, caveats, suggested next steps |
| The acceptance checklist | Anything phrased as "you said" or "you decide" |

The reason is concrete: a builder reading "here are the assumptions I made for you, change
any of them in one line" treats the whole spec as provisional and starts substituting its
own judgement. A preamble of meta-commentary also pushes the actual instructions further
from the top, where attention is highest. Keep the document a single unbroken instruction
to build, and put the conversation in the conversation.

## Step 1 — Classify the request

Read what the user asked for and pick the route. This decides the document shape and
which reference files matter, so do it before anything else.

| The request | Route | Read |
|---|---|---|
| One section, hero, navbar, card, form, pricing table | **Single section** (default for vague requests) | prompt-anatomy §Shape A |
| "Landing page", "one-pager", a page with 2–5 named parts | **Landing page** | prompt-anatomy §Shape B/C, site-blueprints §0 then §1 |
| "Website", "full site", named pages, "with an about and contact page" | **Multi-page site** | site-blueprints §0 then §3 |
| "Redesign", "improve my site", "make my site look better", a URL or screenshot supplied | **Redesign** | site-blueprints §0 then §4 |
| Dashboard, admin panel, settings, app screens, anything behind a login | **Product UI** | site-blueprints §5 |

When the signals conflict, ask rather than guess — scope is the one thing a wrong
assumption ruins completely. A vague request with no scope signal at all is a single
hero section; that is what roughly two thirds of the reference corpus is, and it is far
better to nail one section and offer to continue than to spread thin across nine.

There is no minimum or maximum size. One section is a legitimate deliverable and so is a
twenty-page site — take the scope the user asks for. Past roughly six pages, stop
thinking in pages and think in templates: twenty pages is almost always five or six
templates with different content. Specifying those templates plus a content list is
shorter, more consistent, and more buildable than twenty near-duplicate page blocks.

## Step 2 — Interview, in at most two rounds

The user wants to be asked. They also do not want an interrogation, so the budget is
two rounds and the second one is conditional.

**Skip the interview entirely** when a detailed brief already settles the relevant choices, or the user
says "just go", "you decide", "don't ask me". In that case state your assumptions as a
short list **in the chat reply beside the file**, never inside it, so they can see what you
chose without the builder reading the spec as provisional.

If a detailed brief leaves only the source of its photos or videos open, ask just the
media choice in question 7. Honour an explicit request to skip questions. When the user
delegates the choice, use any media they supplied for the site and state your choice for
the remaining visuals in the chat reply.

### Round one — always, four to seven questions

Ask only what cannot be inferred or decided well. Each question carries a suggested
default so a one-word reply moves things forward.

1. **What is it and who is it for** — the brand or product name, and one line on what
   it does. Without a name the prompt cannot commit to copy, and generic copy is what
   makes generated designs feel generic.
2. **What separates it from the alternatives, and the one action that matters most.** Two
   answers, one question, because they are the two inputs that decide the copy. The
   differentiator is the only thing you can write specific, true sentences from — this
   skill forbids inventing facts about the business, so without it the copy comes out
   competent and interchangeable, which is the most common complaint about generated design
   and the hardest to diagnose from a screenshot. The primary action decides CTA hierarchy:
   one action is primary everywhere on the page, everything else is secondary, and a page
   with two co-equal primary actions has none. Ask what the visitor should do if they do
   exactly one thing. Defaults if they shrug: the differentiator is whatever their one-line
   answer to question 1 says the product does that its category normally does not, read back
   for confirmation; the primary action is the one the business is paid for — buy, book, sign
   up, request a quote — with everything else on the page secondary to it.
3. **The feeling** — three adjectives, or a site they like the look of. A reference is
   worth more than adjectives; ask for one explicitly. The three adjectives become the
   filter every visual choice is tested against in Step 4, so get them even when a
   reference is supplied.
4. **Scope** — ask it as one fork: *"A single page, or a multi-page site?"* Those are the two
   answers that change the document. Do not offer "just a hero" as a third choice — anyone who
   wants one section says so unprompted, and listing it on the menu anchors an undecided person
   down to the smallest thing on offer. A request that already named one part — a hero, a navbar,
   a pricing table — was classified at Step 1 and skips this question outright; there is nothing
   to confirm. When the answer is a site, the page list is question 6. Step 1's default for a
   bare request with no scope signal still holds when the interview is skipped entirely.
5. **What already exists** — copy, brand colours, fonts, a logo, a stack that isn't the
   default. One question covering all of it; most of the time the answer is no. If they have
   no copy, you write it — real and specific, never lorem ipsum.
6. **Route-specific, and only the branch that matches Step 1's classification — never all
   three, never the wrong one.** A fresh multi-page build asks *which pages*; nothing else
   in this list applies to it. A redesign asks *what is broken about the current site*;
   asking it on a build with no existing site produces a question about a site that does
   not exist. Product UI asks *which data the screen shows*. These are three different
   questions for three different routes, not one question with three possible fillings —
   check which route Step 1 already put this request on before writing the question, and
   ask only that route's version:
   - **Multi-page** → which pages. On this branch the page list carries one yes/no rider —
     a 404 — asked there rather than as its own question, because a 404 is a route and
     belongs with the routes. Single sections and landing pages have nothing to 404 from,
     so do not ask; if one is warranted later, specify it without asking. When the answer
     is yes, it is built from this site's own tokens, type scale and voice, never a generic
     centred apology — site-blueprints §1.10.
   - **Redesign** → what is broken about the current site. Only ask this when Step 1
     actually classified the request as a redesign — a URL or screenshot was supplied, or
     the user said "redesign," "improve my site," or similarly named an existing site as
     the subject. A request to build something new, however large the scope, is never this
     branch.
   - **Product UI** → which data the screen shows.
7. **Pictures and movement.** When the design uses photos or videos and their source is open,
   show these choices in the first round:

   *“Where should the website’s photos and videos come from?”*

   - **A) AI-generated photos and videos**
   - **B) Stock photos and videos**
   - **C) I’ll upload my own photos and videos**

   Accept a letter, a plain-language answer or a mix by section. Carry forward any choices
   already made and ask only about uncovered sections. For C, follow
   [the handoff for files and hosted links](references/asset-playbook.md#user-uploads).
   Skip the source question for designs that use no photos or videos.

   In the same interview item, ask only the remaining placement and movement questions:
   *“Should the first screen use a photo or a video? Do any of the sections further
   down need video, or are photos fine there? And should the page sit still, come alive as it
   loads, move as you scroll, or be built around the scrolling?”*
   Never put "still", "below the fold", "scroll-linked" or "entrance choreography" in the
   question itself — those are words for the spec, not for the person answering. **The same bar
   covers the dial and the CSS: no dial number, no `prefers-reduced-motion`, no media query and
   no band anywhere in Step 2**, including in a default read back to the user. The dial is an
   internal record whose first public appearance is the Step 4 checkpoint line. A default is
   offered in plain words — *"the page moving as you scroll"* — and never as *"scroll-based
   motion at MOTION 8"*, which reads as machinery talking to itself and asks the user to ratify
   a number they have no way to judge.

   **Defaults if they shrug: a photo in the hero, photos everywhere else, and the page moving as
   you scroll.** Record it internally as MOTION 8; say only the words. A shrug is not a request
   for stillness, and the previous default of one entrance per section with nothing tied to
   scroll position read as static to people who had asked for a website rather than a document.
   Two exceptions hold, and they are the two Step 4 rows where calm is the brief rather than the
   aesthetic: trust-first work — public sector, regulated, accessibility-critical — records 2–3,
   and product UI behind a login records 3.

   **This question sets the MOTION dial in Step 4, and nothing else does.** Do not infer motion
   from the three adjectives in question 3: "minimal", "clean" and "calm" describe ornament and
   density, not movement, and reading them as a motion instruction is what produces a static
   page for someone who wanted a live one.

   **Bind the answer to a number before leaving the interview**, because the four replies are
   four bands rather than four adjectives: sits still → **MOTION 2** · comes alive as it loads →
   **5** · moves as you scroll → **8** · built around the scrolling → **9–10**. Carry the number
   into the Step 4 checkpoint line; the phrasing does not travel.

   **A request for more motion moves to the next band, not the next number.** Step 4's bands make
   4–7 entrances and opacity only, so scroll movement begins at 8 and no increment beneath it
   introduces any — someone at 6 who asks for more motion and is given 7 receives nothing new in
   kind, and the floor check still passes because 7 was spent honestly. Read "more motion", "make
   it move" or "add animation" as a jump to the next band's floor — 5 → 8, 8 → 9 — and the reverse
   for a request to calm it down. **This is the most likely reason a page comes back static after
   the user explicitly asked for movement:** every link in the chain behaves correctly and the
   answer never crosses a band.

   **Rider, asked only when the user actively chose scroll motion — 8 or above in their own
   answer, never 8 inherited from the shrug default.** Since the default is now 8, gating on the
   number alone would put this question on every page in front of people who expressed no view on
   motion at all, and asking someone who shrugged whether visitors should be able to switch off
   something they never requested is noise. The question is *"Should visitors be able to turn the
   movement off?"* Do not ask it at 5 or below either — a page with one entrance per section has no
   movement worth a control, and the question there reads as an apology for the design. A yes is a
   specified feature and not a checkbox: motion-and-loading §7.1 carries the build, and the prompt
   names where the control lives, its label, its pressed state and its persistence. Default if they
   shrug is no, and give the reason in plain words — *"the page will still settle down for anyone
   whose device is set to prefer less movement"* — because the operating-system preference is
   honoured either way. **Do not name the media query, and do not let the sentence read as a policy
   being imposed:** nothing is being turned off for anyone, and that preference only ever applies
   to a visitor who set it on their own device.

**When the differentiator comes back empty and cannot be inferred, do not invent one.** No
award claims, no named customers, no invented metrics. Two routes, and they are not
interchangeable: a missing **fact** (a customer count, a founding year, a price) becomes a
marked placeholder the user fills in; a missing **claim to superiority** does not get a
placeholder, because there is nothing to fill in and a page holding `[why we are better]`
is worse than one that never asserts it. In that case write copy that is specific about what
the product *does* — which question 1 already supplied — rather than about why it wins, and
say in the chat reply which claim you left unmade and what one sentence from them would
unlock it. A page can be specific without being comparative.

### Round two — only when an answer opened a real fork

A fork is a decision that did not exist before their answer and that you cannot make
well alone. "E-commerce" opens product cards, variant selection, and cart affordances.
"Booking" opens the form and the availability display. "Dark and cinematic" plus "must
work for older users" opens a real contrast conflict worth raising.

If round one settled everything, say so briefly and start writing. Asking a second
round when there is nothing to resolve wastes the user's patience, which is the resource
this step is actually spending.

## Step 3 — Fix the narrative order first

No visuals, and no committed section list yet. Decide what the visitor has to understand, in
what order, and what each beat has to accomplish. This step exists because the alternative —
opening a reference site or picking from an archetype section menu first — produces a page
assembled from blocks that are individually well-made and collectively argue nothing. It is
also the cheapest step to skip and the most expensive to retrofit, because changing the order
later invalidates every section spec downstream.

Two scopes skip it. **Shape A** single sections state the compression in one line instead: the
whole sequence collapses into the hero as hook, one line of solution, and the single action
from Step 2. **Product UI** behind a login has no persuasion sequence at all — its ordering
problem is task flow and information density, which is site-blueprints §5, not §0. A redesign
does need this step, and usually needs it most, because the existing order is the thing being
questioned.

### Two sequences. Pick one.

**The persuasion sequence** — the default for marketing pages, when the visitor already
knows they have the problem:

`Hook` → `Problem` → `Solution` → `Proof` → `Features` → `CTA`

Hook states the value proposition outright. Problem names the pain in the visitor's own
words. Solution introduces the product as the fix to *that* pain, not as a list of things it
does. Proof validates with metrics, testimonials or logos. Features explain the mechanics
for someone already persuaded. CTA is the single action from Step 2, unambiguous.

**The mental-model sequence** — for a product the visitor cannot yet name, where the
category itself is the thing that needs explaining:

`Category` → `Primitives` → `Instance`

Category tells them what kind of thing this is, so they can file it against a model they
already hold — a canvas, a whiteboard, a document, a ledger. Primitives are the building
blocks, which is what lets someone invent their own use case instead of only recognising the
ones you showed. Instance is a worked example of the primitives assembled into something
real.

**How to choose.** If the visitor can already articulate the pain, use the persuasion
sequence. If they cannot name what the product *is*, the persuasion sequence fails at its
second beat — `Problem` assumes a felt pain the visitor has not yet formulated, and a page
that opens by describing a problem nobody has identified reads as noise. Novel developer
tools, category-defining products and anything whose closest comparison is "like X but not
really" take the mental-model sequence. When in doubt, the persuasion sequence is the safer
default and the one most archetypes in site-blueprints §1 are built around.

### Then shift the order for visitor awareness

The sequence above assumes cold traffic. Warm traffic — arriving from a referral, a
comparison page, a docs link, or a second visit — has already accepted the problem, and
making them scroll past it to reach the action reads as padding.

| Traffic | Change |
|---|---|
| **Cold** | As written. `Problem` before `Features`, always — features shown to someone who has not accepted the problem are a specification, not an argument. |
| **Warm** | `Problem` compresses to one line inside the hook or is cut. `Proof` and the primary action move up. |
| **Mixed / unknown** | Cold order, with the primary action also placed in the nav so a warm visitor never has to scroll to find it. |

Ask which it is when the answer changes the order materially; assume mixed otherwise.

### Then map beats onto sections, not the other way round

Take the sequence to [references/site-blueprints.md](references/site-blueprints.md) §0 and
§1. The archetype menu says which blocks conventionally exist and which carry the most
weight; the sequence says what order they go in and what each one has to accomplish. Write
the beat beside each section in your working list.

**Any section that serves no beat gets cut.** This is the whole return on the step: it is the
test that prevents the nine-section page where four sections restate the same claim in
different type sizes. Two sections serving the same beat means one of them is decoration —
merge them or drop one. Conversely a beat with no section is a hole in the argument, and it
will read as one.

**The footer is a section too, and it does not get to default.** It carries no beat of its
own, which is exactly why it is the block most likely to come back generic — nothing forces
a choice the way the narrative sequence forces one for every other section. Before writing
the page, pick the footer's archetype by ID from
[site-blueprints.md §1.13](references/site-blueprints.md) — Ft1 masthead, Ft2 inline single
line, Ft3 index columns, Ft4 statement close, Ft5 newsletter-first, Ft6 marquee, Ft7 split
with media, or Ft8 hairline band — and its contents from §1.12's table by site type. State
the ID by name in the section list the same way a hero layout family gets named — `Footer:
Ft1 masthead` — not a paragraph of prose with no ID attached. A footer written without
naming an archetype first defaults to Ft3 without a social row's worth of content to fill
it: a wordmark and tagline on the left, two short link columns on the right, a hairline, a
copyright row — competent, and identical on every site this skill produces. §1.13 flags
this exact shape as the single most reliable "AI built this" footer tell for a reason.

## Step 4 — Commit to one design direction

Pick a single dominant material idea — glass, flat editorial, dark cinematic, warm
organic, brutalist — and let every other choice follow from it. Stacking three material
ideas is the specific thing that makes a design look machine-made.

Choose the type pairing, palette, radius, shadow and motion character from
[references/effects-and-type.md](references/effects-and-type.md), which organizes the
real pairings and recipes by the mood they produce.

Then lock the three consistency locks from
[references/anti-slop.md](references/anti-slop.md) §6 — one theme, one accent, one radius
system — because the direction usually survives the token block and then breaks in section
seven, where a value gets hand-written next to the one that was declared.

### Set three dials so the direction has a magnitude

A material idea says *what kind* of design this is. It does not say *how far*, and "dark
cinematic" covers both a restrained product page and a scroll-hijacked showreel. Set three
numbers, 1 to 10, and let every later judgement call resolve against them:

- **VARIANCE** — 1 is symmetrical and centred, 10 is asymmetric with deliberate empty zones.
- **MOTION** — 1 is static with hover states only, 10 is scroll-driven and choreographed.
- **DENSITY** — 1 is gallery-airy, 10 is packed and data-first.

Baseline **7 / 8 / 4** for a marketing page, then move it from the brief:

| The brief reads as | VARIANCE | MOTION | DENSITY |
|---|---|---|---|
| Minimal, calm, editorial, Linear-like | 5–6 | 8 | 2–3 |
| Premium consumer, luxury, brand-led | 7–8 | 8 | 3–4 |
| Agency, portfolio, experimental, award-bait | 9–10 | 9–10 | 3 |
| SaaS or product marketing, mainstream | 7 | 8 | 4 |
| Developer tool, technical audience | 6 | 8 | 4 |
| Trust-first — public sector, regulated, accessibility-critical | 3–4 | 2–3 | 4–5 |
| Product UI behind a login | 4 | 3 | 6–8 |
| Redesign | read the existing site's three values first, then move from there | | |

**The MOTION column of that table is a fallback, not the source.** VARIANCE and DENSITY are
genuinely readable from an aesthetic brief — "minimal" really does mean fewer elements and
calmer composition. Motion is not: it is an independent axis that the same three words say
nothing reliable about, and treating them as though they do is a live failure mode. That is why
the column reads **8 on every marketing row whatever the adjective.** An earlier version mapped
"minimal, clean, modern" onto MOTION 3–4, which the dial defines as hover states with no
entrance, so the page shipped static — while the person who wrote those words was describing the
*ornament* and expected the page to feel alive. Only the two rows where calm is the brief rather
than the aesthetic move down. Take MOTION from question 7, which asks it directly, and use this
column only when question 7 was skipped. Where the two disagree, question 7 wins; an aesthetic
adjective does not overrule a direct answer.

For a redesign, estimate the current site's three values from what you can see, and state them
in the chat reply beside your reading of the brand tokens — that is what makes "preserve" and
"overhaul" mean something. Preserving holds VARIANCE and DENSITY and moves MOTION up one *band*
rather than one number — an existing site at 5 becomes 8 — since motion is the cheapest
modernisation that changes nothing structural, and a move from 5 to 6 changes nothing at all.
Overhauling adds two to VARIANCE and takes MOTION to the top of the next band up, and holds
DENSITY, because the content did not change. Without the reading, "+2" has no operand and the
dial is decoration.

The CURRENT STATE block *in the file* gets observable facts instead — `three-column feature
grid, blue primary, sans throughout` — never the dial numbers. A dial reading is an inference,
and site-blueprints §4.3 requires an inference to be flagged rather than asserted.

**A dial is not a substitute for a value.** prompt-anatomy §3.3 allows vagueness in four
narrow places and this is not a fifth. Everything the document specifies still gets a
committed value — the dials exist so that the hundred decisions the document does *not*
enumerate resolve the same way as the ones it does, and so that "how much motion" is
answered once rather than re-argued per section. If a dial is doing work that a class string
should be doing, pin the class string.

**The dials go in the chat reply, not in the file.** They are a calibration stated back to the
user so they can redirect in five words, which puts them in the right-hand column of the
file-versus-reply table near the top of this document. A builder handed `VARIANCE: 8` will
interpret it, and its interpretation is the guesswork the committed values exist to prevent.

Each dial has to cash out into values the document actually writes, or it is an adjective with a
number attached:

| Dial | What it decides in the document |
|---|---|
| **VARIANCE** | 1–3 symmetrical grid, equal columns, centred alignment. 4–7 offset overlaps via negative margin, mixed aspect ratios in one row, left-aligned headers over centred content. 8–10 fractional grids (`grid-cols-[2fr_1fr_1fr]`), masonry, deliberate empty zones (`pl-[20vw]`). **Above 4, no centred hero** unless the brief is a manifesto or a launch where the message is the composition — and every asymmetric layout gets an explicit single-column collapse below 768px. |
| **MOTION** | 1–3 hover and active states only, no entrance. 4–7 entrance transitions, delay cascades, transform and opacity only. 8–10 scroll-linked reveals, pinned sections, scrubbed timelines, parallax. **Above 4 the page must actually move** — entrance on the hero, reveals on key sections, hover physics on the CTAs. A spec that claims scroll choreography then specifies three fade-ups is worse than one that claims nothing, because the builder pads the gap. If the scope cannot carry real motion, set MOTION to 3 and specify a clean static page. Whatever the setting, the dial does not license motion on a thing the visitor sees constantly — motion-and-loading §0 decides that per element — and it sets the budget for decorative motion, which is one moment per page. Cash the number out into curve, duration, distance and stagger step from §10. **The number carries a floor, and the floor is countable:** 1–3 is hover and focus states with zero entrance animations; 4–7 is one hero entrance timeline plus one reveal group for every below-fold section, each with its own trigger point; 8–10 is all of that plus at least two scroll-linked transforms — a scrub, a pin, or a parallax pair — and one signature moment the page is remembered for. Below the floor the dial was set and not spent, which is the most common way a document promises movement and delivers a static page. The floor is a minimum and not a licence: anti-slop §4.8 still requires each instance to name what it communicates, so raising the floor is not satisfied by repeating one fade nine times. |
| **DENSITY** | Picks which ladder the `<Section>` primitive carries, so the breakpoints move *within* the band rather than across bands. 1–3 `py-28 sm:py-32 md:py-40 lg:py-48`, wide measures, few elements per viewport. 4–7 `py-20 sm:py-24 md:py-32 lg:py-40` — the default ladder in prompt-anatomy §3.4. 8–10 `py-10 sm:py-12 md:py-16 lg:py-20`, no card containers, `tabular-nums` on every figure, and 1px rules separating data. That last one is not the hairline-per-row pattern anti-slop §4.6 bans: §4.6 is about a long list on a marketing page, where the rules are decoration; at DENSITY 8 the surface is a cockpit and the rules are the structure. This is the dial that lands most directly in a class string. |

### Test every choice against the three adjectives

Pull references in four categories, and pull them deliberately rather than by browsing:
**typography** (pairing, weight hierarchy, scale), **colour** (base, accent, contrast),
**imagery** (photographic style, 3D, illustration line weight), **motion**
(micro-interactions, transition speed, scroll behaviour).

Then filter. **Every choice has to map to one of the three adjectives from Step 2. A choice
that maps to none gets dropped, however good it is in isolation.** Without the filter this
step has no stopping condition, which is how an hour disappears into a reference site with
nothing decided — and a choice that survives only because it looked nice is a choice you
cannot defend when the user asks why.

The four categories are **facets of one direction, not four independent picks.** Pulling
each in isolation is a reliable route to three stacked material ideas, which is the failure
this step opens by warning about. If the typography reference and the motion reference come
from designs that feel like different products, at least one of them is wrong for this
brief.

Then state the direction back before writing the long document, in one sentence plus the
dials:

> Reading this as a **‹page kind›** for **‹audience›**, in a **‹vibe›** language, built on
> **‹material idea + type pairing + palette›**. VARIANCE ‹n› · MOTION ‹n› · DENSITY ‹n›.

It is a cheap checkpoint: if the direction is wrong, everything downstream is wasted, and the
user can redirect in five words. Naming the audience is what makes it a real checkpoint rather
than a summary — the audience decides the aesthetic, and a direction that reads well on its own
can still be wrong for a procurement committee or for a recruiter scanning forty portfolios.
Where the audience and the three adjectives disagree, the audience wins and you say so.

## Step 5 — Plan the assets before writing the spec

This is the part users find hardest, so it gets its own step rather than being folded
into the writing. Read [references/asset-playbook.md](references/asset-playbook.md) and
work from the layout to the asset list.

For every visual the design needs, decide and record:

- **Which slot it is** — a full-bleed hero video behaves nothing like a hero-side
  product visual, which behaves nothing like a floating orb. The slot determines the
  CSS, not the file.
- **Aspect ratio, orientation and rough weight** — a portrait clip in a full-bleed
  landscape slot cannot be rescued by CSS.
- **Where it sits** — the section, and its place in the z-index ladder.
- **The CSS treatment** — object-fit, object-position, blend mode, filters, overflow,
  and the scrim decision.
- **How to obtain it.** Apply the choice from question 7 to each photo or video:
  - **A · AI-generated.** Include a [ready-to-paste generation prompt](references/ai-asset-generation.md)
    and a project destination. When the builder has the tool for that media type, instruct it
    to generate the file once and use it on the site. Otherwise give the user the prompt to
    use in their own generator and handle the returned file as an upload.
  - **B · Stock.** Name a provider that carries that media type and two or three concrete
    search phrases. If a particular asset has already been selected, use its actual link.
  - **C · User upload or hosted link.** Map each supplied asset to its section. Copy a
    public media URL intended for the site exactly into the prompt and tell the builder
    to use it directly. Use a project-relative path for an existing or imported project
    file. Follow the [media handoff](references/asset-playbook.md#user-uploads) for files
    awaiting upload or import. Only switch a slot to AI or stock if the user chooses that
    substitution.

**Match the generation instruction to the target builder’s tools for that media type.**
If a stock fallback is allowed for a generated asset, give it one line beneath the generation
instruction. An explicit AI-only choice keeps the external generation route above.

For a capable builder, write “Generate the loop and save it to
`/public/assets/hero/name.mp4`.” An allowed stock fallback applies only if generation
fails. For a stock row, lead with the source and omit the generation prompt.

**A hero video is a build step of its own, not a table row.** It is the largest single piece of
work in the document and the most likely to be quietly skipped, so it gets a named step with
the media URL or project path, the loop treatment, and the geometry for a later swap.
See asset-playbook §3 Slot 1. If the hero ships as a still, identify it as temporary and
name the swap-in point.

**Require the builder to report the fallbacks it used** — one line at the end of its output
naming any substitutions or temporary blocks, including files still awaiting upload.
Without it the user finds out that a still replaced a video by comparing a screenshot against
the spec, which is the slowest way there is to learn it.

The fallback still earns its place, because improvisation is the largest single source of
quality variance between builders working from the same document. Tested on one prompt across
three platforms it produced, for the same row: a correct white-background product bag on one,
a whipped-cream frappé on another, and a bag with a competitor's brand name printed across it
on the third. So the fallback names the site, two or three literal search phrases, and the
constraints the substitute must satisfy. Three constraints do most of the work:

- **What the image must show, and what disqualifies it.** One line. *"Must show unroasted
  green coffee — pale sage and straw. Reject roasted brown beans."* Without it a step
  headed `Green` gets illustrated with dark roast, and every value in the spec is still
  honoured.
- **No visible third-party branding.** Stock product photography is full of real logos.
  Say `no visible text, labels, logos or packaging branding` on every product, bag, box,
  device and garment row.
- **The aspect box owns the height, not the source file.** State that the substitute may
  be any ratio because the well is `aspect-[4/5] overflow-hidden` with a fixed
  `object-fit` — otherwise mismatched source ratios give a card grid ragged tops.

Also say what happens when nothing suitable is found: a flat token-coloured block at the
correct aspect ratio is a better outcome than a wrong photograph, and it is the one
instruction that reliably prevents a builder from reaching for something arbitrary.

**Then check that no individual row contradicts it.** A row whose last resort is *"if no
rocket footage clears the bar, use a drifting cloud clip instead"* has given a builder that
cannot source or generate anything no route at all, and that slot comes back empty — which
is exactly what happened to the one hero in a tested build while every card in the same
document rendered its fallback block correctly, because the cards were covered only by the
global rule. The final fallback on every row is the zero-file one. Sourcing alternatives are
for the user; the block is for the builder.

Three habits that prevent most asset problems:

**Check the zero-file slots first.** Gradients, glows, grain, giant type, brand marks
and icons need no downloads. Sending the user shopping for something CSS can do is a
waste of their afternoon.

**Decide the scrim explicitly, including when the answer is no overlay.** An
implementer left to guess will darken a video by reflex, and that reflex flattens a
design that was supposed to be bright. Say which it is.

**Give hero video a poster frame and a mobile branch.** Autoplaying several megabytes at
someone on mobile data is the most common unforced error in this style of design.

## Step 6 — Write the prompt

Follow [references/prompt-anatomy.md](references/prompt-anatomy.md) for the opener
formula, the block order for the chosen shape, the specificity bar, and the closing
prohibitions.

The one thing that separates this from a generic brief: **every visual property gets a
committed value.** Not "a soft shadow" but
`shadow-[0_4px_12px_rgba(0,0,0,0.15)]`. Not "large heading" but
`text-4xl sm:text-5xl md:text-7xl lg:text-8xl leading-[0.95] tracking-tight`. An
approximate value is a decision handed back to the builder, and the builder will reach
for its defaults.

Keep the prohibitions habit from the corpus. Lines like "no purple gradients, no Inter,
no card grids, no emoji" do more to pin taste than a paragraph of adjectives, because
they rule out precisely the defaults an AI reaches for when unconstrained.

Then add the second layer from [references/anti-slop.md](references/anti-slop.md). The corpus
lines above remove a wrong *default*; the anti-slop lines remove the *flourishes* a builder
adds on its own initiative to make a page look designed — an eyebrow above every heading, a
`Scroll` cue under the hero, `001 · Capabilities` over the feature grid, a middot between every
metadata pair, an em-dash in every other sentence. That layer is what separates a page that
reads as chosen from one that reads as generated, and it is the failure the user cannot point
at, because nothing on the page is broken. Take only the lines that apply to this design and
phrase them in the document's voice: a prohibition list that bans things the design was never
going to do teaches the builder that the list is boilerplate.

Default stack unless the user says otherwise: React + TypeScript + Vite + Tailwind CSS,
`lucide-react` for icons, no other UI libraries.

Choose the animation stack per design rather than by habit, and add it to the same opener
— read [references/motion-and-loading.md](references/motion-and-loading.md) for the
decision table. In short: Tailwind transitions for hover, CSS keyframes for a one-shot
entrance, and **`gsap` + `@gsap/react` with ScrollTrigger whenever motion is tied to
scroll position** — pinned sections, scrubbed timelines, parallax, progress, per-line text
reveals. GSAP and all its former Club plugins are free for commercial use now, so there is
no licensing reason to avoid them; the only reason is weight, which is why a single static
section still ships with no animation library at all.

Most designs in this style want at least scroll-triggered reveals. Specify them concretely
— trigger point, stagger, whether they fire once — rather than banning scroll motion by
reflex.

Before specifying any of it, decide per element whether it should animate at all, and
commit to the numbers. The test is how often one visitor sees the motion: a hero entrance
plays once and can take 800ms, while a dropdown they open forty times gets 180ms or
nothing. Then state the four values that decide how it feels — **curve, duration, distance,
and stagger step** — because "smooth animations" specifies none of them and the builder
will pick 300ms ease-in-out for everything. Defaults and the frequency table are in
[references/motion-and-loading.md](references/motion-and-loading.md) §0 and §10; name the
effect from §13 where a term exists, since `origin-aware` cannot be misread and "grows out
of the button" can.

Specify responsive behaviour at **three** widths, not two. The reference corpus usually
jumps straight from phone to desktop, which leaves tablet to chance — and tablet is
exactly where a two-column hero breaks, because the text column gets too cramped to read
well before the grid finally collapses. For every block say what happens at phone
(under ~640px), tablet (~768–1024px), and desktop (~1280px and up): what reorders, what
hides, how the type scale and padding step down, and whether the block needs a
tablet-specific variant. Use `100dvh` rather than `100vh` for full-height sections so
mobile browser chrome does not clip them.

### The quality floor

The reference corpus omits these, and each is cheap. Include the ones that apply, and
leave out the ones that do not — a single static section needs almost none of them.

**Two are not optional at any scope: Layout integrity and Done means.** They are the two
that decide whether the other values reach the screen at all, and they are the two a
builder cannot infer from the rest of the document.

- **Reduced motion.** Any spec with entrance animation or scroll effects states the
  `prefers-reduced-motion: reduce` behaviour: opacity-only transitions, transforms and
  parallax removed. Motion sickness is a real accessibility failure and the fix is two
  lines.
- **Visibility must not depend on the animation working.** When a block rests at
  `opacity: 0` and an entrance animation or an `IntersectionObserver` is the only thing
  that reveals it, the page has a single point of failure — one unparseable declaration
  or an observer that never fires leaves the content invisible with no error anywhere.
  Either keep the resting state visible and animate from a class the script adds, or
  state a fallback that restores full opacity. Then include it in the acceptance
  checklist, because a blank page is the one bug that no amount of visual review
  catches when the reviewer is looking at a screenshot the builder chose.
- **Media weight.** Hero video gets a target file size, a poster frame, and what mobile
  does instead. When you state a page weight budget, sum **every** image that page
  actually renders, including product cards, avatars and reused assets — a budget that
  counts only the hero and the editorial stills will understate a card grid by
  megabytes, and a wrong number is worse than none because it stops anyone checking.
- **Loading strategy per asset.** The defaults are wrong in both directions: the hero
  loads too late and everything below the fold loads too eagerly. Say it explicitly —
  hero gets `fetchpriority="high"` and no lazy attribute because it is the LCP element,
  everything below the fold gets `loading="lazy" decoding="async"`, every lazy image gets
  a reserved aspect box so its arrival does not shove the page, below-fold video gets
  `preload="none"` plus a poster and starts on intersection, and routes split with
  `React.lazy` **only where a route carries a heavy dependency of its own** — splitting a
  text-and-images marketing page adds a round trip to every click and buys nothing. Details in
  [references/motion-and-loading.md](references/motion-and-loading.md).
- **Contrast over media.** Where text sits on top of a photo or video, say how it stays
  readable — scrim, blend mode, or text shadow.
- **Layout integrity.** Six structural bugs recur across every builder because the
  corpus itself gets them wrong, and none of them shows up as an error:
  - **One container and one rhythm, both as primitives.** The gutter string and the
    section-padding string are the two values that decide where every element on the page
    sits, and they are the two most likely to be dropped in full. Define each exactly
    once, as a primitive with enumerated props — a `<Container>` carrying the `mx-auto` +
    `max-w-*` + `px-*` ladder, a `<Section>` carrying the `py-*` ladder — say that every
    top-level block is assembled from the two, and close the `className` override route on
    both exactly as you would for a primitive's colours. Then state each string **once**: a container repeated in a JSX
    example, again as a bullet, and again as a primitive gives a weaker builder three
    versions to choose between, and it will pick one and drop the rest. A prompt that
    names a `pad` or `as` prop without enumerating its values has specified nothing —
    every other primitive in the document gets a value table, and these two own the
    spacing of the entire page. prompt-anatomy §3.4.
  - **One scrollbar.** Never `overflow-x: hidden` on `html`, `body` and `#root` together —
    `hidden` forces `overflow-y` to compute to `auto`, so each of them becomes a scroll
    container and the page gets two visible tracks. Use `overflow-x: clip` on `html`
    alone. It also keeps `position: sticky` working, which `hidden` on `#root` silently
    breaks for every sticky nav, filter bar and ScrollTrigger pin on the site.
  - **Pick the scrollbar's look on purpose, and never hide-and-replace it.** Not every
    site needs a themed scrollbar — most don't — but every site should have a stated
    choice rather than an implied one: native default, slim native (`scrollbar-width:
    thin`), or themed native (`scrollbar-color` recoloured to the token set). Pick from
    the material idea and DENSITY, the same way the scrim gets picked from the direction
    rather than left to the builder. The one banned mechanism is hiding the real
    scrollbar with `::-webkit-scrollbar { display: none }` and drawing a fake one in a
    positioned `div` — Firefox ignores the WebKit selector so the real track comes back
    beside the fake one, which is the actual mechanism behind a page that ships with two
    visible scrollbars. effects-and-type §2.13.1.
  - **Define full-bleed structurally, once.** Sections are full width and the max-width
    container lives *inside* each one. Then no `100vw`, no `w-screen`, and no
    `margin-left: calc(-50vw + 50%)` — all of which measure the viewport including the
    scrollbar and overflow by ~15px on any page that scrolls.
  - **Say which element scrolls, and give every sticky element its offset.** A sticky bar
    under a fixed nav needs `top-[72px] md:top-[88px]` spelled out, and any page without a
    full-bleed hero needs the matching top padding.
  - **Reserve the space a fixed nav occupies.** Content that must clear it gets the
    padding stated once in the shell spec, not per section.
  - **`min-h`, never `h`, on any full-height section.** `h-[100dvh]` or `h-screen` on a
    hero whose content is a stack of more than three rows clips the last row on a short
    laptop — a 1280×800 window is where it shows, and the row that gets cut is usually the
    stat strip or the CTA. Use `min-h-[100dvh]`. Fixed height is correct only for a section
    that genuinely must not scroll, such as a 404.

  Where the details live: the scrollbar and full-bleed bullets in effects-and-type §2.13,
  the two primitives in prompt-anatomy §3.4, the fold rule and the occurrence counts that
  make any of these countable in self-verification §3 and §4.
- **Real states.** Product UI specifies empty, loading, error and first-run, because a
  screen that only works with ideal data is half a screen.
- **Done means.** Close with the structural checks that apply at this scope, one item per
  feature the design actually has, and the count list as a single final item — eight to
  fifteen numbered items for most documents. Write them in two halves,
  because builders differ in whether the thing reading the document can see the page it
  produced. The first half is **observable** — claims that can only be settled by looking
  at the running page at a named width, which is what a builder with a render loop
  (Lovable, Bolt, Replit, an agent with a browser tool) will act on. The second half is
  **countable** — string and occurrence counts in the emitted code, which is the only
  self-check available to a one-shot generator like Google AI Studio Build, and the only
  one that catches a container or a padding string that was never written at all.
  Full protocol, thresholds and the count list: [references/self-verification.md](references/self-verification.md).

  Two habits carry most of the value. Make every item observable or countable, never
  aesthetic — a builder rates its own output *balanced* and *polished* every time, so keep
  only claims a screenshot or a string search settles. And derive the items from **this**
  design's failure surface rather than reusing a fixed list: a checklist inherited from the
  last prompt tests the last prompt's bugs. The one tested build that followed its spec at
  the value level and still came out unusable passed all ten of its own checks, because not
  one of them mentioned a gutter or a gap.

## Step 7 — Deliver

Save the document, show it, then offer the next move in one line: adjust something,
or build it. Do not start building unprompted.

Keep the file free of anything the builder cannot act on. Assumptions you made, demo data
that needs replacing before launch, and notes on what you decided go in the chat reply
beside the file — not inside it. A short list in the reply is where the user will read
them anyway.

If the user asked for a full site and the document is getting unusably long, specify the
shared shell and tokens once at the top and have per-page sections refer back to them by
name. A value should appear exactly once in the prompt.

## Reference files

| File | Read when |
|---|---|
| [references/prompt-anatomy.md](references/prompt-anatomy.md) | Always, before writing — document shapes, block order, specificity bar, prohibitions, voice |
| [references/asset-playbook.md](references/asset-playbook.md) | The design includes any photo, video, 3D object, texture or logo — slot by slot placement, CSS treatment, sourcing |
| [references/ai-asset-generation.md](references/ai-asset-generation.md) | The user generates their own images or video, or asks what kind of image to make — generation prompt anatomy, per-slot recipes, model limits, export ratios |
| [references/effects-and-type.md](references/effects-and-type.md) | Choosing the visual vocabulary — glass and glow recipes, motion timing, font pairings by mood, contrast-first palette generation, scrollbar treatment, token starter |
| [references/motion-and-loading.md](references/motion-and-loading.md) | The design has motion of any kind, or you are deciding on an animation library — whether a thing should animate at all, easing curves, durations, distance, stagger, springs, press feedback, interruptibility, the name for an effect, gesture physics, GSAP and ScrollTrigger recipes, `useGSAP` setup, reduced motion in JS, a visitor-facing motion toggle, lazy loading, what is cheap to animate |
| [references/site-blueprints.md](references/site-blueprints.md) | Deciding the narrative order (§0, any scope above a single section), then anything larger than one section, a redesign, or product UI — beat-to-block mapping, section menus by archetype, routing, redesign framing, app states |
| [references/anti-slop.md](references/anti-slop.md) | Writing the prohibitions block, and any time the worry is that the result will look generated — the tell catalogue, the countable taste invariants, the three consistency locks, and where this material overrules the corpus and where it does not |
| [references/self-verification.md](references/self-verification.md) | Always, when writing the closing `## Done means` block — the two verification channels, the seven structural checks with thresholds, the countable invariant list, conditional checks by feature |

## Failure modes

| Symptom | Cause |
|---|---|
| The file opens with meta-commentary instead of the spec | Assumptions, "you said", and swap-before-launch notes belong in the chat reply. The file is one unbroken instruction to build. |
| Output reads like a brief, not a spec | Adjectives left where values belong. Every property gets a number. |
| Builder puts an image in the wrong place | An asset was named without a placement and a z-index. |
| Design comes back generic | No prohibitions, and invented-generic copy instead of specific copy. |
| Design looks busy and incoherent | More than one material idea. Pick one. |
| User loses patience during questions | More than two rounds, or questions whose answers you could have decided. |
| A fresh build gets asked "what's broken about your current site" | Question 6 asked the redesign branch on a request with no existing site. Check Step 1's classification before writing question 6, and ask only the branch that matches it — a build with no URL or screenshot and no word like "redesign" is never the redesign branch. |
| Prompt is enormous and self-contradictory | Values repeated per section instead of defined once in a global block. |
| Facts about the business appear that nobody supplied | Invented claims — customer counts, awards, prices. Ask or leave a marked placeholder. |
| An image is reused under a caption that contradicts it | Reusing one asset at two crops saves a generation and is worth doing, but only where no caption makes a factual claim about the subject. A workshop photo cannot be labelled with a farm's altitude. |
| A token is declared and then never used | Every value defined in the global block should be referenced by name downstream. A declared-then-hand-written value means the next change happens in two places and one gets missed. |
| The built page has two vertical scrollbars, or a horizontal one | `overflow-x: hidden` on `html`/`body`/`#root`, papering over a `100vw` full-bleed element. Fix both: `overflow-x: clip` on `html` alone, and define full-bleed structurally. effects-and-type §2.13. |
| The page has a themed scrollbar in Chrome and a second, plain grey one in Firefox — or the custom scrollbar and the real one both show up in the same browser | The native scrollbar was hidden with `::-webkit-scrollbar { display: none }` and a JS-driven `div` drawn over it, instead of recolouring the real one. Firefox ignores the WebKit selector, so its native track never disappears; even in Chromium the hide selector routinely targets the wrong ancestor and the real track comes back beside the fake one. Use `scrollbar-color` / `scrollbar-width` on the real scrollbar — never hide-and-replace. effects-and-type §2.13.1. |
| A marquee drifts left and snaps back instead of looping | The track is narrower than its container. Container `flex overflow-hidden`, each group `min-w-full shrink-0`, each group animating `-100%` of its own width, and the duration derived from group width rather than shared with another marquee. effects-and-type §2.9. |
| A button or badge renders as a blank rectangle | A primitive's colours were overridden through `className`. Two utilities of equal specificity resolve by stylesheet order, and the loser is invisible. Give the primitive a `tone` prop. prompt-anatomy §3.4. |
| Sticky headers, filter bars or pinned sections do nothing | An ancestor with `overflow-x: hidden` became the nearest scroll container. Also check that every sticky element was given an explicit `top` offset. |
| A white or black box appears around a blended image | `mix-blend-*` was isolated by a GSAP or Framer reveal on an ancestor setting `opacity` and `will-change`. Move the animation off the ancestor chain, or use a real alpha channel. asset-playbook §8.21. |
| Every builder produces different, mostly wrong imagery | The asset row carried a generation prompt with no subject test and no fallback, so each builder improvised its own reading. Builders do generate images — the variance is in *what* they produce, not in whether they can. Step 5. |
| A video was specified and a still shipped instead | The asset table read as an errand for the user and offered a sourcing fallback of equal weight, so the most expensive asset took the cheapest branch. Make the generation prompt imperative with a target path, give the video its own build step, and require the builder to report substitutions. Step 5. |
| Nine sections, four of which restate the same claim in different type sizes | Sections were picked from the archetype menu without a narrative beat to serve. Fix the sequence in Step 3 first, write the beat beside each section, and cut every section that serves none. |
| The design is competent, on-brief, and says nothing about this particular company | The differentiator was never asked for, so the copy had nothing true and specific to be built from. Step 2, question 2. |
| Two buttons compete for the same attention on every section | No single primary action was established, so CTA hierarchy was decided per section. Step 2, question 2. |
| Features are argued before the visitor has accepted the problem | Cold-traffic order was not applied, or warm-traffic order was applied to cold traffic. Step 3. |
| An hour goes into references with nothing decided | No filter on the mood board. Every choice maps to one of the three adjectives or it is dropped. Step 4. |
| Every heading and button starts at the viewport's left edge, with a band of dead space on the right | The container primitive was never created, so nothing carries `mx-auto` or the `px-*` gutter. Define it once with enumerated props and give the closing block a count invariant so its absence is countable. self-verification §4. |
| Sections butt into each other and one block's link row overlaps the next block's eyebrow | The section-padding string was dropped in full. Same cause and same fix as the gutter: one `<Section>` primitive, stated once, counted in the closing block. |
| The builder reported every check passing on a page that is visibly broken | The checklist was inherited from the previous prompt, so it tested the previous prompt's bugs. Derive the items from this design's failure surface, and include the countable half for builders that cannot see the page. self-verification §1 and §4. |
| A prompt names a `pad`, `size` or `as` prop and the built component ignores it | A prop was named without a value table. Enumerate every accepted value and its class string, or do not give the primitive the prop. prompt-anatomy §3.4. |
| A hero's bottom row is clipped by the fold on a laptop | `h-[100dvh]` on a section whose content is a tall stack. Use `min-h-[100dvh]`. self-verification §3, item 5. |
| The hero content is jammed against the bottom edge and the button is half cut off | `justify-end` with only a bottom pad. The stack needs an explicit top offset clearing the nav *and* a bottom offset, budgeted against the ~570px a 1280×800 viewport actually leaves. prompt-anatomy §3.5. |
| A quarter of the page between the last button and the footer is empty | Two adjacent blocks on the same tone each taking the full section pad, which sums to 256px with no edge or colour change inside it. Give the second `pt-0`, or change the tone at the join. prompt-anatomy §3.5. |
| Cards in a grid have their text pressed to the bottom with a void above it | `aspect-[…]` on a card that holds text, which sets a height the content cannot fill. Ratios belong to media wells; text cards use `p-6` plus `h-full`. prompt-anatomy §3.5. |
| A card grid reads as merged into one panel, and each card individually still feels sparse | Internal padding exceeded the external gap — a card's own `p-8` is larger than the `gap-4` separating it from its neighbours, so there is more air inside each box than between the boxes. Keep internal padding at or below the external gap; `p-6` is the floor for content cards. prompt-anatomy §3.5. |
| Every section on a long page feels the same weight, and nothing feels like the important one | Section padding was copied at one value down the whole page instead of weighted by role. Give the hero and the primary-proof section the top of the padding ladder or above it; let a connective section sit at the low end. prompt-anatomy §3.5. |
| A card or sidebar module looks right full-width and breaks the moment it is reused in a narrower column | A viewport media query was used for a component's own breakpoint instead of a container query, so the component never learns its actual box is narrow even though the viewport is still wide. Use `container-type: inline-size` and `@container` on components; reserve `sm:`/`md:`/`lg:` for the page shell. prompt-anatomy §3.6. |
| Clicking a nav link shows a blank page, or the old page, before the new one arrives | Navigation was staged by a keyed outlet, a split route, or entrance animations waiting on an `IntersectionObserver`. At most one of the three, and the arriving route paints its first viewport already visible. site-blueprints §3.2, motion-and-loading §8. |
| A food, travel or fashion page explains itself with small icons and shows the product only in a gallery further down | The medium is backwards. Where the assets table holds six or more photographs of the product, the first section describing it shows it. anti-slop §3.8. |
| The footer is four columns of links that all appear in the nav, and it is the largest quiet area on the site | Ft3 (index columns) on a site with too few pages to need it. Below about eight pages, drop to Ft1, Ft2, Ft4, Ft6 or Ft8 and put the facts the visitor came for in one wide row. site-blueprints §1.13. |
| Every site this skill produces gets the same footer — wordmark and tagline left, two link columns right, hairline, copyright row | An archetype was never chosen by ID, so it defaulted to Ft3 with nothing to fill it — the exact shape site-blueprints §1.13 flags as the most reliable AI-footer tell. Step 3 now requires naming the archetype (Ft1–Ft8) before writing the page. Naming Ft3 on purpose, for a genuine docs root, is fine; getting it by default is the bug. |
| Every value in the spec landed and the page still reads as AI-made | The decoration layer. The builder added eyebrows above every heading, a `Scroll` cue, `001 · Capabilities`, a middot between every pair, em-dashes throughout. None of it is a bug, so nothing catches it. anti-slop §1, and take the prohibition lines from §3 and §4. |
| Every section opens with the same small uppercase label, and the page has one rhythm from top to bottom | No eyebrow cap. At most one per three sections, counted against an `<Eyebrow>` primitive rather than a class substring. anti-slop §3.2. |
| Eight sections and four of them are the same left-image/right-text row | No layout-family cap. No family twice, four families minimum across eight sections, at most two consecutive split-text/image rows. anti-slop §3.3. |
| Testimonials from Jane Doe at Acme, and copy that promises to elevate and unleash | Copy tells. Invented names and brands have to sound real, filler verbs are banned, and every visible string gets read back once before shipping. anti-slop §5. |
| The accent colour changes in section 7, or pill buttons sit in a sharp-cornered layout | The token block was written and then a later section hand-wrote something adjacent to it. One theme, one accent, one radius system, locked. anti-slop §6. |
| A CTA label wraps to two lines, or a white button carries a white label | Neither is visible in the code. Both are `## Done means` items at 1280px, and the button one is prompt-anatomy §3.4's blank-rectangle bug wearing a different costume. anti-slop §7. |
| The hero has seven stacked text elements and the CTA is below the fold | Hero stack discipline, not geometry. Four text elements maximum; the tagline, trust strip and pricing teaser move to their own sections. anti-slop §3.5. |
| Every premium-consumer brief comes back cream, brass and espresso | The default reach for that archetype. Rotate to a different palette family and do not repeat one twice in a row. effects-and-type §1. |
| A button label is technically a different hex from its fill but still unreadable, or a badge's text disappears against its own chip | A pairing was assumed rather than solved — white-on-accent chosen by habit instead of checked against that specific fill's lightness. Solve each role's lightness against its actual pairings in OKLCH before the palette is final, and record the result as a contrast contract. effects-and-type §1.1. |
| The palette matches the brief's mood perfectly and the page still reads as low-contrast or washed out | The hue family was chosen correctly but no lightness was solved against a floor — a valid mood pick with unchecked lightness. Mood selects the hue; §1.1's contrast-first generation, not the hue choice, is what makes the result legible. effects-and-type §1.1. |
| A new badge, hover state or disabled control introduced late in the build breaks contrast even though the rest of the page passes | The new pairing was never checked against the contrast contract — every later colour usage has to reuse an existing contract pairing or get solved before shipping, the same discipline as the theme/accent/radius locks. effects-and-type §1.1. |
| An italic accent word loses its descender | House display leading of `0.9` or tighter against the corpus's signature italic serif word. `leading-[1.1]` minimum plus `pb-1`. effects-and-type §4.1. |
| The direction was right and the result is either tamer or louder than intended | Magnitude was never set. VARIANCE / MOTION / DENSITY in Step 4, each cashed out into class strings: MOTION above 4 must actually move, VARIANCE above 4 rules out a centred hero, DENSITY picks the section-padding ladder. |
