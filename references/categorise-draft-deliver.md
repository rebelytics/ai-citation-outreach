# Categorise, draft, deliver, record, sync

**When to load:** read before categorising survivors (gate 6), again at
delivery (step 7), and at the start of the next cycle for the feedback
sync (step 8). Part of the `ai-citation-outreach` skill (CC BY 4.0 — Eoghan Henn and contributors).

Load triggers: categorising survivors at gate 6; the collection questions for a redistributable artefact; drafting pitch angles or drafts; delivery (step 7); the feedback sync at the start of the next cycle (step 8); building the owned-surface action list; running the owned-asset track

Contents: routing rules (the five categories, in order) and the dormant
state · instruments per category · contact route verification · pitch
angles · drafting rules, draft length per channel, and templates · the
structural instrument and the contribution document · collections, the
four questions and the re-scope outcome · directory-listing
submissions and the rendered preview · the owned-surface action list · the owned-asset track · the hand-off table,
prose-versus-evidence, carry-forward from what was delivered, per-market
pool membership, the close-out, and the rules that apply to every row ·
the registry with its three dated fields, its coverage, current-state lines and never-contact-twice ·
feedback sync and the cited-prompts check on placed rows.

---

## Routing rules — gate 6

**This list is the category vocabulary for the whole skill.** SKILL.md,
the instruments table, the `category` column and the registry all use
these names and no others. Every category is outreach — a register
correction, a rate-card enquiry and a pitch differ in instrument, not in
kind — so "not outreach" is never written in the column.

Run the route discovery step first (`references/qualification-gates.md`,
gate 6): the publisher's homepage links matched against the route
vocabulary, every hit opened, the route and any published price written
into the row's `gate6-route` cell. Then ask five questions of each
survivor, in order. The first "yes" decides the category, and what was
**found on the site** always outranks what was **read into the page**.

1. **Is inclusion mechanical — a mirror of data the brand controls
   elsewhere — and is the mechanism still producing entries?** A data
   feed the site ingests, a listing that mirrors a public register or a
   product feed, a "claim your profile" control over an entry that
   already exists, a store or dealer locator, an open-source package
   index or awesome-list **that is still converting submissions into
   entries**. The existence of a contribution process is not the test;
   read acceptance throughput against queue depth over the window in
   config — the structural liveness check under gate 6 in
   `references/qualification-gates.md` says exactly what to read. →
   **Structural** where the route is live; **Dormant** where throughput is
   at or near zero against a deep queue (below).
2. **Does the publisher advertise a listing route?** A "list your
   company", "get listed", "submit", "add your listing" route on a
   directory or catalogue the publisher maintains — free or freemium,
   reviewed or not — where the door is a form the site itself points to.
   Some of these say outright that listings are free while the site's
   best-of rankings are editorial and not for sale; both routes are then
   recorded and the listing is taken first — unless gate 4's index search
   found the brand already listed, in which case the submission row is
   dropped and the curated selection is the row
   (`references/qualification-gates.md`, gate 4, the publisher that
   harvests and curates). A listing or marketplace row carries the
   reachability check (same file, gate 6) before it is written.
   → **Directory listing.**
3. **Does the publisher sell the position?** A labelled sponsored row, a
   rate card, a media kit with published prices, a "featured" or
   "promoted" tier on a comparison page, a publisher network whose pages
   carry "includes paid placements". → **Paid placement**, with the
   published price and its unit in the row. Where config
   (`pipeline.paid_placement`) says the operator will not pay, or the
   price exceeds the ceiling, the row keeps the price as a finding and
   falls through to the next question that answers yes; the hand-off says
   the paid route exists and why it was not taken.
4. **Does inclusion depend on a commercial or membership relationship?**
   Association member lists, partner programmes and partner directories,
   affiliate comparison tables, certification-body partner pages,
   reseller lists, a sponsored "recommended providers" block with no
   published price. Tell: the site's "partner / become a member /
   affiliate" page states terms rather than prices. → **Partnership.**
5. **Otherwise: does a named or findable editor curate the list?** An
   independent guide, comparison, round-up, buyer's guide, tool directory
   with editorial selection, a trade-magazine feature — **and the route
   discovery recorded `none advertised`**. → **Editorial.** This is the
   fallback, not the default: it is what remains when the site offers no
   transaction.

Where a page mixes them (an editorial guide with an embedded partner
block, an editorial ranking beside a sold row), route by the part the
brand would join, and record the other route in the row so the recipient
sees the choice. Where none applies — no editor, no terms, no form — the
row is held in the registry as "no route found" with the open question,
and is not handed over.

**Why the order matters.** A listing form, a rate card or a partner
programme is a transaction the publisher has already decided it wants; a
pitch asks a stranger for a favour. Where both exist, the transaction
converts and the pitch mostly does not, and a pitch sent to a publisher
that sells placement reads as not having looked. Checking for the
mechanical route first also catches the case where the brand can simply
add or correct itself.

**Dormant — the parked routing state.** A mechanical route whose
liveness check found throughput at or near zero against a queue in the
hundreds is neither dropped nor worked. It is not dropped, because the
venue may resume and the brand's absence from it is still a finding; it
is not worked, because a submission joins a queue that has absorbed
hundreds of arrivals and produced no acceptances in the window. So:
record the row in the registry's dormant section with the throughput and
queue figures, their window and the date they were read; prepare the
submission only where the marginal cost is already sunk (the fork and
branch exist, the form is half-filled); spend no further research,
drafting or follow-up time on it; and re-check the ratio before any later
effort — throughput resuming is the only thing that moves the row back to
structural. Where a dormant row appears in the hand-off at all (because
the submission was already prepared), `category` says `dormant` and
`what_it_is` carries the ratio in one sentence, so the recipient does
not act on it as a live route. Star count, a recent commit and a
polished contribution guide do not overrule the ratio; they are the
signals a corpse can still show.

## Instruments per category

| Category | Instrument | Owner (by operator shape) | What the pipeline hands over |
|----------|-----------|---------------------------|------------------------------|
| Structural | A listing, registration or data-feed action through the channel the venue prescribes | The recipient team, who obtain what they need from inside the brand | The form, profile or contribution URL, the prescribed channel, the fields it needs, what the brand's entry should say in the format the section's live entries use, any feed or schema requirement, and the liveness evidence with its window |
| Directory listing | A submission through the route the site advertises | The recipient team | The submission URL, its fields, whether the listing is free or tiered, what the entry should say in the format of the live entries, and any editorial route that sits beside it |
| Paid placement | A purchase decision, then a rate-card enquiry or order | Whoever holds the budget for the operator — for a client engagement, the client, never the consultant | The published price with its unit and the page it was found on, the config ceiling it was read against, the audience the placement reaches, a one-paragraph brief, no pitch draft |
| Partnership | A commercial conversation | Whoever signs contracts for the operator — for a client engagement, the client, never the consultant | The terms found (fee, membership, commission, requirements), the contact route, a one-paragraph brief, no pitch draft |
| Editorial | A pitch to the editor | Shop: the owner or signer. OSS: the maintainer. Client: the client's contact sends; the consultant drafts | The named author of the cited page (byline) and the verified contact route with its character limit where capped, and the row's pitch angles — or a finished draft where config asks for one |
| Dormant | None until throughput resumes | Nobody — the row is parked in the registry | The liveness ratio with its window and read date; the prepared submission only where it already existed; a re-check date |

Only editorial rows get pitch angles or a draft. Partnership and
paid-placement rows get a brief; structural and directory-listing rows
get an action note; dormant rows get a registry entry. Drafting a pitch
for a partnership or paid row wastes the draft and, worse, sends a
persuasion message to a sales inbox that replies with a price list.

## Contact route verification

For editorial rows, find the editor from the target's own pages —
byline, masthead, about, contact, imprint — and record where the route
was found. A contact found only through third-party search is marked
"verify before send"; it is not a verified route. Prefer the named
author of the cited page over a generic editorial address; prefer a
generic editorial address over a contact form; use social channels only
where the operator has said they will use them.

**Pull the byline on every editorial row, from the page itself.** Not
from the site's masthead, not from a guess about the publication's house
style, and never asserted as absent without having looked: "no named
author" is a claim about the page, and a wrong one is caught on the
recipient's first click. Authors sit under the headline, at the foot of
the article, in an author box beside it, in the `article:author` or
JSON-LD metadata — check all four before writing "editorial team". Where
the row folds several sibling pages, pull the byline for each: one
publisher's articles often have different authors, and the whole point of
a named author is that it is the person who can add the line.

---

## Pitch angles — the default hand-off

An outreach team writes in its own voice. Handed a finished letter, they
either rewrite it or ignore the row, and either way the drafting effort
is thrown away; handed a set of hooks, they act. So the default
deliverable per editorial row is **three to five pitch angles**, not a
draft. Drafts are opt-in — produce them only where
`pipeline.handoff_format` says `drafts`, or where the operator asks in
the moment.

**Order the angles safest first, most creative last.**

1. **Safest** — an addition the page already has a slot for: a missing
   entry in a list it already runs, a row in a comparison table, a link
   in a paragraph that names the category but no provider.
2. **Middle** — an improvement the page visibly wants: an updated figure,
   a missing variant, a correction the editor would want anyway.
3. **Creative** — a data piece built from the brand's own order or
   customer-service data, an expert quote from someone inside the brand,
   a contributed section, an ongoing partnership or content
   collaboration.

**Every angle names the concrete hook on the cited page** — the section,
the table, the sentence, the claim it attaches to. "They have a
comparison table with four suppliers and no one offering X" is an angle;
"offer them a guest post" is not. An angle that could be sent to any page
on the list is not an angle, it is a template.

**Every angle ends with a `Needs:` line** — what the recipient must
obtain from inside the brand before they can send it: a figure from
analytics, sign-off from legal, a product sample, fifteen minutes with a
named expert, an export from customer service. This is the line that
turns a hook into a task, and it is what makes structural and
hard-to-pitch rows actionable by a team that does not itself hold the
data.

**At least one data-driven angle per row is required.** Aggregated,
anonymised data the brand already holds — what customers actually order,
what first-time buyers ask, what customer service is asked most often,
seasonal patterns in the category — is the one thing the brand has that
no competitor and no editor can get elsewhere, and it is consistently the
angle recipients pick up first. A set of angles with no data angle in it
has not been finished.

**Angle-level rules**, each of which generalises across the whole sheet:

- **Never disclose how the target was found.** No "we saw you cited in
  AI answers", no "you came up in our AI visibility data", no offer to
  tell the editor about their AI performance. The reason for contact is
  the page and its readers, full stop. The discovery method is the
  operator's method, it is not interesting to the editor, and it invites
  the one reply nobody wants — "so you only wrote because a tool told you
  to".
- **Price-comparison angles are conditional on a data check.** An angle
  that assumes the brand wins on price must say so as a condition —
  `only if the price check holds for the products the page lists`. A
  multi-brand retailer routinely loses a bare price comparison to a
  single-brand specialist, and an angle that walks the recipient into
  that is worse than no angle.
- **Group-internal facts are never pitch material.** Shared ownership
  between two brands, a sister company's data, an internal roadmap,
  anything true inside the group but not public. It is not the agent's
  call to make a corporate structure public in an outreach angle, and the
  operator will strike it.
- **No process limitations in client-facing text.** "Could not be read
  without accepting the site's cookies", "the fetcher was blocked", "we
  were unable to verify" belong nowhere in a hand-off. Either do the
  check — the answer is often in the page source — or ask the operator to
  do the one thing you cannot. Shipping the limitation asks the recipient
  to finish the work and tells them how it was done at the same time.

## Drafting rules

Drafts are the opt-in form of the hand-off (see the pitch angles above);
where they are produced, the honesty rules in SKILL.md apply to every
one, restated here as a checklist because this is the file open when
drafting. The honesty rules apply to pitch angles too — an angle is a
draft's first sentence.

- No fabricated familiarity with the publication.
- No invented metrics.
- Composition claims ("plain Markdown", "no dependencies") checked
  against the artefact or qualified.
- Every live figure (stars, installs, subscribers, version) with its
  as-of in the sentence.
- One specific reason the target's readers gain, naming the page.
- The signer's voice — load the operator's voice or style-profile
  skill if one exists; otherwise match samples collected at
  intake.
- Only confirmed offers.
- Disclose any prior relationship plainly (a competitor product the brand
  resells, a previous contact, a past listing that was removed).
- The target's language, from config; the register (formal/informal) the
  target's own pages use.
- Short. A pitch is one screen on a phone; roughly 120–180 words in
  most languages — and never longer than the channel named in the row
  can carry (next section).

### Draft length follows the channel named in the row

The channel chosen at gate 6 and recorded in `contact_or_route` sets a
hard limit on the draft, and the limit is written into the row beside
the channel at authoring time — it is knowable then, and it is already
one column to the left. A draft that cannot be sent as written is
discovered by whoever tries to send it, and what they improvise to fit
drops precisely the part the gates added: the short version written at
the keyboard keeps the personal hook and loses the reader-gain clause.

So, where a row's channel is capped, the **short version is the primary
draft**. The long version, where one is useful, is an optional second
field for the uncapped fallback channel — never the reverse. The short
form keeps **one concrete reader-gain clause** — the output of gates 3
to 5, the one specific thing the recipient's readers get — ahead of any
personal opener; that clause is the first thing cut under pressure, and
it is the reason the row exists.

| Channel | Limit at last check |
|---|---|
| LinkedIn connection-request note | around 300 characters |
| LinkedIn message or InMail | much longer; a few thousand characters |
| X direct message | capped; the cap differs by account tier |
| Email | uncapped |

Re-check the limit of the channel in hand rather than trusting this
table's age — platforms move these numbers without notice — and record
the limit that was checked in the row, not the one remembered. Where a
row names two channels ("LinkedIn or email"), the draft fits the tighter
one and the row says which.

### Editorial pitch template

```text
Subject: <page title or list name> — one addition for <readers/audience>

<Greeting by name where known.>

I came across your <page type> "<page title>" while looking into <the
topic the page covers>. <One sentence on what the list does well, only
if true and specific.>

<Brand> is <one line of what it is, in the signer's words>. It would
fit the list because <the one specific reader gain — a market the list
lacks, a variant nobody on it offers, a capability the page says
matters>.

<The offer, if one applies: a sample, a demo, a maintainer to answer
questions, an expert quote, data.>

If it's useful I can send <what — a short description, images, a
comparison entry in your format>. No worries if it doesn't fit.

<Signer, role, brand, link>
```

Never claim: readership, that the brand is "the leading" anything, that
competitors on the list are worse, that the addition will help the
page's rankings or AI visibility, or that the signer is a long-time
reader.

### Partnership and paid-placement brief template

```text
Target: <resolved URL> (<domain>)
Route: <membership | partner programme | sponsored block | affiliate | sponsored row | media-kit placement>
Terms found: <fee / commission / requirements, with the page they were found on>
Published price: <amount, currency, unit (per month / placement / year), page found on — paid placement only>
Config ceiling: <pipeline.paid_placement value it was read against — paid placement only>
Contact: <role and route, where found>
Why it surfaced: cited for <prompts> on <engines>, <count> citations in <window>
Open questions for the owner: <cost vs. expected value, eligibility, exclusivity>
Recommended: <pursue | park | decline> — <one line>
```

### Structural and directory-listing action note template

```text
Target: <resolved URL> (<domain>)
Mechanism: <registration form | directory submission | claim profile | data feed | package index | contribution PR | issue form | register mirror>
Where: <URL of the form, profile, feed spec or contribution guide>
Liveness: <merged n, listing-file commits n, open n, opened n, in <window>; or newest entry <date>>
Required by the doc: <fields, verification, schema, review process — and the doc's date against the listing's>
Observed in the section: <what the neighbouring entries actually do, from a counted sample>
Proposed entry: <name, one-line description, category, link — in the format the section's live entries use>
Why it surfaced: cited for <prompts> on <engines>, <count> citations in <window>
Owner: <who administers listings>
```

**Name the prescribed channel, then check the document against what
the venue actually does.** Before the instrument on a structural row is
named:

1. **Read the contribution document** — contributing guide, submission
   rules, form instructions — for the channel it prescribes, and name
   *that* channel as the instrument. A list that forbids pull requests
   and wants an issue form is common, and some warn that a pull request
   earns an interaction restriction; submitting the wrong way is worse
   than not submitting.
2. **Date the document against the listing.** Read its last-modified
   date against the listing file's. A document materially older than the
   listing — a founding-day file under a listing that has had dozens of
   commits since — is evidence of original intent, not of current
   practice.
3. **Identify the contribution shape the document describes** — content
   vendored into the repository, an external link, a form submission, a
   feed — and whether the row is that shape. A document can be current
   and still be about something else: a template for in-repository
   entries governs nothing about the external-link entries the row would
   sit among.
4. **Sample the target section's existing entries and count** before
   conforming to any stated requirement. Where the document and the
   entries disagree, conform to the entries and say so in the submission
   body; where they agree, the document's format is the safer one. The
   reviewer compares the submission with the neighbours it will sit
   between, not with the guide — and a template no live entry follows,
   in a category the guide does not list, is not a requirement.
5. **Record both** — the document's requirements and the observed entry
   format — in the registry per list, so the next submission to the same
   list does not re-derive them.
6. **Never restructure the product itself** — repository layout,
   documentation headings, licence notices — to satisfy a directory's
   stated template without first confirming the template is enforced on
   the entries it reaches. It is expensive, a declined submission does
   not undo it, and it is the correction ask the honesty rules forbid,
   pointed inward.

For an open-source operator a structural row is often a pull request or
an issue against a curated list, or a package-index metadata fix; the
action note names the file, the prescribed channel and the observed
entry format. And a row whose gate-4 search found the brand already in
the listing file is not a structural row at all — it takes the
"Listed in" disposal route (`references/qualification-gates.md`, gate 4).

### Collections — inclusion in a redistributable pack

Applies only where the operator's product is a redistributable
artefact — a package, a plugin, a template, a theme, a skill — that
other people bundle and install as a unit. In every other case ignore
this section. A **collection** is a pack people install wholesale; being
in one is not a mention, it is distribution: the product arrives on the
reader's machine with the pack. That is a different mechanism from a
list that names it or a directory that links it, with a different
qualification, and a programme whose categories only describe mentions
will rank a widely-installed collection as just another big list, or
miss it. The row is categorised `structural` with `collection` named in
`what_it_is`.

**Qualify on the contribution document plus merge throughput, never on
stars.** The liveness check and the route-state checks under gate 6
(`references/qualification-gates.md`) apply as written; the queue-depth
and closed-door reads matter most here, because the largest packs are
often documented shut. Then four questions, all answerable before a line
of work, in this order:

1. **Can the destination express this artefact's activation model?**
   Read the pack's hooks, loader and any injected meta-document before
   anything else. A pack that selects entries on demand — by matching
   the user's words against each entry's description — cannot carry an
   always-on artefact: there is no moment at which the user asks for it,
   and its description ends up describing a subject rather than an
   occasion. Where the pack has one ambient slot (a hook-injected file,
   a config instruction) it is usually already occupied. A **no here
   means a different artefact** — a section in whatever is already
   ambient there, or nothing — **not a smaller one.**
2. **Licence compatibility and attribution precedent.** What licence
   does the host require of contributions, does it conflict with the
   artefact's own, and does any existing entry in the pack carry
   third-party attribution? No precedent means the ask is novel and is
   **put to the maintainer** — one message asking whether a metadata
   block retaining source and licence is acceptable, and whether a
   linked entry is preferred to a vendored copy — never assumed.
3. **Staleness cost.** The operator's release cadence against the host's
   merge latency. A weekly release into a pack that merges quarterly
   ships a frozen copy permanently, and for a product whose premise is
   that it keeps itself current a frozen copy argues against the
   product.
4. **Who the inclusion credits.** Installs of the pack count as installs
   of the pack; a user who likes the entry stars the repository they
   installed from. Where the operator's goal metric lives on the
   operator's own repository, inclusion can grow the host and not the
   operator — unless attribution is prominent, which is exactly what
   question 2 found the pack does not do.

**Distribution through someone else's artefact is a trade, not a gift:**
the operator exchanges licence terms, release cadence and attribution
for the host's audience, and reach measures only what is received. A
route that is live, documented and high-throughput can still be the
wrong trade.

**Four outcomes, not two.** The questions resolve to **proceed**,
**drop**, **re-scope the artefact**, or — from question 1 — **a
different artefact**. Re-scope: when a question fails on size, licence
or cadence, those costs attach to the payload being shipped, not to the
channel, so ask whether a smaller, purpose-written edition passes
before dropping the row — an edition carrying only the stable method
has a release cadence a pack can absorb, fits the pack's size range,
and can carry its canonical-source pointer under the pack's own
cross-reference rule. **Record which artefact the row refers to** (the
full product or the edition), because a dropped row and a re-scoped
row look identical in the registry and the next cycle cannot tell them
apart.

**Relicensing check, before any material is offered under a licence
other than its own.** Read the repository's contributor grant (the
contributing file's licence clause) and the git history of the specific
files. A permissive licence on the host says what recipients may do; it
says nothing about what the operator may do with other people's
contributions. Text written by outside contributors under the
operator's licence cannot be relicensed by condensing it; an edition
**written fresh from the method** carries only the operator's own text.
The difference is invisible in the output and decisive in law, and it
is a fact in a file, not an inference from authorship.

### Directory-listing submissions — the preview is what gets published

A listing form that renders a preview is two artefacts, and the one that
gets published is the preview. Platforms generate or infer content the
operator never wrote — an FAQ filled in after approval, a sample output
inferred from a table in the demo text, a summary rewritten from an
uploaded package — and it appears under the operator's name. Before a
directory-listing row is handed over or submitted:

1. **Supply every field the platform would otherwise generate**, FAQ
   included. A field left blank becomes the platform's claim about the
   product.
2. **Read the rendered listing preview, not the form**, and name in the
   row anything in it the operator did not write.
3. **Where a package upload auto-populates fields** (name, summary,
   permissions, limitations), upload the package first and fill the
   rest after it; where the package is not ready, list the fields to
   re-check after the upload in the action note.

---

## Owned-surface action list — cited domains the operator publishes on

**Built in the host-class pre-pass, from the group roster's
`publishing_control` domains** (`references/intake-and-config.md`). For
each cited URL on such a domain: its citation count, and whether what the
operator wants surfaced is on the page, by a literal match over the raw
bytes (an absence names the instrument, as every absence does). No gates
— there is nobody to qualify — and ordered by citations like any other
candidate. It ships beside the targets and the source landscape table,
and the run summary names its top entry.

An exclusion written to stop the operator pitching itself also stops it
publishing, because both start from "this domain is ours". Classify by
what can be done with a domain, not by who owns it: a page the operator
controls that the engines already cite is usually the cheapest action in
the whole pull — no pitch, no queue, no reply to wait for.

## Owned-asset track — the operator's own asset as the reason to contact

**The input is the operator's asset, not citation data.** Where the
operator lists, features or monitors people or organisations in an asset
of its own — a directory, an index, a dataset — and opted in at intake,
the track's rows are the entries whose subjects the operator wants a
relationship with. Intake records the asset, the trigger, the offer and
the success measures (`references/intake-and-config.md`); without that
record the track does not run. Gates 1–6 do not apply, since the target
is the entry's subject rather than a page an editor owns.

**An asset creates a reason to talk to someone; it never starts the
conversation.** An asset whose only contact route is people finding their
own entry has no activation step, so the track supplies one: one message
per listed person or organisation, sent when the recorded trigger fires
(usually the entry going live), never a sequence.

**The entry is the opener, and its own data or history is the offer.**
The message names the entry and links to it, fetched live on the send
day, and offers the one thing the entry carries: its data, a route to
correct it, the history the operator recorded for it. Where that history
comes from the operator's own product, the message says so; the offer is
then a demonstration too, and does not pretend otherwise.

The gates that carry over unchanged:

- **One contact per person** — the registry's contact log holds every
  person and organisation the track reached, with entry, date and reply,
  and is checked before each send (never-contact-twice).
- **A concrete, confirmed offer** — only what intake recorded as existing.
- **No invented reach figures** — no audience, traffic or subscriber
  number for the asset that the operator has not supplied and verified,
  and every live figure with its as-of (SKILL.md, honesty rules).

**Success measures are fixed before launch** — replies, corrections to
entries, links to the entries, sign-ups, whichever intake named — and
each cycle's summary reports against those and no others; a measure
picked after the results arrive measures whatever happened to move.
Track rows go on a sheet of their own with the status and feedback
columns of the targets table, never mixed into it.

For example (invented): a public index of municipal swimming pools that
records each pool's published timetable messages each pool manager once,
when the pool's entry goes live, offering the log of timetable changes
the index has recorded for that pool and a link to correct the entry.

---

## The hand-off table

**The first hand-off is an interview.** Expect it to come back marked up,
and read the marks as questions the intake failed to ask rather than as
corrections to individual rows. Almost every correction an operator makes
to a first hand-off is a **config value** — which markets count, which
failures they want kept visible, what they will and will not say to a
publisher, what the sheet may disclose, what shape the deliverable takes.
So: treat each correction as a rule for the **whole sheet**, apply it to
every row before returning the next version, and **write the answer back
into the config file** with the cycle it came from. A correction fixed
only where it was raised will be raised again on the next row, and the
operator will conclude the pipeline does not learn — which, if the config
was not updated, is true.

The deliverable is two things: the **targets table** below, and the
**source landscape** from the host-class pre-pass (SKILL.md step 3) as
its own sheet. The landscape is not an appendix; for a reader who is new
to this it is the part that explains what the targets are and are not.

One targets table per cycle, fixed columns, in this order. A sheet the
operator can edit is the usual form; a markdown table or CSV mirrors it
in the workspace. Quote every field when writing CSV — an unquoted comma
inside a field shifts the row silently, and a row-count check passes it.

| Column | Content |
|--------|---------|
| `nr` | Row number in this cycle |
| `target_url` | The resolved 200 variant from gate 1 |
| `domain` | Registrable domain |
| `category` | structural / directory listing / paid placement / partnership / editorial (the routing vocabulary above, no other names) — or `dormant`, only where a prepared submission is being handed over with its ratio |
| `difficulty` | Empty for a normal row; `harder` where gate 3 kept the row with a named instrument. A plain text label — see the layout rules below |
| `what_it_is` | One line: what the page is, what it lists, why it matters to the brand's buyers. No citation figures, no gate language (a dormant row's ratio is the one exception, as a sentence) |
| `contact_or_route` | Editorial: the named author of the cited page and the verified route (or "verify before send"), with the channel's character limit where it is capped. Partnership: the person and terms. Structural: the form/feed/profile URL and the channel the contribution document prescribes |
| `pitch_angles` | Three to five angles, safest → creative, each naming the hook on the page and ending in its `Needs:` line. Where config asks for drafts: the draft, fitting the limit of the channel in `contact_or_route`; a long version for an uncapped fallback goes in a second field, never in place of the short one. Partnership: the brief. Structural: the action note |
| `status` | NEW on hand-off; the recipient updates it (SENT / REPLIED / PLACED / DECLINED / NO-REACTION / PARKED). Ship it as a dropdown where the delivery format allows one |
| `feedback` | Free text from the recipient — the pipeline's most valuable input, and the recipient's column alone (see the feedback-loop rule in SKILL.md) |

**Citation evidence and gate results are not columns of this sheet.** The
prompts, engines, counts and window, and the five gate-1–5 evidence
cells, are recorded per row **in the operator's registry** and offered on
request or produced in full when a verdict is disputed. They are not
dropped, they are relocated: a recipient about to act on a row reads them
as noise between them and the hook, and a sheet that leads with its own
methodology gets read as a report rather than a worklist. Where a single
figure genuinely earns its place — "cited on N of your buying prompts" —
put it in `what_it_is` as a sentence, not as an evidence column. **This
is the authoritative statement of the sheet's shape.** An instance whose
recipient wants the cells visible for their own pre-send review — an
operator who reviews the sheet before forwarding it, say — gets them
through a named config option (`pipeline.handoff_gate_cells: visible`)
that appends the five cells after `feedback`, never by adding columns of
its own to the list above; a wrapper that restates this column list
drifts the moment this file is edited.

**Prose quotes only what the row's own evidence carries.** In a row that
mixes generated evidence (the citation cells, the gate cells) with
hand-written prose (`what_it_is`, the angles, the brief), the prose is
the untrusted half and the generated cell beside it is the oracle.
Numbers get typed while a wider working set is on screen — the
publisher's whole footprint in the pool, a raw regex match count, the
candidate list before the cut — and survive into a row scoped more
narrowly, where they read as plausible and carry evidence that does not
support them. So: a count of things named on a page comes from the
gate-3 cell, which has canonicalised aliases (one body under two names is
one provider), never from a raw match count; a citation or retrieval
figure is the one in the row's own citation cell, and where a figure was
computed over a wider set than the row ships — a network's forty pages
against the four in the row — both figures appear, each with its set
named; a figure no evidence cell can produce is removed, not softened;
and every URL named in prose is byte-identical to one in the row's target
column, so a truncated slug that the site happens to redirect cannot ride
in through the prose after gate 1 cleaned the data. The pre-flight
re-derives every figure and URL in the prose from the row's cells before
hand-off, on the source rows, before the sheet is built.

**Three tabs that do not belong in the hand-off:** failed-at-gate,
already-present, and open questions. Failures and present-findings live
in the registry and are summarised in the run note; **open questions are
resolved or dropped, never handed over.** An unresolved candidate is a
question the pipeline asked itself — resolve it (a browser check, the
page source, one more fetch) or drop the row. Handing a reader a tab of
things you could not work out transfers the work and reads as an
unfinished deliverable.

Rows carry forward on the exit condition: a row leaves the table only
when its status is PLACED, DECLINED, or NO-REACTION after the number of
follow-ups in config. NEW rows carry forward untouched — an untouched
row is the most active state there is. A row carried forward unchanged
for three cycles or more is reported in the summary as a capacity
signal, not a target problem.

**Carry-forward is computed from what the recipient received, never from
what the run produced.** The registry keeps three dated fields per row
(below): produced, delivered, sent. The carry-forward hint the run writes
into its own column — "already on the list you received on <date>" — is
computed from the **delivered** field and names the artefact the
recipient actually got (the ticket, the file, the sheet and its date),
not the run's working file, which is always the richer and more recent
record and therefore the one a run reaches for. Where the two disagree,
the working file is wrong about the world. The failure shape: a carry-forward
column computed from the working file marks most of a batch as previously
shared when the tickets the teams received carried a fraction of it, and teams
are told they have already seen a target they were never shown — which invites
"we looked at that already" on exactly the rows most worth a fresh look.
"Contacted", "second approach", "no reply on record" are written only
from the **sent** field, and on a client engagement that field can only
be filled by the client. Where it is empty the row says so and asks
("check what came of the <date> round first"); it does not infer.

**When the hand-off is split per prompt market, membership in the
market's pool is a gate of its own.** A pull made per market and a sheet
made per market must agree: every page on a market's sheet appears in that
market's own pull, asserted mechanically before the build, and the build
fails on any row that does not. None of gates 1–7 tests this — they are
all statements about the page, and a page that resolves, names
providers and lacks the brand can still be one this market's engines
never cite: a path variant of the cited page, the English edition where
the market's prompts cite the German one, a dead local edition whose
sibling in another market is live. The evidence is in the pull, not in
the fetch, and a team handed a target their own market's engines do not
cite cannot move the number their work is measured on even if the
placement succeeds. A row whose page belongs to another market's pool
moves to that market's sheet or is dropped; the URL written into the row
is the pool's own string for that market (`references/data-sources.md`,
deduplication). The check binds only that split. Where intake records a
routing rule on another axis — tabs by the region the publisher writes
for — a row's tab follows the rule, its citation-data cell names the
pull or pulls it came from, and a page cited only in another market's
pull stays on the tab the rule gives it.

**Read status from the feedback column too.** Operators record what they
did in the free-text column and leave the status untouched ("sent this
on Tuesday", "DM'd them"). Infer the status from action language, write
the inferred value into the registry and the new table, and say in the
run summary which statuses were inferred rather than read. Never
silently overwrite an explicit status that disagrees with the notes —
surface the conflict.

**Verify the delivered table by column alignment, not row count.** After
writing or uploading, read it back and check that every row ends in the
feedback column.

**Close-out — cleanup is a step of the run, not a line of its summary.**
Record every intermediate artefact when the run creates it: an import
copy uploaded to a shared drive, a staged file, a superseded draft or
sheet. After the deliverable it served is verified (the read-back above),
delete each one — a trash call on a cloud drive; for local files, request
the delete grant in the same turn where one is needed. Close the list
before the summary is written. The summary may mention cleanup only as
done ("trashed the import copy after verifying the append"), never as an
item for the user: a leftover surfaced in a report reads as information
rather than as unfinished work, and "delete it whenever you like" hands
the run's own chore to the operator.

### Rules that apply to every row on the sheet

- **The recipient owns every row.** Including the structural ones whose
  instrument sits with purchasing, customer service, IT or legal. Never
  label a row with an owner outside the recipient's team: a sheet that
  tells people which rows are not theirs has just handed the work back,
  and those rows end up belonging to nobody. What the row says instead is
  what they **need** from inside the brand — the `Needs:` line does this
  work, and it is the difference between "this is purchasing's job" and
  "this takes a dealer-list correction from purchasing; here is what to
  ask for".
- **Every referenced page carries its own URL, in the row.** A row that
  folds several pages of one publisher ("a mention in both articles",
  "three guides on this site") is unreadable without them: the reader
  cannot check the claim, cannot see which article the angle attaches to,
  and cannot send anything. One URL per referenced page, labelled.
- **A translated edition is one target, not two.** Before treating two
  language versions as separate rows, check: identical structure and
  section order, the same publication or update dates, the same author,
  and translation markers ("translated by", a source-article link, a
  language switcher pointing at the other). Where they match, it is one
  publisher decision and one contact — fold them into one row with both
  URLs. Pitching an "addition to the French edition" of an article that
  is a translation of the German original tells the editor you did not
  read either.
- **Group-owned domains are never targets.** Those the operator can
  publish on go to the owned-surface action list instead (below). Check every candidate
  against the group roster in config before it reaches the sheet, and
  re-check any database or reference domain that reads as suspiciously
  independent — the roster is routinely incomplete in exactly that
  direction.

### Layout — the sheet has to be readable, not just correct

- **Fit row heights to the content.** A pitch-angles cell is several
  lines; a sheet whose rows are all one line tall hides most of the
  deliverable behind a truncation, and the reader concludes the rows are
  thin.
- **No colour fill for `harder` rows.** The label in the `difficulty`
  column says it. Colour on a subset of rows reads as a warning and makes
  the sheet look like a status report.
- **Spell names out.** Where a row was found in two data sources, name
  both providers rather than writing "both"; where a column could hold an
  abbreviation nobody outside the run knows, write the words.
- **Combine the landscape shares into one figure per class** on the
  client-facing landscape sheet, rather than a column per tool. The
  per-platform split and its prompt-set caveat belong in the run summary
  (`references/data-sources.md`); on the sheet, two columns of different
  percentages invite a comparison of the tools instead of a reading of
  the landscape.

### When the table is forwarded — design the return path into it

The table assumes the recipient edits it. In a client engagement they
usually do not: the contact forwards it to country teams, agencies or
whoever owns the market, and every edit lands in a copy the operator
never sees. Two cycles of that and the feedback sync has nothing to read,
so no rejection ever maps to a gate and the pipeline cannot learn —
while the only signal that arrives is second-hand and unattributable
("they didn't find the quality that high"), which names no row and
tightens no config.

Every hand-off that will be passed onward therefore carries its own
return path, decided before delivery, not after:

1. **A named feedback owner**, one person on the recipient's side, agreed
   at intake and recorded in config (`pipeline.feedback_owner`). Not a
   team, not a distribution list — a name, with the date they agreed to
   it.
2. **A fillable status and feedback column**, plus an explicit
   instruction on the file's first sheet or first rows: what to fill in,
   what the values mean, and by when. The instruction is part of the
   deliverable, not part of the covering message, because the covering
   message is what gets dropped when the file is forwarded.
3. **A shared location rather than an attachment.** A link to one file
   everyone edits survives forwarding; an attached copy forks at the
   first hop. Where the recipient insists on attachments, set a **dated
   check-in** at which the operator pulls the file back and reconciles it,
   and put that date in the summary.
4. **No feedback is a finding.** At the next cycle, if the columns are
   empty, record "no feedback received" explicitly in the run summary
   with the return path that was in place. Ask the operator for any
   second-hand reasons they heard, map each to the gate it would
   implicate, and label those mappings **unverified** — they are
   hypotheses, so they may inform what the next cycle examines but never
   tighten config the way a row-level rejection does. What is not
   allowed is skipping the sync silently, which reads as "no problems".

---

## The registry and the never-contact-twice rule

The registry is the pipeline's memory and the operator's property. One
per operator; for a client engagement, one per client, never merged,
never carried into another client's run by memory or by a shared file.
It contains contact people and rejection reasons, so it is confidential
by construction — it does not ship with the skill and it is not shared
between operators.

The registry opens with a **coverage line**: the date it was seeded and
what the seeding covered — the operator's account on each forge queried,
the sent-mail search terms used, the operator's own recollection. The
first-run seeding step in `references/intake-and-config.md` writes it;
every never-contact-twice verdict quotes it.

Sections:

- **Prior contacts** — everything the operator submitted, pitched or was
  listed on before the pipeline existed, seeded at the first run with
  dates and current state. For a forge submission the state is read from
  the pulls endpoint (`merged` is its own field), never inferred from a
  search result's open/closed `state`: a "closed" submission recorded as
  a failure on that basis has turned out to be merged and live.
- **Targets** — every URL ever handed over, with cycle, category, status
  history and feedback, **plus the citation evidence, the five gate
  cells and the route cell that do not travel on the client sheet**. This
  is where a disputed verdict is answered from, so the cells are written
  here every cycle whether or not anyone asks for them. Three dated
  fields per row record three different events with three different
  witnesses, and are never collapsed into one:
  - `produced` — date and run that generated the row;
  - `delivered` — date, channel and artefact identifier of what the
    recipient actually received (the ticket, the shared file, the sheet
    name); empty until the run has seen the delivery happen or the
    recipient has confirmed it;
  - `sent` — date, by whom, through which channel, with what outcome;
    on a client engagement written only from what the client reports.
  Carry-forward reads `delivered`; "contacted" reads `sent`; `produced`
  licenses neither. A row whose `delivered` and `sent` history is unknown
  is **un-actionable until it arrives**, not merely unverified — the row
  says "check what came of the earlier round" and waits.
- **Failed at gate** — every candidate that failed gates 1–5, with the
  gate, the evidence and the date, plus the re-examination window per
  failure class (dead site: re-check after a few cycles; competitor:
  never; scope mismatch: only if config's scope changes).
- **Already present** — every gate-4 present finding with the alias,
  the position and the date, and whether it has been collected into the
  operator's "Listed in" or equivalent section (with the date it was
  verified live), and for a harvested index the reachability finding
  (terms queried, match, rank, the binding lever). Not a target list: a
  page here is never re-surfaced as a submission.
- **Dormant** — structural routes whose liveness check found throughput
  at or near zero against a deep queue: the figures with their window and
  read date, whether a submission was prepared, and the re-check date.
- **Per-list contribution notes** — for each repository-backed list or
  directory submitted to: the channel the contribution document
  prescribes, the document's date against the listing's, and the entry
  format observed in the target section.
- **Exclusions** — domains and publisher types never to contact, each
  with its reason and the cycle it was added.
- **Qualified, not yet handed over** — survivors beyond the hand-off cap.
- **Open questions** — rows with no route found, disputed verdicts. An
  operator-side section only: open questions are resolved or dropped
  before delivery and never become a tab of the hand-off.
- **Contacted** — the send log: date, channel, signer, which draft,
  outcome. It is the `sent` field in list form, and the only section that
  licenses the word "contacted" anywhere in a hand-off.

**Settled history may be stated bare; current state may not.** A line
recording what happened — a submission merged on a date, a URL contacted
— does not rot. A line asserting how a third party or a system is now —
account activity, maintainer presence, queue depth, merge throughput,
"abandoned", "absent", "dormant", a published price, a live system's
configuration such as the run's own schedule — is a measurement with an
expiry. It carries the date it was measured and the instrument, and is
re-measured before it carries a verdict or is reported: write
`maintainer: no public account events (forge events API, <date>)`, not
`the maintainer has no public activity`. Anything asserting the
configuration of a live system the run can query — a schedule, a
connector's state, a quota, a permission — is re-read from that system
before it is reported, every time, because the query is one call and
always cheaper than the correction. An unchecked to-do in a state file is
a current-state claim too: it asserts the state, that the state is wrong
and that nobody has fixed it. So a to-do whose precondition is checkable
names the check, not the conclusion. The failure shape: a present-tense
line under a heading that reads like configuration is quoted as a
standing property weeks after it stopped being true, and once it reaches
the operator as an action item it costs an action nobody owes.

**Never contact twice.** Before any row enters the hand-off, check the
registry for the URL, the domain *and* the person. A domain already
contacted for another page is contacted again only as a follow-up in the
same thread, and only if the operator says so. A publisher that declined
is not re-pitched for a sibling page in the next cycle; the decline is
recorded with the reason, and the reason is what the feedback sync
reads. Two pitches from the same brand in a month to the same editor is
the fastest way to be filtered as spam.

**The verdict states the registry's coverage.** A non-match is only as
good as the set it was checked against, and a newly created registry is
empty for a reason that has nothing to do with the world — the operator
has usually been doing their own outreach for months. So the check writes
its coverage beside its verdict: "no prior contact recorded; registry
seeded <date>, covers <forge submissions by the operator's account,
sent-mail terms, operator's recollection>", not a bare pass. Where the
registry carries no seeded history, the check reports **UNVERIFIED**
rather than passing, and the row waits until the seeding step has run.
Every other check in this pipeline fails closed on missing data; this one
otherwise fails open, silently, on the first run — exactly when the
operator is judging whether the pipeline is worth keeping — and the rows
it lets through are work already done: on one first run, two of the
top-priority rows were places the operator had submitted to months
earlier, and the operator caught both, not the check.

---

## Feedback sync — the first step of every cycle

Before pulling new data, read the previous cycle's table.

**Choose the instrument in this order, cheapest first:**

1. **File metadata.** If the table's last-modified time (a drive's
   `modifiedTime`) is at or before the previous delivery's import time,
   record "no edits (instrument: modifiedTime)" and skip the read. A
   change timestamp is a raw instrument, and cheaper than any rendering
   of the content.
2. **A raw CSV export, parsed.** Otherwise export the table as CSV — a
   connector download that requests a CSV export MIME type, or an
   export fetched in-page from the signed-in browser — and parse it.
3. **The browser table view**, only if both fail.

**A document connector's table read is never one of these instruments
whenever the sync will say anything about which rows exist.** A
connector that summarises a spreadsheet for a language model optimises
for readability and may sample: it can declare the sheet's full range,
render fewer rows, and mark nothing as truncated. Where a connector is
used anyway, **compare its declared range with the rendered row count
before reading anything out of it**; a mismatch means the rendering is a
sample, not the sheet. No statement that a row is missing from the
hand-off artefact rests on a connector read (the absence-claim rule in
SKILL.md).

0. **Check that there is a table to read.** Where the hand-off was
   forwarded onward, the copy the operator holds may never have been
   touched. If the status and feedback columns are empty, do not proceed
   as though the cycle produced no problems: record "no feedback
   received" as a finding, name the return path that was in place and
   what failed about it (no named owner, an attachment instead of a
   shared file, a check-in that was never made), fix that for this
   cycle's delivery, and run step 2 against any second-hand reasons the
   operator can supply — marked unverified.
1. **Sync statuses and feedback** into the registry — explicit statuses,
   statuses inferred from the notes (flagged as inferred), and every
   note verbatim. A note that is more than a status is quoted whole,
   never summarised: extraction is lossy toward the question the sync
   came with, and a sync looking for a status finds a status. Every note
   is then asked a second question — **does this say anything about how
   the programme should be run?** A channel dislike, a route preference,
   an effort objection or a "maybe we should instead…" is an operator
   steer: recorded as one in the registry, named in the run summary as a
   question for the operator, and never turned into a standing rule on
   the run's own inference.
2. **Map each rejection to a gate or a config value.** For every row
   the operator rejected, parked or corrected, ask which gate should have
   caught it, or which config value was wrong:
   - "They're a competitor" → gate 2 missed it; check whether the
     competitor definition in config is too narrow, and tighten it.
   - "We're already listed there" → gate 4 missed an alias; add the
     alias to config.
   - "Not our market / not our standard" → gate 5; tighten scope.
   - "Our product doesn't suit what they do" (too heavy for the sport,
     wrong runtime for the platform, the page's audience counts grams or
     runs serverless) → gate 5, use-case item; write the excluded
     activity or environment into `scope.use_cases_excluded` so the next
     run filters the **audience**, not only the row.
   - "Dead link" → gate 7 was skipped or ran too early; fix the process.
   - "They want money" → routed as editorial when it was paid placement
     or partnership; the route discovery step was skipped or its hit was
     not opened, and `pipeline.paid_placement` may be unset.
   - "We already saw that one" / "nobody contacted them" → carry-forward
     was computed from `produced` rather than `delivered`, or "contacted"
     was written without a `sent` entry; rebuild both from the registry's
     three fields and ask the client for the send history.
   - "That page names nobody" → gate 3 passed on an image or a widget.
   - "Wrong tone / wouldn't say that" → drafting voice; collect more
     samples or re-load the voice profile.
   - "I already submitted there" → the registry's coverage was thinner
     than its verdict claimed; extend the seeding and re-run the check
     against the whole sheet.
   - "Couldn't send that, too long" → the draft was written for a
     different channel than the row named; the limit belongs in the row.
   - "That list is dead / my PR has sat there for months" → the structural
     liveness check was skipped or read a single signal; re-read the
     ratio and route the row dormant.
   - "They don't take new entries" / "they turned this exact thing down
     last year" / "we couldn't even comment there" → the route-state
     cell was not written before the row was recommended; read the
     policy, the closed submissions and the control for an outside
     account (`references/qualification-gates.md`, gate 6, route state).
   A rejection that maps to no gate is a candidate for a new gate or a
   new false-positive entry; log it as an observation against this skill
   rather than absorbing it silently.
3. **Fold corrections into method, not only into the row.** Where the
   operator's note contains a *better* version of what the pipeline
   produced — a sharper angle, a rewritten pitch, a different route —
   treat it as a methodology correction: apply it to this cycle's
   drafting and record it in the registry's open-questions section as
   "pattern learned", so it generalises beyond the row it came from.
   Where the correction is really a **config value the intake never
   asked for** — which markets count, what the sheet may disclose, which
   failures to keep visible, what shape the deliverable takes — carry it
   into step 4 and write it into config, then apply it to every row on
   the sheet, not only to the row it was raised against.
4. **Tighten the config** with the changes from step 2, each with a
   one-line reason and the cycle. Edits only tighten; a request to skip
   a gate is declined in the summary with the failure class it prevents.
5. **Report in the run summary:** whether feedback came back at all and
   through which return path, rows synced, statuses inferred, each
   rejection with the gate it mapped to (unverified ones marked as such),
   config edits made, each operator steer as a question, rows carried
   forward for three or more cycles, and the goal metric beside any venue
   ranking metric pulled this cycle, a rank as its delta from the
   previous reading (SKILL.md, cadence).

**A PLACED row is followed to the prompts it was meant to reach.**
Whether the placed page is now cited on the prompts that matter is read
per prompt: a platform's source totals aggregate over the whole prompt
set and cannot say which prompts cite the page. Where a tracker UI
filters prompts by cited URL or domain, that list is the read, and it is
a lower bound — such a view may state no window, can miss a prompt whose
answer cites the page, and its count can differ from the API's. Before
the summary credits a placement with a citation on a named prompt, open
that prompt's answer and find the page in its sources. Record each
target prompt as confirmed in the answer, listed by the filter only, or
not found.

Only after the sync is confirmed written does the run pull new data or
replace the previous cycle's table. A run that overwrites the table
before syncing loses the only feedback channel the pipeline has.
