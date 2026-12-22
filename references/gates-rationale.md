# Why the gates, the categories and the pre-flight are shaped this way

Load triggers: a gate verdict or a pre-flight item is disputed; onboarding a new operator to the gates; the placement of a pre-flight item is questioned

**When to load:** read when a gate verdict or a pre-flight item is
disputed, when onboarding a new operator to the gates, or when the
placement of a pre-flight item is questioned. Rationale only: every rule
these paragraphs explain is stated in SKILL.md, and nothing here adds a
rule or relaxes one. Part of the `ai-citation-outreach` skill (CC BY 4.0 — Eoghan Henn and contributors).

## The failure the gates prevent

The failure this skill exists to prevent: a list built by ranking on
citation volume and filtering on page type and a brand-mention flag was
handed over, and most of its rows failed review — competitors, pages naming
no providers, dead or redirecting URLs, a database whose own search
already returned the brand, a list scoped to a region the brand does not
serve (the full table is in `references/qualification-gates.md`). None
of these is visible in the citation data; every one is visible after one
fetch.

## Ranking is not qualifying

A metric that ranks candidates is routinely mistaken for one that
qualifies them, because the ranking is quantitative and arrives first.
Where the output is a list somebody will spend money acting on, the
qualifying tests belong in the pipeline that produces the list —
otherwise they are performed by the recipient, during review, on work
already delivered.

**Why the host classes come off before ranking.** In a diffuse pull the
ranking metric selects for unpitchable sources by construction: the
most-cited page in a category is usually a ministry FAQ, a statute, a
scientific database or an encyclopaedia, and beneath those sit the
competitors. Ranking on volume alone therefore spends the whole examine
budget on rows that can never reach a hand-off.

## Gate 1 — resolve to the 200 variant

Trackers emit whatever string the model produced — trailing-slash
variants, http, outdated paths — and a pitch that names a URL the
editor's own site redirects reads as careless.

## Gate 2 — classify the publisher from its homepage

A rival will not add you to their buyer's guide, and asking marks the
brand as naive.

## Gate 3 — the page must name at least one provider

This is also the tell for spun or generic listicles: a long "Top N
companies" article naming zero recognisable companies is filler, not
an editorial placement.

**The third outcome, `harder`.** A binary pass/fail throws away pages cited hundreds of times that a
small addition would win.

## Gate 4 — the brand must not already be on the page

**Dated editions.** The engines may be citing a superseded edition the brand is absent from
while the live one already lists it.

## Gate 5 — scope must match

A brand pitched onto an "accredited providers" list it does not qualify
for costs more than no pitch.

**Use-case suitability.** Category match is a statement about the page; suitability is a
statement about the product in the page's situation.

## Gate 6 — discover the route, then sort

The article reads the same whether inclusion is earned, submitted or
bought; the business model is in the footer.

## Gate 7 — re-check liveness on the hand-off day

Sites die and pages move between the pull and the delivery; the
recipient discovers this on the first click and discounts the whole
list.

## Why gates 1–5 run in order

Each later gate costs more than the one before it.

## Why the categories are routed in that order

**Every category is outreach.** Mixing the instruments produces pitches sent to sales departments and
registration forms answered with press releases.

**Directory listing.** Rows of this kind get written up as editorial pitches when nobody
looked for the form.

**Editorial, the fallback.** A pitch asks a stranger for a favour; a form, a programme or a rate
card is a transaction the publisher already wants, and where both exist
the transaction converts while a pitch to a publisher that sells
placement reads as not having looked.

## Why the relationship track is opt-in

For an operator whose asset is goodwill — a maintainer of an openly
developed project, anyone whose standing rests on people choosing to
write about them — those pages are the warmest contacts in the pull.

**No correction asks.** An unsolicited correction from the article's subject reads as
complaining and costs the relationship the track exists to build.

**Queued thank-yous are a separate opt-in.** Operators often prefer to thank personally, and a queued thank-you
turns a gesture into an obligation.

## Composition claims and as-of figures

The failure these two honesty rules close is not invention but a
checkable fact stated at a confidence or a permanence the evidence does
not carry.

## Why the pre-flight sits where it does

**Item 19, the carried-forward figure.** The reason is the part that does not transfer by itself: a prep block
written by the same pipeline, to spare the next run the derivation,
reads as settled work precisely because of who wrote it, so it is the
input least likely to be checked and the one most likely to have gone
stale.

**Why there is a checklist at all.** Rules read during drafting are not reliably followed during drafting.

**Why content items run before the build.** A checklist placed after the expensive step gets run after it, and
every catch then costs a rebuild.

## The source landscape table — why it ships

A recipient learns as much from where citations cannot be earned as from
where they can: "a fifth of what the engines cite for your buying
questions is public bodies and scientific publishing, and no outreach will
ever move it" reframes the whole programme, and it is the part of the
hand-off non-specialists engage with first.

## The backlog gate — why it throttles rather than reports

A backlog that is only reported grows every cycle while each run
correctly says so, until the sender imposes the throttle the method
should have carried. And the row budget the gate reads is set from the
sender's throughput because, in one-person outreach, the sending is the
narrowest stage: sizing the research stage to its own capacity fills the
queue in front of the sender and stops the line.

## Absence claims — why the instrument decides

The failure shape: a fetch tool asked about a page answers that the
brand is not mentioned while the page links to it; a connector's table
rendering of a sheet shows fewer rows than the sheet holds, and the row
reported missing is one the operator edited that week. The false
negative is usually the more interesting reading, which is why it gets
promoted instead of checked.
