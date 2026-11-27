# Worked example — a 10-row pull to a 3-row hand-off

**When to load:** read when onboarding a new operator (so they can see
what a hand-off looks like before the first run) or when a row's verdict
is disputed (to compare the disputed row against a settled case). Part
of the `ai-citation-outreach` skill (CC BY 4.0 — Eoghan Henn and contributors).

Load triggers: onboarding a new operator; a row's verdict is disputed

Everything here is invented. "Example Co" is a sector-neutral placeholder
and every domain uses the reserved `.example` top-level domain. The point
is the shape of the evidence, not the content.

## Config extract

```yaml
operator:
  shape: shop
  brand: Example Co
  brand_aliases: [Example Co, Example Company Ltd, ExCo, ExampleBox]
  domains: [example-co.example]
scope:
  market_presence: [Country A, Country B]   # what gate 5 reads
  markets: [Country A]                      # what the prompt set covers
  categories_in_scope: [Product X]
  categories_out_of_scope: [Product Y (adjacent)]
  accreditations:
    - name: Standard S conformity
      register_url: https://standard-s.example/register
      status: verified
competitors:
  definition: sells Product X to business customers
pipeline:
  handoff_rows_max: 3
  examine_rows_max: 10
```

## The pull, ranked (after branded-prompt exclusion and own-domain removal)

| Rank | cited_url_raw | citations | engines | prompts | brand-mention ratio |
|------|---------------|-----------|---------|---------|---------------------|
| 1 | `http://rival-one.example/product-x` | 41 | 3 | 6 | 0.00 |
| 2 | `https://industry-guide.example/best-product-x-suppliers` | 37 | 3 | 5 | 0.05 |
| 3 | `https://top-lists.example/top-11-product-x-companies` | 29 | 2 | 4 | 0.00 |
| 4 | `https://register.example/search?q=product+x` | 24 | 2 | 3 | 0.00 |
| 5 | `https://regional-portal.example/product-x-suppliers-region-z` | 19 | 2 | 3 | 0.00 |
| 6 | `https://marketplace.example/category/product-x` | 18 | 3 | 4 | 0.00 |
| 7 | `https://dead-site.example/product-x-comparison` | 15 | 1 | 2 | 0.00 |
| 8 | `https://news-mag.example/product-x-market-trends` | 12 | 2 | 2 | 0.00 |
| 9 | `https://association.example/members` | 11 | 2 | 3 | 0.00 |
| 10 | `https://howto-blog.example/how-to-choose-product-x` | 9 | 1 | 2 | 0.00 |

Note that the brand-mention ratio is 0.00 on nine rows. On the tracker's
reading, the brand is absent from nine pages. Two of those nine turn out
to already list it.

## Walking the gates

### Row 1 — `rival-one.example`

- gate1: `http://rival-one.example/product-x` → `https://rival-one.example/product-x` (200, 1 hop — http→https)
- gate2: **FAIL** — vendor; homepage sells Product X to business customers, matches the competitor definition.
- Registry: `failed-gate-2`, re-examination: never. Exclusion list: domain added, reason "competitor".

### Row 2 — `industry-guide.example`

- gate1: `…/best-product-x-suppliers` → `…/best-product-x-suppliers/` (200, 1 hop — trailing-slash 301). Target recorded with the slash.
- gate2: independent trade publication; about page describes an editorial team, an advertising page exists but the guide carries no sponsorship label.
- gate3: names 8 suppliers in a numbered list with one paragraph each.
- gate4: absent — searched 4 aliases in text and link targets.
- gate5: geo — page states "suppliers serving Country A and Country B", config matches; category — Product X; standard — none required; accreditation — n/a.
- gate6-route: footer link "Advertise" opened — a display-banner rate card only; no sponsored or featured position in the guides, no listing form, no partner programme. Recorded as `none advertised` for a route onto the list (a banner rate card is not a way onto a ranking), with the ad page's URL kept in the cell.
- gate6: **editorial** — the fallback, licensed by that route cell: bylined author, editor address on masthead.
- **Survivor.**

### Row 3 — `top-lists.example`

- gate1: 200, 0 hops.
- gate2: content site; homepage is a grid of "Top N" pages across unrelated sectors, no about page, no imprint.
- gate3: **FAIL** — a 3,000-word "Top 11 Product X Companies" page whose entries are "Company 1: a leading provider…" through "Company 11"; zero recognisable names in text; the only logos are in an image.
- Registry: `failed-gate-3`, re-examination: never (publisher type added to exclusions: content farm).

### Row 4 — `register.example`

- gate1: 200, 0 hops; page is a search form with no rendered list.
- gate2: public register operated by a standards body; not a vendor.
- gate3: **FAIL for the URL** — database entry point, no list on the page. Routed for a gate 6 structural assessment.
- gate4 (database search, run because a structural route exists): **PRESENT** as "Example Company Ltd" — the register lists legal entities.
- Outcome: no outreach. Recorded under open questions: "register entry is under the legal-entity name only; check whether the entry can carry the trading name — entity-disambiguation item for the operator's structured-data work."

### Row 5 — `regional-portal.example`

- gate1: 200, 0 hops.
- gate2: regional business portal; not a vendor.
- gate3: names 6 suppliers in a table.
- gate4: absent.
- gate5: **FAIL** — geo: page is "suppliers in Region Z"; Region Z is in Country C, which is not in config's `market_presence` (the test is presence, not the prompt set). Sibling page for Country A checked: none exists.
- Registry: `failed-gate-5`, re-examination: only if scope changes.

### Row 6 — `marketplace.example`

- gate1: 200, 0 hops.
- gate2: marketplace — homepage invites suppliers to "list your products"; the category page reads like a buyer's guide but the listings are supplier-submitted. Passes (not a competitor, not an excluded type).
- gate3: names 14 suppliers as listing cards with text names.
- gate4: absent — searched 4 aliases.
- gate5: geo — marketplace serves Country A; category — Product X; standard — listings filterable by Standard S, brand's conformity verified on `standard-s.example/register` as "Example Company Ltd, certificate S-0000"; accreditation — verified.
- gate6-route: homepage footer links "List your products" (form, free tier and a paid "featured" tier at a published monthly price) and "Advertise" (media kit) — both opened and recorded.
- gate6: **directory listing** — the "List your products" form is the advertised route, free tier, requires company registration number and certificate number; the featured tier is recorded in the row with its price and falls outside this operator's `paid_placement` ceiling, so the free listing is the instrument. Liveness: newest supplier listing dated inside the configured window (a quarter), so the form is still producing entries.
- **Survivor.**

### Row 7 — `dead-site.example`

- gate1: **FAIL** — connection refused on the pull date; re-tried on the hand-off day, still unreachable.
- Registry: `failed-gate-1`, re-examination: after three cycles.

### Row 8 — `news-mag.example`

- gate1: 200, 0 hops.
- gate2: trade news magazine; editorial team, imprint present.
- gate3: names 3 companies in a "market leaders" paragraph.
- gate4: **PRESENT** as "ExampleBox" (product name) in the second sentence of that paragraph, unlinked. The tracker's flag said 0.00 because the citing answers named the two companies mentioned first.
- Outcome: no outreach. Recorded as a prominence item: "mentioned by product name only, unlinked; candidate for a naming/link correction request, which is a different instrument from a pitch."

### Row 9 — `association.example`

- gate1: 200, 0 hops.
- gate2: industry association; primary function is membership and standards advocacy; it does not sell Product X.
- gate3: names 40+ members in an alphabetical list.
- gate4: absent — searched 4 aliases.
- gate5: geo — association covers Country A; category — Product X suppliers are a member class; standard — n/a; accreditation — membership requires Standard S conformity, verified (see row 6).
- gate6-route: footer link "Join" → membership page with terms (annual fee, application review); no rate card, no listing form.
- gate6: **partnership** — inclusion requires membership; the "Join" page states terms rather than a price for a position.
- **Survivor.** No pitch drafted; a brief for the owner.

### Row 10 — `howto-blog.example`

- gate1: 200, 0 hops.
- gate2: independent blog by a practitioner; sells a course, not Product X.
- gate3: names 4 suppliers in a "tools I recommend" section.
- gate4: absent.
- gate5: **FAIL** — standard: the section is explicitly "suppliers of Product X, Variant Q"; Example Co sells Variant R only (confirmed against config's category list, which does not include Variant Q).
- Registry: `failed-gate-5`, re-examination: if the product range changes.

## The hand-off table (3 rows)

| nr | target_url | domain | category | citation_evidence | gate_results | contact_or_route | draft | status | feedback |
|----|------------|--------|----------|-------------------|--------------|------------------|-------|--------|----------|
| 1 | `https://industry-guide.example/best-product-x-suppliers/` | industry-guide.example | editorial | 37 citations, 3 engines, 5 prompts ("best product x suppliers country a", "product x supplier comparison", …), window 30d | g1: 301→200 (slash) · g2: trade publication, editorial team · g3: 8 suppliers, numbered list · g4: absent (4 aliases) · g5: geo A+B match, cat X, std n/a, accr n/a | Bylined author (name on page); editorial address on masthead — verified on site | Editorial pitch (below) | NEW | |
| 2 | `https://marketplace.example/category/product-x` | marketplace.example | directory listing | 18 citations, 3 engines, 4 prompts, window 30d | g1: 200 · g2: marketplace, supplier-submitted listings · g3: 14 suppliers · g4: absent · g5: geo A, cat X, Standard S verified on register (S-0000) | "List your products" form — URL, free tier, needs registration no. + certificate no.; featured tier priced, outside ceiling | Directory-listing action note (below) | NEW | |
| 3 | `https://association.example/members` | association.example | partnership | 11 citations, 2 engines, 3 prompts, window 30d | g1: 200 · g2: association, non-vendor · g3: 40+ members · g4: absent · g5: geo A, member class matches, Standard S verified | Membership office, "Join" page; annual fee stated; owner decides | Partnership brief (below) | NEW | |

Seven rows failed, each with its gate and its evidence in the registry.
The three survivors have three different instruments, and only one of
them is a pitch.

**Two things about the shape of this table.** It is shown here in the
operator's own view, with the `citation_evidence` and `gate_results`
columns visible so the walk-through can be followed end to end; the
client-facing sheet keeps those cells in the registry and carries
`difficulty` and `pitch_angles` instead (`references/categorise-draft-deliver.md`).
And this operator signs their own outreach, so `pipeline.handoff_format`
is `drafts` and the three messages below are finished — the default for a
team that writes in its own voice is three to five pitch angles per row,
not a letter.

## The three drafts

**Row 1 — editorial pitch** (signer: the shop owner; voice from the
operator's samples)

```text
Subject: Best Product X suppliers — one addition for Country B readers

Hi <author name>,

I came across your guide "Best Product X suppliers" while looking into
how buyers compare options across Country A and Country B. The
per-supplier delivery notes are the most useful part — most lists skip
them.

Example Co makes Product X (Variant R) and ships to both countries from
Country A. It might fit the list because none of the eight suppliers
on it offers Variant R with Standard S conformity to Country B
buyers, and your intro says that combination is what readers ask for.

Happy to send a short description and images in your format, or a
sample if that helps you judge it. No worries if it doesn't fit.

<Owner name>
Example Co — example-co.example
```

Every claim traces to a fetch or to config: the eight suppliers and
their variants were read from the page; the intro's statement was
quoted from the page; Standard S conformity is verified on the register;
the sample is a confirmed offer.

**Row 2 — directory-listing action note** (the structural template, mechanism: directory submission)

```text
Target: https://marketplace.example/category/product-x
Mechanism: directory submission ("List your products"), free tier; featured tier priced per month, outside ceiling — recorded, not taken
Where: https://marketplace.example/suppliers/apply
Liveness: newest supplier listing dated inside the window (a quarter)
Required by the doc: company registration number, Standard S certificate
  number, one product page per variant, logo 400×400
Observed in the section: 14 supplier cards, all with the fields above
  and a one-line description — doc and entries agree
Proposed entry: Example Co — Product X, Variant R, Standard S certified,
  ships to Country A and B — link to example-co.example/product-x
Why it surfaced: 18 citations across 3 engines for 4 discovery prompts
Owner: whoever administers Example Co's listings
```

**Row 3 — partnership brief**

```text
Target: https://association.example/members
Route: membership
Terms found: annual fee stated on the Join page; application reviewed
  by the membership committee; Standard S conformity required (verified)
Contact: membership office, address on the Join page
Why it surfaced: 11 citations across 2 engines for 3 discovery prompts;
  the member list is cited as a source for "reputable suppliers"
Open questions for the owner: fee vs. expected value; whether members
  receive a profile page (a citable URL) or only a name in the list
Recommended: pursue if a profile page is included — one line in a list
  is a weak citation target
```

## What the next cycle reads

Suppose the owner's feedback column after two weeks says:

- Row 1: "sent Tuesday, no reply yet" (status left as NEW) → inferred
  SENT, flagged as inferred; carried forward.
- Row 2: "done, listing live" (status PLACED) → closed; the registry
  records the live listing URL.
- Row 3: "too expensive for now" (status PARKED) → parked; the reason
  goes into the registry, and the sync notes that partnership rows
  should carry the fee in the hand-off table's route cell so the owner
  can park them without opening the brief. That is a delivery-format
  tightening, not a gate change, and it is logged as an observation
  against the skill rather than absorbed silently.
