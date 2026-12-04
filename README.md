# ga4-bot-traffic-audit

Open-source skill that **audits a GA4 property for bot, scripted and other non-human traffic that is contaminating the reporting**, using behavioural fingerprinting in the standard reports alone — no Explore, no BigQuery — and tells the user precisely what can and cannot be remediated. It covers the diagnostic workflow, the behavioural fingerprints that identify bots, what GA4 can and cannot filter, and the URL-parameter technique for driving GA4 standard reports without clicking through the interface. Load it into any MCP-capable AI agent (Claude, Cursor, Codex, n8n, etc.).

Part of the [Open Skill Library](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/main/OPEN-SKILL-LIBRARY.md), the open-source agent skills maintained with Task Observer.

## When it triggers

Whenever the user suspects fake traffic in GA4, mentions bot traffic, spam traffic, scraper traffic, ghost sessions, "our sessions doubled but revenue didn't", a sudden Direct or Unassigned spike, suspiciously low engagement rate, "is this traffic real", "where is this traffic coming from", a traffic anomaly that needs dating, or asks whether GA4 data can be cleaned or filtered after the fact. Also on requests to explain a channel-share shift, to identify data-centre or proxy traffic clusters, or to produce a bot-contamination report for a client.

## What this repo contains

- `SKILL.md` — the access and cost posture, establishing a supplied export's scope behaviourally, locating the anomaly (channel share over two windows, with the sibling-series control), identifying the cluster (the city × engagement fingerprint), dating the deployment, assessing scale and impact, remediation (what GA4 can and cannot do), the report structure, the anti-patterns and the pre-flight verification.
- `references/report-urls.md` — driving GA4 standard reports by URL: the view-state parameters, their encoding, report-level filters that port between reports, the three silent-failure modes and how to validate the URL contract, with a worked example.
- `references/re-locate-after-remediation.md` — the re-location check after a block: re-running discovery over the whole property on named dates, and shaping the rule on the behavioural term.
- `LICENSE` — CC BY 4.0.

## Install

Install the whole skill directory — `SKILL.md` and `references/` must travel together — into your MCP-capable agent's skills directory, following the client-specific path, and restart the client.

## Contributing

Open an issue or a PR at [github.com/rebelytics/ga4-bot-traffic-audit](https://github.com/rebelytics/ga4-bot-traffic-audit).

## Credits

- Original author: [Eoghan Henn](https://www.rebelytics.com) / [LinkedIn](https://www.linkedin.com/in/eoghanhenn)

## License

CC BY 4.0 — the licence text is in [LICENSE](./LICENSE): the full legal code, unmodified, as Creative Commons publishes it; the [human-readable summary](https://creativecommons.org/licenses/by/4.0/) says what it allows. Use it, fork it, adapt it, monetise it. Keep the attribution.

Copyright (c) 2026 Eoghan Henn / rebelytics.com
