# Intake and config

**When to load:** read at the first run for a new operator, whenever the
config file the run expects is missing, or whenever a config value is
questioned during a run. Part of the `ai-citation-outreach` skill (CC BY 4.0 — Eoghan Henn and contributors).

Load triggers: the first run for a new operator; the config file is missing; a config value is questioned during a run

The pipeline is generic; everything that would differ for a different
operator lives in a config file the run reads. Three containers: this
skill holds the process, the config holds the specifics, the invoking
prompt or scheduled task holds only the trigger. Config wins for
configuration, the skill wins for process, and **config can never relax a
gate** — an operator may add exclusions and tighten scope; it cannot
switch a gate off.

## First-run fallback

If no config file exists at the location the operator's prompt names (or
at the default below), do not improvise values from memory or from the
brand's website. Run the interview, show the resulting config back to the
operator for confirmation, and offer to write the file. Writing a config
from unconfirmed assumptions produces a scope definition nobody agreed to,
and gate 5 then enforces it with full confidence.

Default location: a directory the operator owns for this pipeline, e.g.
`<operator-workspace>/citation-outreach/config.yaml`, with the registry
and the per-cycle hand-off files beside it. Never inside the skill
directory — the skill ships, the config does not.

## The intake interview

Ask in this order; later answers depend on earlier ones. Record the
answer *and* the operator's wording — the wording is what the drafts
borrow.

### 1. Brand and operator shape

- The brand as it should appear in outreach, and every other name it
  goes by: legal-entity names, former names, group or parent names,
  product and package names, the domains it owns. Gate 4 searches pages
  for all of these; an incomplete list makes "brand absent" a false
  finding.
- The **group roster**: every sibling brand under the same ownership and
  every domain the group owns — shops, but also databases, reference
  sites, community properties and editorial titles the group runs at
  arm's length — each domain flagged for whether the operator can place
  content on it (`publishing_control`), since a cited domain the operator
  publishes on is an action list, not an exclusion (SKILL.md, host-class
  pre-pass). Without it a group-owned domain is ranked, gated and
  handed over as an independent target, and the recipient discovers at
  review that the pipeline pitched their own colleagues. **Re-ask
  whenever a database, reference or community domain in the pull looks
  suspiciously independent for the sector** — the first roster is
  routinely incomplete, and the properties it omits are exactly the ones
  that do not carry the group's branding. The roster is also what the
  host-class pre-pass in SKILL.md classifies against, so it is needed
  before ranking, not only at gate 4.
- Operator shape: **shop**, **open-source project or tool**, or **client
  engagement**. This sets who signs, what is offered, what "present"
  means and who approves sends (see the switch table in SKILL.md).
- Who signs outreach, in what name, and who approves before anything is
  sent. For a client engagement the consultant never sends.
- Whether pages that **already** cover the brand become a relationship
  track (a thank-you and an offer of cooperation) or are dropped.
  Default: dropped. Ask explicitly where the operator's asset is
  goodwill, and ask separately whether they ever want a correction or
  attribution ask — most do not, and it is not the agent's call. Then
  ask a third question even where the track is on: **should the pipeline
  queue thank-yous at all?** Operators often prefer to thank personally
  and unprompted, when they mean it, and a thank-you queued for a batch
  turns a gesture into an obligation with a due date. Opting into the
  track is not opting into batched messages; where the answer is no, the
  run surfaces new coverage in its summary and drafts nothing.
- Where the operator has a **repository, site or profile of their own**
  in which verified existing coverage can be collected into a "Listed
  in" or equivalent section. This is the non-message disposal route for
  every gate-4 present finding, whatever the answers above, and it needs
  a location to write to.
- Whether the operator runs an **asset of its own that lists, features or
  monitors people** — a directory, an index, a dataset — and wants the
  owned-asset track. Record the asset, what an entry holds (its data, its
  history), the trigger for contact (an entry going live, a change to
  it), the one offer confirmed per entry and the success measures fixed
  before launch (`references/categorise-draft-deliver.md`, "Owned-asset
  track"). Default off.

### 2. Markets and languages

Three separate lists, and conflating any two of them is a recorded
failure. Ask for all three by name.

- **Market presence** — every country or region the brand actually
  serves: where a customer can buy, be delivered to, or be served. This
  is the list **gate 5 reads**, so "we could in theory" is not "we do",
  and equally a market the brand trades in does not drop out of scope
  just because no prompt is tracked for it.
- **Excluded markets** — markets inside the presence list the operator
  does not want outreach for, each with **a reason and a revisit
  trigger** ("operations pausing — revisit when they resume"). A page
  scoped purely to an excluded market fails gate 5 with the revisit note
  attached, rather than being dropped as out of scope; the distinction
  is what lets a later cycle pick it up without re-running the pull.
- **The prompt-set markets** — the countries and languages the tracked
  prompts cover. This is a property of the *data*, not of the brand, and
  it is almost always narrower than presence. Recording it separately is
  what stops a two-market prompt set from silently redefining a
  thirteen-market brand: a first hand-off built on the prompt set failed
  in-market pages in every market nobody had thought to track.
- Languages outreach may be drafted in, and the default.

### 3. Sector and scope constraints

- Sector in one line, in the operator's words.
- Product categories or services in scope, and adjacent ones explicitly
  out of scope. A page about the adjacent category is a gate 5 failure
  even if the engines cite it for the brand's prompts.
- **Activities, situations or environments the product does not suit**,
  each with the constraint that rules it out — too heavy for a
  weight-critical sport, not rated for the temperature, needs a runtime
  the audience does not run. Gate 5's use-case item reads this list
  first; the feedback sync extends it whenever a recipient rejects a row
  with "our product doesn't suit what they do", so the next run filters
  the audience rather than the row.
- Standards, certifications, accreditations or memberships the brand
  holds — **each with the register or public source where it can be
  verified**. If the operator cannot name the register, record the claim
  as unverified and do not pitch onto any list that requires it.
- Any legal or regulatory constraint on where the brand may be listed or
  what it may claim.
- **The structural liveness window** — the period over which a
  structural route (a curated list, a directory, a feed) must have
  produced an outcome to count as live: merged submissions plus commits
  to the listing file for a repository-backed list, the newest entry's
  date for a form or feed, read against queue depth over the same period
  (`references/qualification-gates.md`, gate 6). A quarter is the
  default. Every liveness number the run reports carries this window.

### 4. What counts as a competitor

- The operator's own definition, in one sentence — gate 2 applies it.
  Typical shapes: "sells the same product category", "offers the same
  certified service", "ships a tool solving the same problem".
- Named competitors, if any. Not required for gate 2 (which classifies
  from the publisher's homepage), but they feed the tracker filter and
  the sanity check on ranked candidates.
- Brands the operator resells, stocks or integrates with — these are not
  competitors, and a page recommending them may be a substitution or
  co-listing opportunity rather than a failure.

### 5. Disqualifying publisher types

Beyond competitors, which publisher types the operator does not want to
appear on. Common entries: pay-to-play directories with no editorial
standard, content farms, sites in a language the brand cannot serve,
publishers with a reputation the operator does not want next to theirs.
Each entry is a gate 2 exclusion and goes into the registry's exclusion
list with its reason.

### 6. The prompt set and topic filter

- Which tracker project(s) and which prompts, topics or tags to pull
  citations for. Pull for the prompts the brand *wants* to be recommended
  on — discovery prompts. Branded prompts are excluded before ranking
  regardless of what the operator says here; the reason is in
  `references/data-sources.md`.
- If the tracker has no branded/discovery tagging, agree a rule for
  detecting branded prompts (brand-name tokens, "vs", "is X good")
  and record it.

### 7. Registry location and cadence

- Where the registry lives (a file or a sheet the operator can read and
  edit) and where each cycle's hand-off goes.
- **What the operator has already done.** Everything they have
  submitted, pitched or been listed on before this pipeline existed —
  the answer feeds the seeding step below, which runs before any row is
  ranked.
- Cadence: weekly, fortnightly, monthly. Set it to what the operator can
  *act* on, not to what the pipeline can produce — a table nobody sends
  from teaches the pipeline nothing.
- **Who fills the status and feedback columns, by name**, and how the
  filled table gets back to the operator: a shared file, or a dated
  check-in. Ask this even when the recipient is the operator themselves;
  ask it twice for a client engagement, where the table is forwarded on
  and the feedback loop breaks silently at the first hop. For a client
  engagement also ask **who reports back what was actually delivered to
  whom (which ticket, which file, which date) and what was actually
  sent** — the registry keeps produced, delivered and sent as three
  separate fields, and the consultant witnesses only the first.
- Whether the operator has a **quantitative goal with a deadline** (a
  growth number, a placement count). Record the metric, the target, the
  deadline and the current run rate. The ranking rule in SKILL.md uses
  the gap between current and required rate to decide whether reach has
  to enter the sort.
- How many rows per hand-off the operator will act on — **set from the
  sender's throughput, not the research capacity.** Record who sends (the
  operator, a client contact, a team) and how many messages that person
  actually sent per cycle over the last few cycles; the row budget
  defaults to that observed number, and where it is unknown, to 1, raised
  only when the sheet shows rows closing. A budget sized to what the
  research can produce fills the queue in front of the sender and, through
  the backlog gate, stops the programme. Cap the hand-off at that number;
  surplus survivors wait in the registry as "qualified, not yet handed
  over".
- **The backlog threshold** — how many unsent rows may stand before a
  cycle runs in maintenance shape (SKILL.md, Cadence). The default is the
  row budget above. A higher value lets rows accumulate across cycles —
  two a cycle up to six, say, then hold — and is a relaxation of the
  gate: record it only as the operator's explicit decision, with their
  wording and the date, never as a value the run chose. Where the
  hand-off is split into tabs, ask whether the threshold reads per tab.
- **How the hand-off is split**: one sheet, a sheet per prompt market, or
  tabs routed by another rule (the region the publisher writes for, say).
  Record the rule; pre-flight 21's pool-membership check binds sheets
  split per prompt market, and a routing rule replaces it with the
  citation-data cell naming each row's pull(s).
- **What a row hands over: pitch angles or drafts.** The default is
  **pitch angles** — three to five hooks per row that the recipient
  writes from in their own voice. Finished drafts are opt-in, for an
  operator who has said they will send what the pipeline writes as
  written. Record the answer as `pipeline.handoff_format`; an outreach
  team that writes in its own voice treats drafts as work to be thrown
  away, and the format is one of the things the first hand-off exists to
  settle — re-ask after cycle one.

### 8. Offers, budget and voice

- What the operator can genuinely offer a publisher (sample, demo,
  partner programme terms, reader discount, expert quote, data). Only
  confirmed offers appear in drafts.
- **Whether the operator will pay for placement, and roughly how much.**
  Route discovery at gate 6 turns up rate cards, media kits and sponsored
  rows with published prices, and without this answer every priced route
  ends in an unanswerable "ask for the rate card". Ask for a yes or no
  and a ceiling with its unit (per placement, per month, per year); an
  operator who assumed editorial-only has often never been asked and
  turns out to be willing. Record it as `pipeline.paid_placement`; the
  routing rules read it when a paid route is found.
- **Whether the recipient wants the gate cells visible on the sheet.**
  Default no — they stay in the registry (`references/categorise-draft-deliver.md`,
  the hand-off table). An operator who reviews every sheet before it
  reaches the sender may want them appended for that review; record it as
  `pipeline.handoff_gate_cells`.
- Whether a voice or style profile exists for the signer. If
  not, collect two or three real messages the signer has sent.
- **Which channels the operator will send through** — email, a
  professional network's connection note or message, a social direct
  message, a forge's pull request or issue form. Each channel carries a
  character limit or none, and the drafting step writes the limit into
  the row and drafts to it (`references/categorise-draft-deliver.md`,
  "Draft length follows the channel").

## First-run registry seeding — before any row is ranked

A new registry is empty because it is new, not because nobody has been
contacted, and the never-contact-twice check cannot tell the two apart.
On the first run for an operator — and again whenever the operator says
they did outreach the registry does not show — seed it before ranking a
single candidate:

1. **Ask the operator directly** what they have already submitted,
   pitched or been listed on, and record every answer with its date and
   current state, however vague.
2. **Seed mechanically where the platform allows it.** For an
   open-source operator this is cheap and near-complete: query the forge
   for every issue and pull request authored by the operator's account
   across all repositories (on the common forges, an `is:pr author:<user>`
   search and an `is:issue author:<user>` search), then read each pull
   request's state from the pulls endpoint — `merged` is its own field
   there and a search result's `state` says only open or closed. Add the
   operator's sent-mail search terms (the brand name, "listed", "add",
   the names of directories they remember) where mail is reachable.
3. **Write the results into the registry** as prior contacts with dates
   and current state, and write the **coverage line** at the top of the
   registry: the date seeded and what was covered.

The never-contact-twice check quotes that coverage line in every verdict
and reports UNVERIFIED where the line is missing
(`references/categorise-draft-deliver.md`, the registry section). On one
first run without this step, two of the top-priority rows handed over
were submissions the operator had made months earlier, both still open
in the target's queue; the operator found them, the check did not.

## Config template

Copy, fill, confirm with the operator, write. Placeholders are in angle
brackets; delete any optional key that does not apply rather than leaving
a placeholder in.

```yaml
# ai-citation-outreach config — operator-private, never ships with the skill
operator:
  shape: <shop | oss-project | client-engagement>
  brand: <brand as it appears in outreach>
  brand_aliases:              # every name gate 4 searches for
    - <legal entity name>
    - <former name or group brand>
    - <product or package name>
  domains:
    - <brand domain>
  group_roster:               # sibling brands and group-owned domains — never targets
    brands: [<sibling brand names>]
    domains: [<group-owned domains, including databases and reference sites>]
    publishing_control: [<the roster domains the operator can place content on>]
  signer: <name and role of the person outreach is sent as>
  approver: <who reviews the hand-off before anything is sent>
  consultant_sends: false     # always false for client-engagement
  listed_in: <path or URL of the operator's own "Listed in" section, or none — where verified existing coverage is collected>
  forge_accounts: [<operator accounts whose authored issues and PRs seed the registry>]

scope:
  market_presence: [<every market the brand actually serves — gate 5 reads this>]
  markets_excluded:           # inside presence, but out of scope for outreach
    - market: <country code or region>
      reason: <why it is excluded>
      revisit_if: <the trigger that puts it back in scope>
  markets: [<markets the tracked prompt set covers — a property of the data>]
  languages: [<draft languages>]
  default_language: <code>
  sector: <one line, in the operator's words>
  categories_in_scope: [<...>]
  categories_out_of_scope: [<...>]
  use_cases_excluded:         # activities or environments the product does not suit — gate 5 use-case item
    - activity: <e.g. weight-critical mountain sport | serverless-only deployments>
      constraint: <why the product does not fit, in the page's own terms>
      added: <cycle and source — intake, or the rejection that taught it>
  accreditations:             # each with where it can be verified
    - name: <standard or scheme>
      register_url: <public register where the brand's status can be checked>
      status: <verified | unverified>
  structural_liveness_window: <days; a quarter by default — every structural liveness number is read over this window>

competitors:
  definition: <one sentence the operator agreed to>
  named: [<optional list>]
  resold_or_partner_brands: [<brands that are not competitors>]

exclusions:
  publisher_types: [<pay-to-play directories, content farms, ...>]
  domains: [<domains never to contact, with reason kept in the registry>]

data:
  platform: <the platform holding the data, e.g. peec, sistrix, trakkr, bing-wmt, searchviu, or other>
  project_ref: <project id or export path>
  additional_platforms:       # other platforms holding data for the same brand
    - platform: <name>
      project_ref: <project id or export path>
      pull_window: <the window that data covers — may be months old and still worth pulling>
  prompt_filter: <topics, tags or prompt ids for discovery prompts>
  branded_prompt_rule: <tag name, or the token rule agreed at intake>
  intent_tag_rule: <how a prompt is judged commercial/comparison/decision where the
                    platform surfaces no intent tag — the join, recorded once and re-applied>
  window_days: <lookback window for the pull>

pipeline:
  cadence: <weekly | fortnightly | monthly>
  handoff_format: <pitch-angles | drafts>   # pitch-angles is the default
  handoff_gate_cells: <registry | visible>  # registry is the default; visible appends the five gate cells after feedback for an operator's own pre-send review
  paid_placement:             # asked at intake — without it every priced route ends in "ask for the rate card"
    willing: <true | false>
    ceiling: <amount, currency and unit — per placement, per month or per year — or none>
  handoff_rows_max: <messages the sender actually sends per cycle, observed; 1 where unknown>
  backlog_gate: <unsent rows at which the cycle runs in maintenance shape; default = handoff_rows_max>
                              # above handoff_rows_max = a relaxation: only on the operator's explicit decision, their wording and date in this comment
  backlog_gate_scope: <handoff | per-tab>   # per-tab: each tab is counted against backlog_gate on its own, a tab at or above it gets no new rows, and the pull runs for the tabs below it; a key named backlog_gate_per_tab reads as backlog_gate with per-tab scope
  handoff_split: <single | prompt-market | routing rule, e.g. publisher-region>   # prompt-market binds pre-flight 21's pool check; a routing rule puts each row's pull(s) in its citation-data cell
  examine_rows_max: <number of ranked candidates the gates are run on per cycle>
  registry_path: <file or sheet reference>
  handoff_path: <where each cycle's table goes>
  followups_before_closing: <number of follow-ups before a row closes as no-reaction>
  feedback_owner: <the one named person who fills the status and feedback columns>
  feedback_checkin: <date or rule for pulling the table back, where it is not a shared file>
  relationship_track: false   # true only where brand-present rows become thank-you outreach
  thank_yous_queued: false    # even with the track on: true only where the operator wants the pipeline to queue thank-yous rather than send them personally
  owned_asset_track:          # optional; off unless the operator runs a directory, index or dataset of people and asked for the track
    asset: <the asset and where its entries live>
    trigger: <what prompts the one contact, e.g. the entry going live>
    offer: <the confirmed offer drawn from the entry's own data or history>
    success_measures: [<fixed before launch — e.g. replies, corrections, links to the entry, sign-ups>]
  goal:                       # optional; drives the reach dimension in the ranking rule and the goal-expiry check
    metric: <the number the operator is trying to move>
    target: <value and deadline — every cycle compares the deadline with today>
    current_rate: <current run rate, recomputed at intake and at each cycle>

offers:                       # only what the operator confirmed exists
  - <sample / demo / partner programme / reader discount / expert quote>
voice:
  style_profile: <path to a voice profile, or "collect samples">
channels: [<email | linkedin-note | linkedin-message | x-dm | forge-pr | forge-issue | form — the channels the operator will actually send through>]
```

## Config precedence and the tightening loop

The feedback-sync step (in `references/categorise-draft-deliver.md`)
edits this file: it adds exclusions, narrows scope, corrects the
competitor definition and records new brand aliases. Every edit carries a
one-line reason and the cycle it came from, so a later reader can tell a
deliberate exclusion from an accident. Edits only tighten; the one
exception is a `backlog_gate` above the row budget, written only on the
operator's explicit decision. If an operator
asks for a gate to be skipped, decline in the run summary and explain
which failure class the gate prevents; the recorded failures in
`references/qualification-gates.md` are the argument.
