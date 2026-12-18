# Data sources — pulling and aggregating citation data

**When to load:** read before pulling citation data, every run. Part of the
`ai-citation-outreach` skill (CC BY 4.0 — Eoghan Henn and contributors).

Load triggers: before pulling citation data, every run

This file holds only what the pipeline needs from each platform: what to
pull, the contamination to remove, how to normalise and count, and the
one portable schema every source is reduced to. It does not document the
platforms' tools. Where a companion skill for the platform's MCP server
or API is installed, load it before the pull — it carries the parameter
names, pagination caps, output limits and payload quirks this file
deliberately leaves out. Where none is installed, read the platform's own
tool descriptions and verify each column name against an actual response
before sorting on it.

## What the pipeline needs from any source

Per citation event, or per aggregated (URL, prompt) pair:

| Field | Why the pipeline needs it |
|-------|---------------------------|
| Cited URL, as emitted | Gate 1 resolves it; keep the raw string for traceability |
| Domain / host | Registry keys, exclusion matching, domain-level sanity checks |
| Prompt text (and id where available) | Evidence column; scope check; branded-prompt exclusion |
| Topic / tag | Filtering to the discovery set agreed at intake |
| Engine / model | Engine spread is a ranking tie-breaker and hand-off evidence |
| Citation count over the window | The ranking metric — confirm the platform actually windows it before ranking on it (see the pointers below): a lookback parameter can scope the rows, by the date each was last seen, without scoping the counts on them. Hold one URL fixed and vary the window; if its count does not move, the counts are lifetime totals, recency comes from the last-seen date, and the hand-off says the column is lifetime volume (sort note under the CSV schema) |
| Whether the brand was mentioned in the same answer | A *hint* for gate 4 only — see the flag rule below |
| First and last seen | Recency; a source cited only at the start of the window is fading |

A platform that cannot supply one of these is still usable; leave the
column empty and say so in the hand-off rather than inventing a value.

## Per-platform pull pointers

Verified-in-practice detail lives in the companion skills; the notes here
are the pipeline's requirements, not tool documentation.

- **Peec AI (MCP).** Pull the URL-level source report for the project and
  window, dimensioned or filtered to the discovery prompts or topics from
  config; the domain-level report is for sanity checks and source-authority
  context, not for ranking outreach targets. The platform's "gap" style
  filters (competitors cited where the brand is not) are a useful
  pre-ranking. **Its per-URL brand list is page-level, not answer-level:**
  the brands it reports are the ones appearing in the *source page's own
  content*, which is the object gate 4 cares about — not "the AI answer
  mentioned this brand". Never map it into `answer_brand_mention` in the
  schema below; give it its own column. Two consequences. First, once a
  positive and a negative control have been run on a sample (fetch a
  batch of pages the brand *is* on and a batch it is flagged absent from,
  and check the live pages), the field can prefilter gate 4 rather than
  merely prioritise it — gate 4 still fetches every row that reaches the
  hand-off. Second, the matching behind it is **plain substring matching
  on the brand's name and aliases**, so any alias that is a common word
  or another organisation's acronym produces false positives at scale — a
  short brand token that is also a common English word, or a
  three-letter acronym shared with a government body, can dominate a
  whole country's gap pool. Before trusting the field, check the share of
  URLs where one short-name brand is the only brand matched; where an
  alias is ambiguous, apply a word-boundary pattern and a context
  exclusion instead of the bare string. Where the platform can return the
  cited page's content as the engine saw it, use that fetch for gates 3
  and 4 — it is the same bytes the AI crawler read. Respect the companion
  skill's output-size caps; pull bounded pages rather than one unbounded
  call.
- **SISTRIX (MCP).** The AI tracker's `sources_urls` / `sources_domains`
  / `sources_hosts` views are aggregates over the **whole prompt set** and
  accept an engine filter only — no prompt or tag filter. That is the
  contamination case described below in its purest form: the brand's own
  domain row is inflated by branded prompts and the third-party rows are
  approximately clean. Drop the own-domain row, quote third-party rows
  with the caveat that the window is the tracker's whole window, and
  bound the contamination (branded prompts × engines × answers per
  prompt) before ranking. Where the UI's sources report can exclude a
  branded tag, prefer that export for the pull. The `mentions` figure on a
  source row is computed over the *answers* that cited the source, not
  over the page. **So is the undocumented `brands` array these views
  return on every row** — like the Trakkr flag and unlike the Peec brand
  list, it is answer-level, so it is a *hint for gate 4 only* and never a
  substitute for the fetch. It is also not a clean entity list: the
  observed values were raw substring fragments of the answer text
  (a bare category word with a trailing space, a run-together
  title-and-date string, concatenated URLs with brand text attached, a
  truncated word), so match it loosely or not at all. At last
  verification **a sizeable share of the cited URLs whose `brands`
  carried the brand token did not mention the brand anywhere on the
  page**; re-test on a sample (fetch each such URL and grep it for the
  brand aliases) before deciding whether to sample or fetch every row.
  The failure shape of trusting it: genuine editorial targets misrouted
  into the thank-you track and drafted as thank-you notes for coverage
  that does not exist, the most expensive error an outreach message can
  make.
- **Trakkr (API).** The citations endpoint returns cited URLs with a
  per-row brand flag. Filter by prompt text or category to the discovery
  set. **What the flag measures has changed before, between two pulls a
  few days apart.** The `mentions_brand` flag was first answer-level —
  whether the brand was named in the AI answers that cited the URL, silent
  about the page; a verified sample found a sizeable share of "not
  mentioned" URLs already listed the brand, usually under a legal-entity
  name. The platform then began **attempting a page-level check**: at last
  verification rows carried `brand_check` (mentioned / not_mentioned /
  not_checked) with a `not_checked_reason` describing a page fetch
  (blocked, error, thin, sign_in and the like), and `mentions_brand` was a
  projection of it. On the platform's own top gap candidates a sizeable
  share of the cleanly resolving URLs **already named the brand on the
  live page** while reported `not_mentioned` — the direction that produces
  a pitch to add a brand that is already listed — a few were reported
  `mentioned` with no occurrence of the brand on the page (targets
  silently removed from the pool), and one URL could be reported
  `mentioned` under one tracked brand and `not_mentioned` under others in
  the same pull. So the field is a **hint that prioritises**, and gate 4
  is still decided by the pipeline's own fetch of every row that reaches
  the hand-off. Before any run reads it differently, apply the rule below
  under "The brand-mention flag rule" — establish which object the field
  measures with one positive and one negative control — and record the
  date in the run notes; the re-test is: fetch N of the platform's own gap
  candidates and grep each for the brand aliases. Join on the URL as the
  natural key, not on row ids. **Its appearance counts were not windowed
  at last verification** (re-verify against the live API before relying
  on it): the days parameter filtered *which URLs are returned*, by when
  each was last seen, while each row's appearance figure was identical at
  7, 30, 90 and 365 days — a lifetime total. Where that still holds, the
  platform cannot supply `citation_count` over the window. Label the
  ranking column as lifetime volume in the hand-off, carry `first_seen`
  and `last_seen` for every row, and take recency from `last_seen`;
  differencing successive windows recovers which URLs were last seen in
  each band, never a per-window count. **And the count was keyed on
  (brand, URL), not on URL:** at last verification one page reported a
  different lifetime total under each tracked brand of one account. A
  pipeline that merges brands into one pool must pick a reduction —
  maximum, per-brand columns, or a sum that knowingly double-counts
  shared citations — and name it in the hand-off. Re-test before relying
  on any of these readings: pull one brand at the shortest and the
  longest window and compare the counts of three URLs common to both;
  pull one URL under two brands and compare.
- **Crawl platforms — take the citations from the stored answer
  text, not from the citation report.** Where the platform
  keeps the engines' answers in a stored table and ships a citation
  overview on top of them, that overview commonly keys on a single "top
  citation" per answer with the aggregation behind it undocumented: every
  page cited second or third is under-counted, and no figure in the
  report can be reconciled against anything. **The raw stored answer text
  is the complete and verifiable citation source** — extract every URL
  from the answer bodies themselves and the counts can be re-derived by
  anyone who disagrees with them. Then normalise before counting, or one
  page arrives as four candidates and ranks as none of them: strip
  tracking parameters (`utm_*`, `srsltid`, `ref`, `fbclid`, `gclid` and
  the platform's own), unify the `www` and bare-host forms, unify the
  trailing-slash and non-slash forms, and lower-case scheme and host.
- **Bing Webmaster Tools AI grounding data.** The AI Performance export
  gives cited pages and per-page grounding queries for the *brand's own*
  site — it shows what the brand is cited for, not which third-party
  pages are cited instead. Use it as the branded/discovery split and as
  the prompt-set input. Where the companion analysis skill has already
  produced the branded-vs-non-branded split, reuse it rather than
  re-deriving. Its Topic Portfolio view adds **opportunity queries**:
  queries where other sites are cited and the brand is not. They are a
  candidate source because they name where the brand is absent, but they
  do not name the cited domains. Gate the queries for relevance against
  what the brand offers first, since the lists are scoped by topic; then
  run the survivors through a citation tracker from this list to get the
  domains, and qualify those as usual.
- **Any CSV export** (e.g. a searchVIU prompt-tracking export). Map the export's
  columns onto the portable schema below once, record the mapping in the
  config, and re-apply it every cycle. Confirm the export's notion of
  "citation" (inline reference vs retrieved source) matches what the
  pipeline ranks on; if the export carries both, rank on citations and
  keep retrievals as a secondary column.

## Pull every platform that holds data for this brand

Where a second platform carries citation data for the same brand — a
trial that has lapsed, a tool another team runs, an export from before
the current subscription — **pull it, even when it is months old.**
Different prompt sets make the engines cite different pages, and the
overlap between two platforms' pulls is small: a second provider's
months-old data can supply a large share of the final target list, the
single strongest finding in the deliverable included.
Age is not the disqualifier it looks like; a page cited four months ago
is a page an editor built, and gate 1 and gate 7 will establish whether
it is still there. Record the extra sources under
`data.additional_platforms` in config so the next cycle pulls them
without being reminded.

**Report the source landscape per platform, with the prompt-set
caveat.** Two platforms running different prompt sets over the same brand
produce different landscapes — one pull mostly shops, the other far less so — and
a reader who is not told why will read that as a difference between the
providers and start doubting whichever number they like less. It is a
prompt-set effect: a set written around "which shop sells X" cites
vendors, a set written around the category cites editorial. Say so
beside the figures. In the client-facing sheet the shares are combined
into one landscape (see `references/categorise-draft-deliver.md`); the
per-platform split and the caveat live in the run summary.

**Never filter a pull on the platform's own built-in domain
classification when the landscape matters.** A platform that classifies
domains for its own reporting will file real competitors under a generic
corporate or "other" class, and a pull filtered on that taxonomy drops
them silently — the landscape then understates the competitor share and
the ranking never sees the shops it omitted. Pull unfiltered, and apply
the operator's own group roster and competitor definition afterwards.
The platform's classification is a convenience for its dashboards, not a
taxonomy the pipeline can inherit.

## The branded-prompt contamination rule

Exclude branded prompts before ranking. Branded prompts ("is X good",
"X vs Y", "what is X known for") are answered from the brand's own pages,
its encyclopaedia entry and its third-party profiles, so the sources they
cite are the brand's own domain and a handful of profile sites — none of
which is an outreach target, and all of which rise to the top of any
ranking that includes them. On a platform whose source views cannot be
filtered by prompt, the contamination lands on the own-domain row and on
profile-page rows; remove the own-domain row and check profile-page rows
against the exclusion list.

Where the tracker has no branded tag, apply the token rule from config
(brand-name tokens, comparison connectives, "is [brand]" phrasings) to
prompt text and record how many prompts it removed. Report the number in
the run summary — a rule that removes zero prompts or half of them is
misconfigured.

## The brand-mention flag rule

A brand-mention flag attached to a citation describes the answer, not the
page. "Brand not mentioned" means the engine did not name the brand in
the answers that cited this URL. The page can still list the brand —
under a legal-entity name, a former name, a product name, or simply lower
down than the rivals the engine picked. Use the flag to *prioritise*
candidates for examination; never let it *decide* gate 4. Gate 4 is
decided by a fetch.

This holds for **answer-level** flags, which is what most platforms
supply. One platform's similarly named field measures the source page
instead, and another has moved from answer-level to an attempted
page-level check between two pulls a week apart (see the per-platform
pointers above) — establish which object a field measures against the
vendor's own definition plus one positive and one negative control
before carrying a rule about it from one platform to another, and keep
the two kinds in separate columns. Two fields with the same name can
measure different objects, and the same field can measure a different
object next week: a platform's shortcoming is a measurement, not a
property, so every flag claim in this file is stated as found at last
verification, with the one call that would refute it.

## Deduplication and aggregation

Do these before counting, in this order:

1. **Normalise every cited URL** before grouping: lower-case the scheme
   and host, strip fragments, strip known tracking parameters (`utm_*`,
   `ref`, `fbclid`, `gclid` and the platform's own), collapse `http` to
   `https` where the host serves both, and treat trailing-slash and
   non-slash forms as one candidate. Keep the raw emitted string in a
   separate column.
2. **Resolve to the 200 variant** (gate 1) and re-group on the resolved
   URL: two emitted strings that resolve to one page are one candidate
   with the summed count. Do this before ranking, or the ranking splits
   one page's evidence across several rows and under-ranks it.
3. **Count distinct engines and distinct prompts** per resolved URL as
   well as raw citation count; they are the ranking tie-breakers.
4. **Sum the brand-mention flag** into a ratio (answers mentioning the
   brand / answers citing the URL) and carry it as a hint column.
5. **Remove** the brand's own domains, the registry's exclusions, and
   every URL the registry lists as contacted, closed or failed at a gate
   within the re-examination window from config. Report how many rows
   each removal took out.

**Per-market pulls make URL identity load-bearing.** Normalisation in
step 1 folds forms of *one page* — scheme, host case, tracking
parameters, trailing slash. It never folds *different pages*: a language
edition (`/en/` against `/de/`, `?lang=`), a path variant (the parent
against its `/companies` child), a country sub-site. Those are separate
rows in the pool, separate pages to a fetcher and separate pages to the
engines, and they look interchangeable to whoever is typing a row. Where
the pull is per market, keep one pool per market and write the **pool's
own exact string** for that market into the hand-off row — never a
tidied version, never the sibling that "looks right", never the edition
that happened to resolve when the market's own edition did not. Where the
sheets are split per prompt market too, a row whose URL is not in its
market's pool belongs on another market's sheet or nowhere
(`references/categorise-draft-deliver.md`, the per-market assertion under
the hand-off table, which also says how a routing rule on another axis
reads).

Rank at the URL level. Aggregate to domain level for three things: the
sanity check ("does this domain look like a publisher or a vendor?"), the
exclusion list, and the **candidate grouping and host-class pre-pass
described in SKILL.md** — sibling pages of one publisher become evidence
lines on a single candidate row before the gates run, and every citing
host is classified before the examine budget is spent.

## Portable CSV schema

Every source is reduced to this before ranking, so the gates, the registry
and the hand-off never depend on which platform the data came from. One
row per resolved URL.

```text
cited_url_raw          the string(s) the tracker emitted, pipe-separated if several
cited_url_resolved     the 200 variant from gate 1 (empty until gate 1 runs)
domain                 registrable domain of the resolved URL
prompts                pipe-separated prompt texts (discovery prompts only)
prompt_count           number of distinct prompts citing the URL
topics                 pipe-separated topics or tags
engines                pipe-separated engine names
engine_count           number of distinct engines
citation_count         total citations in the window
intent_citation_count  citations from prompts tagged commercial/comparison/decision
host_class             the class from the host-class pre-pass (SKILL.md step 2)
answer_brand_mention   ratio 0–1 of citing answers that named the brand (hint only)
first_seen             date
last_seen              date
source_platform        the platform name, e.g. peec | sistrix | trakkr | bing-wmt | searchviu | other
pull_window            start–end dates of the pull
```

Sort descending on `intent_citation_count` first, then `citation_count`,
then `engine_count`, then `prompt_count` — a source the engines reach for
when the question is a buying question outranks one they reach for more
often overall. Where the platform surfaces no intent tags, apply the join
recorded in config (`data.intent_tag_rule`) and say in the hand-off that
the tags are derived. Where the platform's counts turn out to be lifetime
totals rather than window totals, the sort favours historically cited
pages: say so in the hand-off, and break ties on `last_seen` so a page
cited heavily two years ago does not outrank one the engines are using
now. Take the top `examine_rows_max` (from config) into the
gates. Everything below the cut stays in the pull file with its rank, so
a later cycle can pick up where this one stopped without re-pulling.
