# The seven qualification gates — operational detail

**When to load:** read when running gate 1 on a cycle's candidates, and
keep it open through gate 6: the route discovery step that opens gate 6
and the structural liveness check are here; the routing questions that
follow discovery are in `references/categorise-draft-deliver.md`. Gate 7
(hand-off-day liveness) is the first item of the pre-flight checklist in
SKILL.md; load this file when one of its re-fetches fails. Part of the `ai-citation-outreach` skill (CC BY 4.0 — Eoghan Henn and contributors).

Load triggers: running gate 1 on a cycle's candidates (kept open through gate 6); route discovery at gate 6; the route-state checks and the deferral read at gate 6; the structural liveness check; the reachability check for a directory, marketplace or index-present row; a hand-off-day re-fetch that fails (gate 7)

Each gate below states what to fetch, what to look at, the pass/fail
criterion, the evidence column to fill, and the false positives that have
been observed. Gates 1–5 run in order and stop at the first failure. The
evidence column is not optional: a row that says "pass" without saying
what was checked cannot be reviewed, and the recipient will re-do the
check themselves — which is the failure this skill exists to prevent.

## Why the gates exist — the recorded failure classes

A hand-off ranked on citation volume loses most of its rows on review.
The reasons, generalised:

| Failure class | Gate that catches it |
|---------------|----------------------|
| Publisher was itself a competitor selling the same service | 2 |
| Page named no providers, so there was no list to join (a long "Top N companies" article naming no recognised company among them) | 3 |
| URL redirected to a trailing-slash variant, returned 404, or the host had gone unreachable since the pull | 1 and 7 |
| Page was a database entry point rather than a list, and the database's own search already returned the brand | 3, then 4 |
| Genuine list, scoped to a region the brand does not serve | 5 |
| Miscellaneous scope and page-type mismatches | 5 |

Every one of these is invisible in the citation data and visible after
one fetch; a build ranking on citation volume, page type and the
tracker's brand-mention flag catches none of the six classes.

---

## Gate 1 — resolve to the 200 variant

**Fetch:** the normalised cited URL, following redirects, recording each
hop and the final status.

**Look at:** the final status code, the final URL, and whether the final
page is the page the citation was about (a redirect to the homepage or a
category page is a soft failure even at 200).

**Pass:** a page returns 200 without a further redirect, **and** its
rendered body is the cited page — the heading or title matches the
citation's subject and the list or article body is there.

**Fail:** 404, 410, 5xx, connection failure, a redirect chain that ends
on the homepage, a soft-404, or a login wall.

**Not verifiable statically:** a third outcome, and not a failure. A bot
challenge, an interstitial, a consent wall or a list rendered entirely
client-side means the static fetch could not judge the page — which is a
statement about the fetch, not about the target. Rows in this state go to
a browser check, not to the registry as gate-1 failures; a heavily cited
page dropped because the fetcher was blocked is the one class of loss the
gates are supposed to prevent, not cause.

**The browser check — three outcomes, and one of them is not yours to
force.** Open the unverifiable rows in a browser tool and expect:

1. **The tool refuses the domain on policy.** Record the row as
   unverifiable with the reason, and leave it in the registry as
   unresolved. Do not work around the refusal.
2. **An interactive bot challenge.** The row is unverifiable. **Never
   bypass it** — not by solving it, not by a different fetcher, not by a
   cached copy presented as the live page. Record it and move on.
3. **The page is readable.** Run gates 2–5 on it as normal, and **expect
   "brand already present" to be a common result** here: the pages that
   defeat a static fetch are disproportionately the interactive
   directories, store locators and database front-ends that already carry
   the brand. A present finding from this route is often the most
   actionable row in the pull — not an outreach target, but a profile
   with one review, a stale entry or a bad ranking position, which routes
   as a structural row.

Before accepting "unverifiable", check whether the answer is in the page
source: a store locator whose data arrives as JSON in the initial payload
is readable without touching the consent layer. A limitation you can
resolve in one more fetch never reaches the hand-off (see the
client-facing-text rule in `references/categorise-draft-deliver.md`).

**The soft-404 test — two signals, not one.** A status code does not
prove a page exists. A client-side application returns 200 and a complete
HTML shell for a URL it has no content for: the navigation, the footer,
the calls to action and the section furniture all render, and only the
main region says the page is gone — often only inside the embedded
application state (`"Page Not Found"`, `statusCode: 404`, a framework
error object) rather than in visible text. A fetch tool that reports
"the page loads" passes it, and so does a human skimming the chrome.

So fail the gate as a soft-404 only when **both** hold:

1. a not-found marker appears in the **rendered main region, the `h1` or
   the document title**, or in the embedded app state that drives them —
   *not* anywhere in the bytes; and
2. the expected body is **absent** — no `h1` matching the citation's
   subject, no list or article content (the thing gate 3 would read).

Both signals are required because the marker alone is not evidence. On a
sample of live, correct pages, the strings "Page not found", "404 — Page
Not Found" and their non-English equivalents appeared in the raw HTML of
roughly one page in fourteen — shipped inside a bundled not-found
component in a framework payload, or in a hidden form field — while the
`h1` matched the cited article perfectly. A marker-only rule dropped four
valid targets out of fifty-six. Conversely the expected-body check alone
misses the shell case, because the shell has plenty of content.

**Dated editions — check for a successor before judging the row.** Where
the URL is one edition of a recurring list (a year in the slug, the
title or the breadcrumb — a legal-directory ranking, an annual "best of",
a yearly award list), probe the same slug with the next year and the
publisher's own index of that list. If a newer edition exists, run gates
3–5 against the **newer** edition and record **both** URLs: the cited,
stale one and the live one. This changes the row's finding, not just its
target. When the brand is absent from the cited edition but present in
the live one, the row is not "get listed" — it is "the engines are
citing a dead edition of a list the brand is already on", which is a
different problem with a different owner, and it is invisible to any
pipeline that judges the cited URL alone.

**Evidence column:** `gate1: <raw url> → <resolved url> (<status>, <hops>
hops); h1 "<heading found>"`; where a newer edition was found, add
`superseded by <live url>`; on failure, the status or `soft-404 (marker in
<where>, no body)` and the date; where the static fetch could not judge
it, `not verifiable statically (<challenge | consent wall | client-side
list>) → browser: <policy-refused | challenge, not bypassed | readable>`.

**Why it fires first:** it costs one request, it removes dead rows before
the expensive gates run, and it fixes the URL every later gate fetches. A
pitch that names a URL the editor's own site redirects reads as careless,
and a trailing-slash 301 is enough for a reviewer to reject the row.

**False positives:**
- A 200 served by a bot-detection page or a consent wall. Check that the
  body contains the expected heading, not just that the status is 200 —
  and route it to "not verifiable statically" above, not to a fail.
- A geo-redirect: the URL resolves differently depending on the fetcher's
  location. Record the variant fetched from the brand's own market.
- A URL that 200s but renders its list client-side. The static fetch is
  what an AI crawler sees; if the list is not in the static HTML, gate 3
  will fail it, and that is the correct finding — the engines cited a
  page whose text they could read, so check whether the citation is to a
  different variant (AMP, print, API) before failing.

---

## Gate 2 — classify the publisher from its homepage

**Fetch:** the site's homepage and, where present, its about, services or
products page and its imprint or legal page.

**Look at:** what the publisher *is* — an independent editorial site, a
trade publication, a vendor, a marketplace, a directory, an association,
a public body, a personal blog, a content farm. Decide from the site's
own self-description and what it sells, not from the tone of the cited
article: a vendor's blog can be indistinguishable from a trade magazine
at the article level.

**Pass:** the publisher does not sell the brand's product or service
category (per the competitor definition in config) and is not on the
exclusion list of publisher types.

**Fail:** the publisher sells the same product or service — a rival with
a content marketing operation. A rival will not add the brand to its own
buyer's guide, and asking marks the operator as not having looked. Also
fail for any excluded publisher type from config.

**Evidence column:** `gate2: <publisher type> — <one-line basis from the
homepage or about page>`; on failure, what it sells.

**False positives and edge cases:**
- **A marketplace that looks editorial.** Marketplaces and comparison
  platforms publish guides that read like independent journalism; the
  homepage reveals that listing is by registration or payment. They
  pass gate 2 — they are not competitors — and are routed at gate 6 as
  structural or partnership, not editorial.
- **A competitor that also publishes guides.** The guide can be excellent
  and the publisher is still a competitor. Fail it. If the guide names a
  product the operator resells or an equivalent from the same
  manufacturer, note it in the registry as market intelligence, not as a
  target.
- **A brand the operator resells or partners with.** Not a competitor
  under most definitions; check config's resold-brand list before failing.
- **An association or public body that also offers the service.** Some
  associations run a certification or consultancy arm. Classify by the
  primary function stated on the homepage; if the cited page is a member
  or provider list, it usually routes to partnership at gate 6.
- **A vendor of an adjacent category.** Not a competitor; whether it is a
  target depends on gate 5 (scope) and gate 6 (does an editor decide the
  list, or is it a partner directory?).

---

## Gate 3 — the page must name at least one provider

**Fetch:** the resolved page, as static HTML (the bytes an AI crawler
reads). Where the platform can return the page content the engine saw,
use that.

**Look at:** whether the page's text names specific providers, products,
tools or organisations of the kind the brand is — as text, not only as
logos in an image, and not only as generic role descriptions ("a
specialist supplier", "your local provider").

**Pass:** at least one recognisable provider is named in the text, and
the naming is structural (a list, a comparison table, a recommended-tools
section, a case study naming a supplier) rather than incidental (one
passing mention in a paragraph about something else).

**Fail:** no providers named; providers named only in images or alt text;
a "Top N" article whose entries are generic descriptions or invented
names; a database or register entry point whose list is behind a search
form or rendered client-side; a page whose only named entity is the
publisher itself.

**Harder — the third outcome.** A binary pass/fail here throws away the
best pages in the pull. A page cited hundreds of times, published by an
independent publisher, in a market the brand serves, which happens to
name no providers or to be a database entry point, is not a dead row: it
is a row whose instrument is something other than "join the list". Keep
it, tag it `difficulty: harder`, and **name the instrument that would
work** — a link added to an existing paragraph, an example paragraph
contributed, an expert quote, a database entry submitted, a section the
publisher has a slot for. The label is the honesty: the recipient is
told this one takes more than a pitch, and decides for themselves.

Keep a row as harder only when all three hold — independent publisher
(gate 2 passed), in market presence (gate 5), heavily cited relative to
the rest of the pull. Otherwise it fails. A "harder" tag on a thin page
is a fail wearing a label, and the recipient will read it that way.

**Evidence column:** `gate3: names <n> providers (<first three>) in
<list/table/section>`; on failure, `names 0 providers — <reason>`; where
the row is kept, `names 0 providers — kept as harder: <instrument>`.
Every gate-3 cell ends with the fetch that produced it (`static HTML`,
`browser`, `platform page content`); a zero count from a tool that
summarises or answers questions about the page is not a finding (the
absence-claim rule in SKILL.md).

**Why the zero-provider test matters:** a page naming nobody has no list
to join, so there is nothing to pitch. It is also the most reliable tell
for spun or AI-generated listicles: a long "Top N companies" page that
manages to name zero real companies was written to rank, not to
recommend, and no editor is maintaining it.

**False positives:**
- **Providers named only in an image or a logo strip.** Fails — the engine
  and the reader cannot read them, and the editor did not write them
  into the list.
- **A page that names providers in an embedded widget** (a partner feed,
  an affiliate comparison block) rather than in the article. Passes
  gate 3 but routes to partnership or structural at gate 6, because the
  editor does not control the block's membership.
- **A database entry point.** The list exists but is not on the page.
  Fail gate 3 for the URL, then assess the database at gate 6 as a
  structural candidate (is there a registration or data-feed route?) —
  and run the database's own search for the brand first, because if the
  brand is already in it the finding is gate 4, not gate 3.
- **A page naming only the brand's competitors' products, not
  companies.** Passes if the products are recognisable and the brand has
  an equivalent; the pitch is a substitution, and gate 5 checks it.

---

## Gate 4 — the brand must not already be on the page

**Fetch:** the same static page as gate 3, plus the database's own search
where gate 3 routed a database candidate, plus — where gate 1 found a
newer edition of a dated list — that edition too, plus the publisher's
harvested index wherever the split case below is triggered.

**Look at:** every brand alias from config — trading name, legal-entity
names, former names, group brands, product and package names, domains —
searched case-insensitively in the page text, link targets and, for a
register, the search results.

**Repository-backed lists — search the live file, not a rendered
summary.** This sub-rule applies only where **the cited URL is itself the
repository or a file in it** — a curated list kept in a repository (an
awesome-list, a registry file, a package index maintained as a file).
Then read the **default branch from the forge's API** — never assume `main`;
a wrong branch name returns a 404 that reads as an empty search, which
reads as "absent" — and search the raw body of the listing file on that
branch. A list of any size is hundreds of kilobytes and the brand's entry
sits on one line; a rendered page or a summary of it truncates. Where the
brand is already in the file, the row is a non-submission whatever else
the list offers: it takes the disposal route below, never a pull request
or an issue.

**A site that names a repository as its source is not that repository.**
Where the cited URL is a website that says it is built from a repository,
gate 4 runs on the cited page. The repository, if it is a candidate at
all, is a separate row with its own gates, its own liveness check and its
own category. The test: a site's claim about its own data source is a
claim, not a join key — substitute one for the other only after
confirming both carry the same entries. The failure shape: the rendered
directory lists the brand verbatim, the repository it names is a
different list without it, and the substitution produces both a false
"absent" and a pitch to add a brand that is already listed.

**A publisher that harvests an index and curates a selection gets two
searches and two findings.** Some publishers run both: an index that
ingests or accepts entries mechanically, and a curated selection beside it
— a best-of page, a featured list, an editor's leaderboard. Gate 4 then
has two answers, and both are recorded. **The trigger is mechanical:** any
publisher whose route discovery (gate 6) finds a submission route, or
whose own copy states a harvested entry count, gets its index searched at
a path built from the operator's namespace — the account or organisation
handle, the package or repository name, the domain — before the row is
written. Where discovery fires after gate 4 has passed on the curated
page, come back to this search; a clean curated page does not excuse it.

- Present on the curated page the brand would join → an ordinary present
  finding, whatever the index holds.
- Present in the index, absent from the curated page → **the row does not
  fail.** Its instrument and its opening line change, from a listing
  request to "you already list us in your directory; consider us for the
  selection" — a stronger and cheaper ask. The submission row is dropped;
  the index entry takes the disposal route below (already-present, "Listed
  in") and the reachability check under gate 6.
- Absent from both → the submission route is the row, routed at gate 6.

The failure shape: gate 4 read as one question about one page turns a
present finding into a drop, and discards the row at the moment it
became easiest to win — or sends a submission to an index that already
carries the brand.

**A directory search proves absence only after a two-query control — a
precondition on the cell.** Before any "absent" read from a directory's
search endpoint, issue the same call with a second, unrelated query and
confirm the results differ: an endpoint that accepts a query parameter
and ignores it returns a populated, plausible page from which the brand
is literally absent. Where the directory publishes an API contract
(`llms.txt`, a docs page), use the documented route rather than the path
that reads like the obvious guess, and name the route in the cell.

**Pass:** none of the aliases appears on the page.

**Fail:** any alias appears. Record *which* alias and *where* (position
in the list, section) — the finding changes what happens next:
- Brand present under its trading name → no outreach. If it is low in the
  list or unlinked, that is a prominence problem to record, not a pitch.
- Brand present only under a legal-entity or former name → an
  entity-disambiguation problem: the engines may not connect the two.
  Record it for the operator's structured-data or naming work; it is not
  an outreach target.
- Brand present as a link to its domain or repository (open-source
  operators) → present.
- Brand present on a **competitor-paid advertorial network** — the same
  ranked round-up syndicated across a cluster of unrelated-looking
  outlets (regional news sites, trade portals, a national title's
  advertorial arm), placed and paid for by a rival, with the brand listed
  in it. Not a placement and not a target: the brand is riding on a page
  someone else bought, and the publisher will sell the position to
  whoever pays next. It is **intelligence** — it tells the operator which
  rival is buying syndicated placement, at what scale, and which outlets
  will take money — and it routes to the competitive-intelligence
  findings, not to outreach. The tell is one body of text under several
  mastheads: search a distinctive sentence across the cluster before
  judging any one of them. Where the brand is listed favourably on such a
  network, say so plainly in the hand-off; it is usually the single
  finding a recipient reacts to fastest.
- Brand absent from the cited edition but **present in the current
  edition** of the same dated list → not an outreach row at all. The
  placement is already earned and the engines are grounding on a dead
  edition. Record both URLs and route it as a citation/indexing finding
  for whoever owns the brand's visibility work, with the live edition's
  URL as the thing to get cited.

**Every "present" finding has a disposal route that is not a message.**
Record it in the registry's already-present section, and where the
operator has a repository, site or profile of their own, collect the
verified pages into a **"Listed in"** or equivalent section there —
every entry checked live before the section is published, and re-checked
before it is edited again. That converts the same rows into standing
social proof on the page every listing sends traffic to, at zero
messages and zero contact budget. This route applies to every operator
shape and is the default outcome of "present".

**The relationship track is in addition to that route, never instead of
it.** For an operator whose asset is goodwill — the open-source column of
the switch table in SKILL.md — a page that already covers the brand is
the warmest contact in the pull, and where the operator opted in at
intake the row may also route to the **relationship track**: a
thank-you and an offer of cooperation, never a correction, attribution or
position-in-the-list ask unless the operator has opted into one. The
track is configuration, not judgement: if config does not enable it, the
row takes the disposal route only. And enabling the track is not
consenting to batched messages — intake asks separately whether the
pipeline should queue thank-yous at all, because operators often prefer
to thank personally and unprompted; where they do, the run surfaces the
coverage in its summary and drafts nothing.

**Evidence column:** `gate4: absent — no literal match for <the alias
strings searched> in <raw HTML | listing file @ <branch> | register
search> via <fetch>` or `gate4: PRESENT as "<matched string>" at
<position> via <fetch> — routed to <prominence | entity | stale-edition |
advertorial-network | relationship | listed-in | drop>`. Where the split
case applies, the cell carries both findings: `gate4: curated <absent |
PRESENT …> via <fetch>; index <absent | PRESENT as "<matched string>">
at <namespace path> via <fetch> — split: <instrument>`. A directory-search
"absent" adds `route <path> (documented | undocumented); control
"<unrelated query>" differs`. An "absent" cell
whose fetch summarised, rendered or answered a question about the page is
not evidence and is removed (the absence-claim rule in SKILL.md).

**Why the tracker's flag cannot decide this gate:** the brand-mention flag
records whether the brand was named in the AI *answers* that cited the
page. A page can list the brand fifth while every citing answer names the
top three. Acting on the flag pitches an editor to add a brand that is
already on the list — the most embarrassing failure the pipeline can
produce, and the one a reviewer finds fastest. One platform's similarly
named field measures the *page* rather than the answer and can prefilter
this gate once it has been controlled; which object a given field measures
is recorded per platform in `references/data-sources.md`, and a field
whose object has not been checked is a hint.

**False positives:**
- A brand alias that is also a common word or another company's name.
  Confirm the match is the brand (link target, context) before failing.
- The brand mentioned in a comment, a sidebar widget or an advertisement
  rather than in the list. Treat as absent from the list but record the
  mention; the pitch can reference it honestly.
- Client-side rendering hiding the list. If gate 3 passed on a
  server-rendered list, this does not apply; if in doubt, fetch a second
  variant.

---

## Gate 5 — scope must match

**Fetch:** nothing new for the basic checks; the page and publisher are
already in hand. For accreditation claims, fetch the scheme's own
register.

**Look at,** in this order, stopping at the first mismatch:

1. **Geography — read market presence, never the prompt set.** Who is the
   list for: a country, a region, a city, "worldwide"? Compare with
   `scope.market_presence` in config — every market the brand actually
   serves — and *not* with the markets the tracked prompts happen to
   cover. The prompt set is a property of the data; a brand trading in
   thirteen markets whose tracker runs two of them still sells in
   thirteen, and judging geography by the prompt set fails in-market
   pages in every market nobody thought to track. A list for a region the
   brand does not serve at all fails, even if the brand could in theory
   deliver there.

   A page scoped **purely to an excluded market** (`scope.markets_excluded`)
   fails too, but differently: record the failure with the exclusion's
   **revisit trigger** attached — `fails: excluded market <X>; revisit if
   <trigger>`. It is a suspended row, not a wrong one, and the note is
   what lets a later cycle pick it up without re-running the pull. A page
   covering an excluded market *among others* the brand serves does not
   fail on geography.
2. **Sector and category.** Is the page about the brand's category, an
   adjacent one, or a parent category where the brand would be a
   marginal entry? Adjacent-category pages fail; parent-category pages
   pass only if the page already lists providers of the brand's kind.
3. **Standard or product definition.** Where the page is scoped to a
   named standard, protocol, licence or product type, the brand must
   match it exactly. "Providers of standard A" is not a list for a
   provider of standard B, however similar.
4. **Accreditation, certification, membership.** Where the page requires
   or implies one ("accredited providers", "certified partners", "members
   of scheme S"), verify the brand's status **on the scheme's own public
   register**, not from the brand's site or the operator's say-so. Record
   the register URL and the entry found. Unverifiable means fail: pitching
   onto an accredited-providers list without the accreditation costs
   reputation with both the publisher and the scheme.
5. **Use-case suitability.** Name the activity or situation the page is
   written for, and state in one line why the operator's product fits
   it — drawing on the physical or practical constraints the page
   itself names: weight, size, temperature, durability, the platform or
   runtime environment a tool must run in. The first four items ask
   whether the page belongs to the brand's category; this one asks
   whether the product would be a credible recommendation in the
   situation the page describes, and only the second decides whether
   a placement would survive the recipient's one-line review. Where the
   page's own text argues against the product — a gram-counting packing
   list for a product sold on durability, a serverless-only guide for a
   daemon — the row **fails** with that sentence as its evidence. Check
   `scope.use_cases_excluded` in config first: an activity the operator
   has already excluded fails without a fresh reading.

**Pass:** all five match, with evidence.

**Prompt drift — a failure of the prompt set, not of the target.** Where
a cluster of gate-5 failures are vendors from a different industry
altogether, look at the prompts that cited them before recording a
cluster of target failures. A prompt whose wording is ambiguous in the
market's language drifts into an adjacent category — a generic word for
"nursery", "starter kit" or "supplies" that reads one way in the
brand's sector and another way in childcare or homeware — and the engines
answer the question the words actually asked. The citations are correct;
the prompt is wrong.

Record these as `gate5: prompt drift — prompt "<text>" pulls <adjacent
industry>` and **report them to whoever owns the tracking strategy**, as
a prompt-authoring finding with the suggested rewording. They do not
count as target failures in the run summary, and they do not go in the
hand-off as rejected rows: a dozen of them says the prompt set needs a
pass, and counting them as outreach failures hides that.

**Evidence column:** `gate5: geo <match/mismatch: page=..., config=...>;
category <...>; standard <...>; accreditation <n/a | verified on
<register> as <entry> | not verifiable>; use-case <activity the page is
for> — <fits because ... | FAILS: "<the page's own sentence>">`.

**False positives:**
- A page whose title says "worldwide" or "best overall" but whose list is
  visibly one country. Judge by the list, not the title.
- **A category match that the page's situation contradicts.** A
  home-office page is in category for a desk-lamp brand; a photography
  studio page in the same category is written for people measuring colour
  accuracy, and the recipient — who knows the lamp's colour rendering —
  rejects it in one line. The use-case item exists for this row.
- A regional page on a publisher that also runs a page for the brand's
  region. The correct target is the sibling page; find it, run it
  through gates 1–4, and hand that over instead.
- A category page listing a mix of the brand's category and adjacent
  ones. Passes if the brand's kind is already represented.
- **The legal-entity-name check on registers.** Registers list legal
  entities, not trading names. Search the register with every alias from
  config before concluding the brand is not on it.

---

## Gate 6 — categorise (summary; detail in the routing reference)

Every survivor is sorted into one of the five categories — **structural**,
**directory listing**, **paid placement**, **partnership**, **editorial**
— and given a named next instrument. The routing rules, the questions
that decide between them, and the instrument per category are in
`references/categorise-draft-deliver.md`. A survivor that cannot be
categorised is not handed over; it is held in the registry with the open
question.

### Route discovery — one fetch per domain, before the sort

**A route is discovered, not inferred.** The category a row belongs to is
a property of the publisher's business model, and the business model is
advertised on the publisher's own site — in the footer and the
navigation, not in the article. A "top 10" list reads exactly the same
whether inclusion is earned, submitted or bought, so a sort made by
reading the cited page defaults to editorial for want of any other
evidence. On one run, adding the step below changed the instrument on
about a quarter of the rows and surfaced published prices and partner
programmes a pitch would never have found; the highest-volume target in
the pull sat behind an advertising publisher and, approached as
editorial, would have been redirected to a rate card.

So, before asking the routing questions, for each surviving domain:

1. **Fetch the publisher's homepage** (already in hand from gate 2) and
   collect its internal links.
2. **Match each link's `href` and anchor text** against the route
   vocabulary, in the site's language and in English: *advertise*,
   *advertising*, *media kit*, *media pack*, *rate card*, *sponsor*,
   *sponsored*, *partner*, *partners*, *become a partner*, *submit*,
   *submit a listing*, *list your company*, *add your company*, *claim*,
   *claim your profile*, *get listed*, *write for us*, *contribute*,
   *membership*, *join*. Extend the list per market in config where a
   language uses other words.
3. **Open every hit** and record what it offers: a form (and its fields),
   a partner programme (and who it is for), a rate card or media kit (and
   every published price with its unit — per month, per placement, per
   year), a membership (and its terms). A hit counts as a route only
   where it leads **onto the list or page the brand would join**: a
   banner rate card with no sponsored position in the rankings is
   recorded with its URL and does not change the category.
4. **Write the route and any published price into the row's evidence**
   before routing. Where nothing matched, say so: `no route advertised` is
   a finding that licenses the editorial fallback; an empty cell is not.

**Evidence column:** `gate6-route: <route type> at <url> — <published
price and unit | terms | form fields | none advertised>`; where several
routes exist, list each, the one routed to first.

**Ordering.** A commercial or listing route found here **outranks an
editorial reading of the page**. A pitch asks a stranger for a favour
and depends on their goodwill and time; a listing form, a partner
programme or a rate card is a transaction the publisher has already
decided it wants, and where both exist the transaction converts and the
pitch mostly does not — while a pitch sent to a publisher that sells
placement reads as not having looked. Editorial is what remains when no
route was advertised. The full routing order, and what happens to a paid
route the operator's config declines, are in the routing reference.

**"Not outreach" is not a category.** A register correction, a rate-card
enquiry and a pitch are all outreach; only the instrument differs. A row
labelled "correction request — not outreach" is a distinction the
recipient does not share, and it quietly deprioritises the row.

**Structural rows stay in the hand-off, and the recipient owns them.** A
row whose instrument is a registration, a claimable profile, a data feed
or a dealer-locator correction is not somebody else's problem just
because the button that fixes it sits with purchasing, customer service
or IT. The recipient team owns every row on the sheet; what the row
carries is **what they need to obtain from inside the brand** to act on
it. Labelling a row with an owner outside the recipient's team reads as
handing back work, and the row then belongs to nobody.

### Reachability — query the directory's own search before writing the row

**Trigger:** gate 4 found the brand present in a harvested index, or gate
6 routes the row as a marketplace or directory listing. Before the row is
written, query the directory's own search — its search box, or a search
API or machine-readable guide it documents — for the terms the brand wants
to be found on (the category terms of the tracked prompts), and record per
term whether the brand's entry matches and where it ranks among the
matches. Read the directory's ranking rule where it publishes one.

A directory that cannot rank by relevance ranks by something else, and
that becomes the real admission rule. Two levers then decide visibility,
and they call for opposite work:

- **The entry's own text decides whether it is in the result set.** Many
  directories match only the entry's name and description, not its owner
  or source. A non-match on a term the brand needs is a
  **product-description change for the operator** — free and immediate —
  recorded beside the "Listed in" disposal route, never an outreach row:
  no message to the publisher can fix it.
- **The directory's sort key decides position within the set** — a star,
  install or download count where no editor orders the list. Moving it
  is the programme, not a row.

The hand-off says which lever binds for each term. A no-match here is a
statement about reachability through that search, never about presence;
presence was settled by gate 4's literal search. The failure shape: the
analysis goes into whom to pitch at a venue whose order no editor sets,
while the description defect that keeps the brand out of the result set
is invisible to every gate.

**Evidence column:** `gate6-reach: "<term>" — <match | no match>, rank
<n> of <total> (sort: <key>) via <directory search | search API>;
binding: <description | sort key>`.

### Structural liveness — qualify the route on outcomes, never on a documented process

A contribution guide, a submission form or an "add your listing" control
is a claim about what the venue intends. The only evidence the mechanism
works is a result it produced recently, so every candidate routed
structural carries a liveness record before it reaches the hand-off,
read over the window in config (`scope.structural_liveness_window`; a
quarter is the default). **Every number carries its window**: "0 merged"
means nothing without "in the last 90 days", and "hundreds open" means
nothing without how many of them arrived in the same window. A rolling
"last N closed" count is a window of unknown length — weeks on a busy
repository, years on a quiet one — and changes meaning with traffic;
state the dates it covers or do not report it.

For a repository-backed list (an awesome-list, a registry file, a
package index kept in a repository):

1. **Read the default branch from the forge's API** — never assume
   `main` — and run gate 4 against that branch's live listing file body
   (see gate 4 above).
2. **Acceptance throughput over the window:** pull requests **merged** in
   the window, **plus** commits touching the listing file in the window.
   Manual curation counts as acceptance — maintainers of busy lists
   routinely harvest open submissions into a hand-written commit and
   close the pull requests unmerged, so a list that merges nothing may
   still be adding every entry it likes. Read `merged` from the pulls
   endpoint; a search result's `state` is open/closed only, and closed is
   not "rejected" — an operator's own earlier submission recorded as a
   failure on that basis was in fact merged and live. A repository's
   `pushed_at` is not liveness either: forks and open pull requests move
   it without the owner doing anything. Read the date of the last commit
   to the default branch instead.
3. **Queue depth over the same window:** open pull requests, and pull
   requests opened in the window.
4. **Route on the ratio, not on either number alone.** Throughput at or
   near zero against a queue in the hundreds is **DORMANT**, whatever the
   star count and whatever the listing file's last-modified date says.
   One curation commit inside the window does not make a venue live when
   hundreds of submissions arrived in the same window and none was
   accepted. Scale, not obscurity, is the risk: a list at tens of
   thousands of stars attracts submissions faster than its maintainers
   absorb them, its queue grows monotonically while its acceptance rate
   stays flat, and it can be a year into abandonment-by-popularity while
   every single-signal test still passes. The merge rate over a stated
   date range is a **routing hint** — expect a merge, or expect a closed
   pull request whose content still lands by curation — never the
   acceptance test. The acceptance test is whether the entry is in the
   file.

For a form, directory or feed: the date of the most recently added
entry, read from the listing itself, against the same window.

Healthy and abandoned venues are indistinguishable on every signal the
earlier gates read — star count, a curated look, a contribution file, the
brand's absence — and differ sharply on this one cheap query. Two lists at
similar scale can sit side by side, one accepting a large share of what
it closes, the other accepting nothing while its queue grows. The failure
shape: a submission waits untouched on the second for months while a
pipeline that reads only the signals above ranks it the week's top
structural row.

**Evidence column:** `gate6-liveness: <window> — merged <n>, listing-file
commits <n>, open <n>, opened <n>; last default-branch commit <date>`; for
a form or feed, `gate6-liveness: newest entry <date> (<window>)`; on a
dormant verdict, `DORMANT — <throughput> against <queue> in <window>`.

The DORMANT routing state, the sunk-cost rule that governs it and the
contribution-document sub-step that names the instrument for structural
rows are in `references/categorise-draft-deliver.md`.

### Route state — open to us, documented shut, or this shape refused

Route discovery answers *what the route is*; liveness answers whether
the venue is alive. Neither answers whether the route is open **to this
operator, for this contribution, today** — and those are the questions
a recommendation rests on. Reach and recency are not access: a
published submission form, an issue template or a pull-request process
can all exist while the act itself is blocked for outside accounts,
rate-limited, or buried under a queue nobody is clearing. So every
structural, directory-listing and collection row carries a route-state
cell before it is ranked or recommended, with one of three values:

1. **Open to us.** Fetch the page where the action would happen and
   confirm the control exists for an outside account — a comment box
   that renders, an issue form that accepts non-members, a pull request
   a non-collaborator may open, a listing form past the login. A page
   that says the ability is limited to members, or that renders no
   control at all, is a route **advertised but closed**: the row is
   DORMANT, not editorial, and the restriction is quoted in the cell.
   Then read **queue depth against throughput**: count the open items in
   the same state as the submission would be (open submissions awaiting
   review, open pull requests of the same kind) and set the count
   against the acceptance figure the liveness check collected. Hundreds
   open against a handful accepted in the window is saturation whatever
   the star count or the push date says.
2. **Documented shut.** Read the destination's own contribution policy
   — contributing guide, scope file, an out-of-scope or prior-rejection
   register where one exists — for an explicit refusal of entries of
   this kind ("we do not accept new entries", "proposals for new X are
   closed, including ones that arrive with a ready branch"). A documented
   no closes the row at zero cost. Record it **with its quote** and the
   file it came from, so a later cycle does not re-rank the row.
3. **This shape refused.** An open door is not an open slot. Before any
   artefact is built, search the destination's **closed** submissions as
   well as the open ones — a refusal lives in a closed thread by
   definition, and a sweep filtered on open state is blind to the only
   records that matter. Follow the destination's stated pre-submission
   procedure **literally**: where it names a command or a register to
   check, run that command and read that register; quoting the
   instruction into a note is not following it. And read what the
   maintainer has written about the *space*, not only about the
   artefact — a maintainer consolidating an area has a visible gap and
   no slot at the same time, and will say so in a closed thread to
   anyone who reads before building. Where a refusal exists, the row's
   first move is not a submission and not a drop: it is **the
   distinction the refused proposals missed**, raised in the
   maintainer's own open thread before anything is submitted.

**When the destination defers to a named in-flight item, measure the
item before designing anything beside it.** A gatekeeper who closes
proposals "in favour of" one pending change — a merge awaiting a
reviewer, an editor holding a round-up for one missing contribution, a
directory waiting on a category rebuild — has named the bottleneck.
Three cheap reads, all before any competing artefact exists:

- **Is it moving?** Last commit, last activity, review state. An item
  approved weeks ago and untouched since is a bottleneck, not a wall.
- **What exactly blocks it?** Reproduce the block — a local merge test,
  a failing check, an unanswered review comment. The blocking work is
  usually far smaller than the alternative being planned, and it is
  measurable without asking anyone.
- **Can we contribute into it rather than beside it?** Establish the
  mechanism — a branch that accepts submissions, a suggestion facility,
  a head the maintainer may modify — before concluding that a parallel
  proposal is the only option. The person who unblocks the item is
  inside the conversation it controls; the person who proposes beside
  it is outside.

Where the block is a design or scope decision rather than a defect,
offer the options the existing reviewer already framed rather than
choosing between them; the choice is the author's, and taking it is how
help reads as a takeover.

**Sequencing.** The contribution document, the route-state cell and
the deferral read all precede the row's **recommendation** — the moment
it is named as worth doing, in a summary, a ranking or a reply to the
operator — never only its actioning. A row recommended before its
route state is read spends the operator's trust on a step that may
never have been available.

**Evidence column:** `gate6-state: open to us (<control seen at <url>>;
queue <n> open in <state> against <throughput> in <window>) | advertised
but closed ("<quoted restriction>" at <url>) → DORMANT | documented shut
("<quote>" in <file>) | shape refused (<closed thread ids>, "<maintainer's
sentence>") → first move: <distinction, raised in <open thread>>`;
where a deferral item exists, `defers to <item>: last activity <date>,
blocked by <reproduced block>, contribute-into route <mechanism | none>`.

---

## Gate 7 — re-check liveness on the hand-off day

Every URL in the hand-off table is fetched again on the day of delivery,
with the same criteria as gate 1. The check is the first item of the
pre-flight in SKILL.md, and it is there because the delay between pull
and delivery is exactly the window in which sites die, pages move and
lists get rewritten — and the recipient finds the dead link on the first
click.

**A failure is evidence about the page or about the path — tell them
apart before removing anything.** A positive control on the same host
comes first: its homepage and one other page known to exist.

- **Page-level failure — removed.** A 404, a soft-404 (gate 1's two
  signals) or a missing body while the host's other pages answer. The row
  is removed from the table and recorded in the registry with the date;
  it is not annotated and left in.
- **Host-wide refusal — "unreachable from here", held one cycle.** The
  homepage is refused too, from every channel: the run's fetcher, the
  operator's machine and the operator's own browser (try any channel not
  yet tried before classifying). A run that sits outside the audience's
  market measures reachability from where it sits, and a geo or bot block
  on its networks looks the same as a dead page. Keep the row for one
  cycle, record `gate7: host-wide refusal (<status, server signature>)
  from <channels>; control <url> refused`, and surface it to the operator
  with the ask that someone in the target market opens the page. If the
  refusal persists at the next cycle's gate 7, remove the row.
- A refusal from some channels but not others is not host-wide: judge the
  page from the channel that reached it.

---

## Recording gate results

Each candidate row carries seven evidence cells, plus the route cell from
gate 6 discovery, the liveness cell for structural rows, the route-state
cell for structural, directory-listing and collection rows and the
reachability cell for directory, marketplace and index-present rows. Failures
record the failing gate, the evidence and
the date; the row goes to the registry as `failed-gate-N` and is not
re-examined until the re-examination window in config has passed (a dead
site may come back; a competitor will not stop being one — set the
window per failure class). Survivors carry all five evidence cells into
gate 6.

**The registry check that precedes the gates carries its coverage.**
Before gate 1 runs on a candidate, the never-contact-twice check in
`references/categorise-draft-deliver.md` reads the registry for the URL,
the domain and the person — and its verdict states what the registry
covers, not only whether it matched. A registry that has not been seeded
with the operator's pre-pipeline history (the first-run step in
`references/intake-and-config.md`) returns **UNVERIFIED**, not a pass;
an empty set matches nothing, and a non-match against nothing is not
evidence that nobody was contacted.

**The cells are recorded per row in the operator's registry; they are not
columns of the client-facing sheet by default.** The purpose stands — a
reviewer must be able to disagree with a *finding* rather than with a
verdict — but a recipient who is going to act on the row reads the gate
cells as noise between them and the hook. Keep every cell in the
registry, offer them on request, and produce them in full the moment a
verdict is disputed. A row whose evidence cannot be produced on request
was never qualified; the delivery format is what changed, not the
standard.
