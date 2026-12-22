# ai-citation-outreach

Open-source skill that **turns AI citation data — the pages and domains AI engines cite for the prompts a brand cares about, from a prompt-tracking platform's citation export (e.g. Peec AI, SISTRIX, Trakkr or searchVIU) — into a qualified, categorised outreach list with drafted messages, on a cadence with a feedback loop.** Citation volume only ranks candidates; the seven gates here decide which rows are worth acting on — without them most handed-over rows fail review. Works for a shop, an open-source project or a client engagement. Load it into any MCP-capable AI agent (Claude, Cursor, Codex, n8n, etc.).

Part of the [Open Skill Library](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/main/OPEN-SKILL-LIBRARY.md), the open-source agent skills maintained with Task Observer.

## When it triggers

Whenever the user mentions AI citation outreach, citation gap outreach, "which sites should we get listed on", turning AI visibility or citation data into an outreach list, qualifying outreach targets, listicle or directory outreach from AI sources, digital PR into AI-cited domains, source-gap follow-up, or a recurring outreach research run built on AI visibility data.

## What this repo contains

- `SKILL.md` — the mental model (ranking is not qualifying), the pipeline overview, the seven gates, absence claims, the five categories and their instruments, the two opt-in tracks, the honesty rules for drafts, the operator-shape switch (shop, open-source project, client engagement), the cadence and feedback loop, the pre-flight checklist, and the pointer list for the reference files.
- `references/intake-and-config.md` — the intake interview, the first-run registry seeding and the config template the run reads, including the row budget set from the sender's throughput, the backlog-gate threshold, the hand-off split, the group roster's publishing-control flag and the owned-asset track keys.
- `references/data-sources.md` — what to pull from each platform, the branded-prompt contamination rule, deduplication and URL normalisation, the portable CSV schema every source is reduced to.
- `references/qualification-gates.md` — each gate in operational detail with its evidence column and false positives, the route discovery step, the reachability and structural liveness checks, and the catalogue of why handed-over rows have failed.
- `references/categorise-draft-deliver.md` — routing and the dormant state, pitch angles, drafting templates and channel limits, the hand-off table and its every-row rules, the owned-surface action list (cited pages on domains you can publish on), the owned-asset track (an entry in your own directory or index as the reason to contact), the close-out, the registry and the feedback-sync step.
- `references/worked-example.md` — a 10-row pull walked through the gates to a 3-row hand-off with every evidence column filled.
- `references/gates-rationale.md` — the reasoning behind the gates (ranking is not qualifying), the source landscape table, the backlog gate, the category order and the pre-flight placement.
- `LICENSE` — CC BY 4.0.

## Install

Install the whole skill directory — `SKILL.md` and `references/` must travel together — into your MCP-capable agent's skills directory, following the client-specific path, and restart the client.

## Contributing

Open an issue or a PR at [github.com/rebelytics/ai-citation-outreach](https://github.com/rebelytics/ai-citation-outreach).

## Credits

- Original author: [Eoghan Henn](https://www.rebelytics.com) / [LinkedIn](https://www.linkedin.com/in/eoghanhenn)

## License

CC BY 4.0 — the licence text is in [LICENSE](./LICENSE): the full legal code, unmodified, as Creative Commons publishes it; the [human-readable summary](https://creativecommons.org/licenses/by/4.0/) says what it allows. Use it, fork it, adapt it, monetise it. Keep the attribution.

Copyright (c) 2026 Eoghan Henn / rebelytics.com
