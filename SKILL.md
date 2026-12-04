---
name: ga4-bot-traffic-audit
description: "Audit a GA4 property for bot, scripted and other non-human traffic that is contaminating the reporting. Load this skill whenever the user suspects fake traffic in GA4, mentions bot traffic, spam traffic, scraper traffic, ghost sessions, \"our sessions doubled but revenue didn't\", a sudden Direct or Unassigned spike, suspiciously low engagement rate, \"is this traffic real\", \"where is this traffic coming from\", a traffic anomaly that needs dating, or asks whether GA4 data can be cleaned or filtered after the fact. Also trigger on requests to explain a channel-share shift, to identify data-centre or proxy traffic clusters, or to produce a bot-contamination report for a client. Covers the diagnostic workflow, the behavioural fingerprints that identify bots, what GA4 can and cannot filter, and the URL-parameter technique for driving GA4 standard reports without clicking through the interface.\n"
license: CC-BY-4.0
metadata:
  author: Eoghan Henn and contributors
  source: https://github.com/rebelytics/ga4-bot-traffic-audit
  version: "1.1.0"
---

# GA4 Bot Traffic Audit

This skill audits a GA4 property for bot and other non-human traffic that inflates
reporting, using behavioural fingerprinting in the standard reports alone — no
Explore, no BigQuery — and tells the user precisely what can and cannot be
remediated.

## Reference files in this skill — load on demand

- `references/report-urls.md` — Phase 1: Drive GA4 standard reports by URL. **Load before the first GA4 report view is opened or constructed (Phase 1).**
- `references/re-locate-after-remediation.md` — Phase 8: Re-locate after remediation. **Load after a remediation has shipped, before confirming it worked (Phase 8).**

## Phase 0: Access and cost posture

Establish how the agent reaches the property before doing anything else. Access is
usually one of: browser automation against the GA4 interface, an API client run
from a sandbox shell, or an export the user provides.

Cost dynamic — this shapes the whole audit. Browser automation payloads are large
(screenshots, accessibility trees, page snapshots) and they compound as the session
grows, because earlier payloads stay in context. A ten-view audit driven by clicking
can cost more than the analysis itself. Therefore:

1. Prefer an API client from a sandbox shell if credentials exist.
2. Otherwise use browser automation, but drive it by **constructing report URLs**
   (Phase 1) rather than clicking through menus.
3. Extract tables as page text, not screenshots. Reserve screenshots for the one
   case where pixels carry information text does not — reading an exact date off a
   time-series chart.
4. When the target is a **single row** rather than a table — one city's or one
   country's sessions across a series of date windows — use a find-by-text element
   lookup (`find`) rather than whole-page text extraction (`get_page_text`). The
   former returns that row's numbers; the latter returns the whole report including
   its insight cards, and over a dozen date-window probes the difference in
   accumulated context is large for identical information.

### Working from a supplied export — establish its scope behaviourally

When the input is an export rather than live access, its traffic scope is an open
question and the header block does not answer it. A GA4 export header carries the
report name, the property, the date range and the **comparison** label — and the
comparison label reads `All Users` whenever no comparison segment was added,
**regardless of any report-level filter that was applied**. It describes the
comparison the artefact was built for and is silent about what was filtered out.
Never conclude from a header that an export is or is not organic-only, or that it
is or is not bot-filtered. Absence of a mention is not presence of a negative.

Establish the scope from how the data behaves, because behaviour reflects every
filter that was applied while the header reflects only the ones its format has a
slot for. Three checks, all cheap, all runnable on the file itself:

- **Bot/engagement signature.** If the property is known to carry a bot cluster
  with near-zero engagement, check whether that signature is present. A
  session-weighted engagement time in the minutes, with substantial key-event
  rates on the main landing pages, means the contaminated segment is not in the
  file.
- **Transactional landing-page share.** Cart, account, order-history and similar
  pages landing at a fraction of a percent of sessions indicates the export
  excludes direct and returning visitors; a Direct-inclusive export pushes that
  several times higher.
- **Homepage share and channel mix.** Compare the observed homepage share against
  what the property's known channel mix would predict. Brand organic sits in a
  characteristic band; Direct-inclusive data sits well above it.

Where a user's account of how they produced an export contradicts a label on it,
treat that as a prompt to verify from the content — not as a correction to issue.
They have first-hand knowledge of the report configuration; the label does not
record it. State the scope conclusion with the behavioural evidence that supports
it, and if the checks are inconclusive, say the scope is unverified rather than
inferring it from metadata.

## Phase 1: Drive GA4 standard reports by URL

This section lives in `references/report-urls.md`. **Load it before the first GA4 report view is opened or constructed (Phase 1).**

## Phase 2: Locate the anomaly (channel share, two windows)

1. Open the traffic acquisition report over the last 28 days. Read the channel
   table: sessions, share of total, engagement rate, conversions or revenue per
   channel.
2. Open the same report over 12 months.
3. Compare each channel's share and engagement rate between the two windows.

A channel whose share is materially higher in the short window than the long window,
and whose engagement rate is materially lower, is the suspect. The comparison also
dates the anomaly approximately: if the 12-month figures are diluted relative to
28 days, the contamination is recent.

Triage rule at this step:

- Bots that execute JavaScript land in **Direct**, or in **Unassigned**.
- **Unassigned traffic that is engaged and converts is an attribution problem, not
  a bot problem.** Do not report it as bot traffic. Say so explicitly, because the
  two look alike in a channel table and the user has probably conflated them.
- **The general form: separate low-quality segments that inflate the figures
  from high-quality segments that are misattributed, early.** Their remedies are
  opposite — exclude the first, fix the tagging or attribution of the second — so
  a segment with high engagement and a real revenue share is never filtered out,
  whatever channel it lands in.

### A step in one series is not a finding until the other series have been read

A movement in a single market, channel, property or landing-page group — sessions
up, revenue per day down, engagement rate collapsing — that lands on the date of a
known event (a release, a redirect, a tracking change, a bot deployment) is the
most persuasive thing in the audit and the least tested. The series records the
joint output of real behaviour and of every structural change to how it was
measured, and the series itself cannot tell them apart; the reader supplies the
cause, and supplies it before the check because that is what makes the numbers
legible at all. So, before attributing the movement:

1. **Name the structural facts that could have produced the same series
   independently** — a property or data-stream change, a consent or tag deployment,
   a domain or hosting migration, seasonality, a change in the population the
   metric is computed over (a new market, a filter, a channel-grouping edit) — and
   state which of them were checked.
2. **Run the control in the same turn as the observation.** GA4 supplies the
   control almost for free: the *other* markets, channels, device categories or
   landing-page groups over the same two windows. If a revenue step in one market
   is matched by the same step, in the same windows, in markets that did not
   receive the event, the event did not cause it — it is seasonality or a
   measurement change, and the bot or technical hypothesis is dead before it is
   reported. One extra URL-driven view (Phase 1) costs less than one retraction.
3. **Never report the movement first and the control second.** A finding
   delivered before its control has already been read, forwarded and acted on by
   the time the control arrives. Withhold the causal sentence until the comparison
   series are in the same message.

This is the same discipline as the two-window comparison above, applied
horizontally: two windows separate "recent" from "always"; the sibling series
separate "this segment" from "everything".

## Phase 3: Identify the cluster (city × engagement cross-section)

Add `city` as a dimension and search the table for the suspect channel. Read the
city rows for the fingerprint:

| Signal | What it looks like | Why it matters |
|---|---|---|
| Data-centre or proxy city | Cities that are known hosting or proxy hubs, or cities with no plausible commercial relationship to the site | Human traffic follows the market; bot traffic follows infrastructure |
| Engagement time ≈ 0s | Average engagement time at or near zero across thousands of sessions | No human cohort averages zero |
| Zero revenue / zero conversions | Meaningful session volume, no commercial outcome at all | Distinguishes bots from a genuinely poor-performing segment, which still converts a little |
| ~3–4 events per session | The `session_start` + `first_visit` + `page_view` signature | A scripted single-page hit produces exactly this and nothing else |
| Flat volume curve | Daily or hourly sessions near-constant, no diurnal or weekday shape | Human traffic has a daily rhythm; a scheduled script does not |
| Uniform technology | One browser, one OS, one device category across the whole cluster | Real audiences are technologically diverse |

Then invert the cross-section: search the table for the suspect **city alone**,
without the channel filter. This shows which channels the cluster contaminates —
it is common for one cluster to appear in Direct and Unassigned and Referral at
once, which changes the impact assessment.

Iterate the technology dimensions via URL as in Phase 1: `city`+`browser`,
`city`+`deviceCategory`, `city`+`operatingSystem`. Uniformity across all three is
strong confirmation.

## Phase 4: Date the deployment

Switch to the 12-month window with the suspect city applied as a filter and read
the time series. Bot deployments produce a step change, not a ramp — traffic goes
from near-zero to its plateau within a day or two.

This is the one step where a screenshot earns its cost: zoom the chart around the
step and read the exact start date off it. Report that date. It is usually the most
actionable single fact in the audit, because it lets the user correlate the start
with a release, a campaign, a scraper, or a competitor's monitoring tool, and it
tells every downstream analyst which historical comparisons are safe.

## Phase 5: Assess scale and impact

Quantify, over the contaminated window:

- Bot sessions in absolute terms and as a share of total sessions.
- The effect on engagement rate: report the site-wide figure with and without the
  cluster.
- The effect on conversion rate: bot sessions inflate the denominator, so the true
  conversion rate is higher than reported.
- Which channels, landing pages and reports are distorted, and which are clean.

Note explicitly that GA4 already excludes traffic on the IAB known-bots list. Any
bot traffic visible in the reports is by definition **not** on that list, so
"switch on bot filtering" is not an available answer — it is already on.

## Phase 6: Remediation — what can and cannot be done

Be precise here, because the user's expectation is usually wrong in one direction.

**Cannot be done:**

- GA4 cannot retroactively clean data that has already been collected. Processed
  data is immutable. There is no delete-these-sessions operation.
- Data filters in GA4 are not retroactive; they apply from activation onwards.
- Excluding the traffic from IAB bot filtering is not an option — the traffic is
  visible precisely because it is not on that list.

**Can be done, for reporting:**

- Build a comparison or segment that excludes the identified cluster (by city, or
  by the technology signature), and use it for any analysis spanning the
  contaminated period. This corrects the view without changing the stored data.
- Annotate the deployment date so future analysts do not read the step change as
  growth.

**Can be done, going forward:**

- Internal-traffic filters where the source resolves to identifiable IP ranges.
- Blocking at the infrastructure layer — WAF rules, ASN-level or IP-range blocks
  at the CDN or origin. This is the only measure that stops collection at source,
  and it belongs to whoever runs the infrastructure, not to the analytics owner.
- If blocking is not acceptable, at minimum ensure the exclusion segment is saved
  and shared so reporting stays consistent.

## Phase 7: Report

Structure the deliverable as: finding → evidence → date → impact → options.

- State the finding in one sentence with the number attached.
- Show the fingerprint evidence as a small table of the cluster's rows, so the
  reader can verify the reasoning rather than take it on trust.
- Give the deployment date and how it was determined.
- Quantify the distortion on the two or three metrics the user actually reports on.
- Present remediation as the three tiers above, and be explicit that historical
  data cannot be cleaned.
- Name the **owner and the dates** of the Phase 8 re-location check in the report
  itself, so that closing the ticket does not close the question.

## Phase 8: Re-locate after remediation

This section lives in `references/re-locate-after-remediation.md`. **Load it after a remediation has shipped, before confirming it worked (Phase 8).**

## Anti-patterns

- **Calling engaged, converting Unassigned traffic "bots".** It is broken
  attribution. Two different problems, two different fixes.
- **Reading an empty table as an empty segment.** Under URL-driven navigation an
  unsupported dimension renders blank silently. Re-test before concluding.
- **Validating the URL contract with a default-equal value.** A probe with
  `dateOption=last28Days` on a property whose default is the last 28 days confirms
  nothing, and the no-op renders a correct-looking default view. Probe with a value
  the report cannot already be showing, and confirm that change on screen.
- **Closing the ticket on "the blocked segment went to zero".** That is the
  verification a relocated cluster passes best. The post-remediation check re-runs
  discovery over the whole property for the fingerprint in any dimension value, on
  dates with a named owner (Phase 8).
- **Screenshotting tables, or clicking through dimension menus repeatedly.** Text
  extraction is cheaper and more accurate; each menu change costs several large
  payloads that persist for the rest of the session. Construct the URL.
- **Promising a clean-up of historical data.** It is not possible; promising it
  destroys trust when the user tries to verify it.
- **Reading an export's traffic scope off its header block.** The header records
  the comparison label, not the report-level filters, so `All Users` is not
  evidence that no filter was applied. Establish scope from the data's behaviour.
- **Concluding "bots" from one signal.** Low engagement alone can be a bad
  campaign; an unusual city alone can be a VPN-heavy audience. Require several
  fingerprint signals to coincide.
- **Attributing a step in one segment to an event on the same date before reading
  the other segments.** A date match is a hypothesis; the other markets, channels
  or device categories over the same windows are the control, and they are one
  URL away. Run the control before the causal sentence is written, not after.
- **Reporting a percentage without the window it applies to, or skipping the
  deployment date.** Contamination that started mid-period looks smaller than it is
  when averaged across the period, and without the date the user cannot correlate
  the cause or know which comparisons remain valid.

## Pre-flight verification

Run this against the output before delivering.

- [ ] Both the short and long window were compared, and the channel-share delta is
      stated with numbers.
- [ ] At least three independent fingerprint signals support the bot conclusion.
- [ ] Any movement attributed to a cause was checked against the sibling series
      (other markets, channels or device categories over the same windows) and the
      structural alternatives (tracking, property, migration, seasonality,
      population changes) are named, with which were checked — and the control
      appears in the same message as the claim.
- [ ] The inverted cross-section was run: it is stated which channels the cluster
      contaminates, not only which cities.
- [ ] Any empty table encountered was re-tested with a known-good dimension before
      being treated as an empty segment.
- [ ] The first URL-driven view of the session was validated against a visibly
      non-default value (row count, custom date span), never `last28Days` or another
      default-equal value, before any other parameter in the same URL was trusted.
- [ ] Engaged, converting Unassigned traffic — if present — is reported separately
      as an attribution issue, not as bots.
- [ ] The deployment date is given, with the evidence it was read from.
- [ ] Impact is quantified on sessions, engagement rate and conversion rate, with
      before/after figures.
- [ ] It is stated explicitly that GA4 cannot retroactively clean collected data
      and that filters are not retroactive.
- [ ] Remediation is split into reporting-side (segments, comparisons,
      annotations) and infrastructure-side (WAF, ASN or IP blocking) measures.
- [ ] The report names an owner and two dates (T+1 week, T+1 month) for the Phase 8
      re-location check, defined as re-running discovery over the whole property for
      the fingerprint in any dimension value — not as verifying that the blocked
      segment stopped.
- [ ] It is noted that GA4's IAB bot exclusion is already active, so the observed
      traffic is non-IAB by definition.
- [ ] If the analysis ran on a supplied export, its traffic scope was established
      behaviourally (bot/engagement signature, transactional landing-page share,
      homepage share and channel mix) and never from the header block — or is
      reported as unverified.
- [ ] No claim is made about the current GA4 interface that was not verified in
      this session.
- [ ] Views were driven by URL construction or API wherever possible, and
      screenshots were used only where pixels carried information text did not.

## Feedback on this skill

If the user has methodology feedback, offer to draft a report for
https://github.com/rebelytics/ga4-bot-traffic-audit; before drafting, search that
repository's open and closed issues and pull requests for the same problem,
and read its CONTRIBUTING file for how the maintainer takes reports. If the
problem is the agent not following the skill's rules, acknowledge and
correct it instead.

GA4 Bot Traffic Audit: Eoghan Henn and contributors | CC BY 4.0
