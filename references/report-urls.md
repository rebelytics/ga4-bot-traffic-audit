# Phase 1: Drive GA4 standard reports by URL

Reference file for the `ga4-bot-traffic-audit` skill (CC BY 4.0 — Eoghan Henn and contributors). Load before the first GA4 report view is opened or constructed (Phase 1).

## Phase 1: Drive GA4 standard reports by URL

GA4 standard reports encode their view state in the URL fragment. Changing
dimensions, filters, row counts and date ranges by editing that URL costs one
navigation each; the equivalent click path costs three to six interactions per
change through menus that are fragile to automate.

Check the current parameter names before relying on them: load one report in the
interface, apply a dimension change by hand, and read the resulting URL. Then
generalise from what is observed. The pattern that has been seen in the wild:

- Report selector: `&r=<report-id>` — e.g. a traffic-acquisition report id, a
  user-demographics-detail report id.
- Dimensions: `_r.explorerCard..seldim=["city","browser"]` — a JSON array of
  dimension IDs, primary first, secondary second.
- Table search: `_r.explorerCard..filterTerm=<term>`
- Row count: `_r.explorerCard..rowsPerPage=50`
- Report-level filter: `_r..dataFilters=[…]` — see below.
- Date range: `_u.dateOption=last28Days`, or `_u.date00=YYYYMMDD` and
  `_u.date01=YYYYMMDD` for a custom window.

**Encoding — state it, do not infer it from the fragment's look.** The view-state
parameters live inside a `params=` segment of the fragment as `key=value` pairs
joined by `&`, and both characters are percent-encoded there: `=` as `%3D`, `&` as
`%26`. Writing `~` for assignment — which is what GA4's own compressed fragments
look like at a glance — is accepted without complaint and every parameter is
silently discarded (see the third silent-failure mode below). One complete URL
carrying three real parameters — a custom twelve-month window, 50 rows, and a
city × browser cross-section — verified at last check on two properties against
visibly non-default values (the date chip rendered `Custom` with the exact span;
the extracted table went from 12 to 52 rows):

```
https://analytics.google.com/analytics/web/#/p<PROPERTY_ID>/reports/explorer?params=_u..nav%3Dmaui%26_u.date00%3D20250901%26_u.date01%3D20260831%26_r.explorerCard..rowsPerPage%3D50%26_r.explorerCard..seldim%3D%5B%22city%22%2C%22browser%22%5D&r=<report-id>
```

Read as: `_u..nav=maui & _u.date00=20250901 & _u.date01=20260831 &
_r.explorerCard..rowsPerPage=50 & _r.explorerCard..seldim=["city","browser"]`,
then the report selector `&r=` outside `params=`. Copy the `seldim` array's
encoding from a URL the interface itself emitted after one manual dimension
change; re-test the whole contract the same way whenever the interface has
visibly changed.

Dimension IDs confirmed usable in this pattern: `city`, `browser`,
`deviceCategory`, `operatingSystem`, `sessionPrimaryChannelGroup`.

**Report-level filters travel in the URL too, and they port between
reports.** This is the parameter that turns "scope this report to a URL
pattern" from a click job into one navigation. Do not hand-write it from
memory — **apply the filter once in the interface, then read the URL and
reuse the fragment.** The shape observed in the wild, inside the `params=`
segment:

```
_r..dataFilters=[{"type":1,"fieldName":"landingPage","evaluationType":2,
"expressionList":["<regex>"],"complement":false,"isCaseSensitive":true,
"expression":""}]
```

Three facts that make it useful, all holding at last verification (re-test each on one report before relying on it):

- **The regex is full-match, not substring.** `a|b` returned no data;
  `.*(a|b).*` worked. Wrap every alternation in `.*(…).*` or the report
  silently comes back empty — which is indistinguishable from a real zero.
- **The fragment is portable across reports in the same property.** A
  filter authored on one report can be pasted onto another report's URL
  (e.g. a traffic-acquisition report), giving the channel split for the
  filtered page set — totals row included — in a single navigation.
  Combining it with `seldim` is how you get "channel × landing-page
  pattern" without touching an exploration.
- **`filterTerm` gives a cheaper segment total.** The table search filters
  rows, and the totals row then reports the *filtered subset's* totals with
  a "% of total" figure beside it. When all you need is a segment's session
  count and its share, that is one parameter instead of a report filter.

**`seldim` cannot override a customised report's locked primary dimension,
and fails silently.** On a customised report (the ones with a numeric `r=`
id), the primary dimension is fixed by the report definition. Passing a
different one does not error and does not warn: `seldim=["<other-dim>"]`
**dropped the secondary dimension and kept the report's own primary**, and
`seldim=["<other-dim>","<the-locked-one>"]` rendered an **empty table**.
Both are the same silent-failure class as the caveat below, in a new shape —
one wearing the costume of a successful render, the other of an empty
segment. Before reading anything off a customised report you passed `seldim`
to, confirm the column headers in the rendered table are the dimensions you
asked for. A standard report can ignore `seldim` the same way: `pageLocation`
on the Pages and screens report left the primary at its default (observed on one
property at last verification); switch the primary there through its dropdown.
If the report will not take the dimension, use the equivalent *standard* report
and apply a `dataFilters` fragment instead.

**Silent-failure caveat — load-bearing.** A dimension that the underlying report
template does not support does not raise an error. The table simply renders empty.
This has been observed with `hostName` and `operatingSystemVersion` in the
demographics report, and with `hostName` added as a secondary dimension on the
traffic-acquisition report (observed on one property at last verification).
So: an empty table after a URL change means "unsupported dimension for this
report", not "no data". Always re-test the same URL with a known
good dimension before concluding the segment is empty.

**Third silent-failure mode — a no-op parameter renders the DEFAULT view.** Not an
error and not an empty table: the page looks correct, which makes this the most
deceptive of the three. It is how a wrong separator survives several calls: a probe with `~` for
assignment and `dateOption=last28Days` appears to work because last 28 days is
also the property's default; a following probe's `seldim` and `rowsPerPage`
no-op for the same reason and read as "this report locks its primary dimension" — a documented behaviour,
and therefore a satisfying wrong diagnosis. A probe whose expected result
coincides with the default returns a confirmation in every world and carries no
information. So validate the URL contract with a value the report cannot already
be showing — `rowsPerPage=25` against a default of 10, or a `date00`/`date01` span
no preset produces — and confirm that specific change on screen before trusting
any other parameter in the same URL. Never probe with `last28Days` or any other
default-equal value. A first probe that agreed with the default is unvalidated,
not a syntax confirmation to build on.

Second caveat: the date picker in the interface only accepts typed custom dates when
it is already in Custom mode. This is another reason to set dates via URL parameters
instead.

### Worked example

Goal: see whether a suspect city cluster is concentrated in one browser.

Instead of: open report → click Add secondary dimension → search "Browser" →
click → open table search → type city → press Enter (six fragile interactions,
six large payloads),

navigate once to a URL carrying `seldim=["city","browser"]`,
`filterTerm=<suspect city>`, `rowsPerPage=50` and `dateOption=last28Days`, then
extract the page as text. One payload, full table, no menu state to manage. If this
is the session's first URL-driven view, `rowsPerPage=50` is also the contract
validation: confirm the table shows 50 rows, not the default 10, before reading
anything else off it — the date parameter here equals the default and proves
nothing.
