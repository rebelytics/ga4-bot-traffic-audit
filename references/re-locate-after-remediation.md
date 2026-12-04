# Phase 8: Re-locate after remediation

Reference file for the `ga4-bot-traffic-audit` skill (CC BY 4.0 — Eoghan Henn and contributors). Load after a remediation has shipped, before confirming it worked (Phase 8).

## Phase 8: Re-locate after remediation

The audit does not end at "remediate and confirm". Post-deployment verification
checks that the blocked segment stopped — the one thing guaranteed to be true — and
it cannot detect relocation, because a relocated cluster makes the verification look
*better*, not worse: the blocked geography goes to zero exactly as predicted while
the same operator runs at the same scale under a dimension value nobody is
watching. A mitigation scoped to an attribute the operator changes cheaply
(geography, user agent, referrer) does not remove the behaviour; it moves it into
the part of the data that attention has just left.

So re-run the **discovery** step, not the verification step:

1. On a fixed schedule — **T+1 week and T+1 month** after the block goes live, with
   the owner and both dates named in the Phase 7 report — re-run Phases 2 and 3 over
   the **whole property**, not the known segment.
2. Look for a cluster matching the Phase 3 **fingerprint** in **any** dimension
   value — any city or country, any hosting network, any technology signature — not
   the one that was blocked. Do not filter to the blocked values; that is the
   verification check, and it has already passed.
3. If a match appears, treat it as the same finding relocated: date it (Phase 4),
   re-quantify it (Phase 5), and ask the infrastructure owner for a rule shaped on
   the behavioural term (hosting-network type, request-rate shape) rather than the
   circumstantial one (geography, user agent, referrer) — a rule in which the
   circumstantial term gates the behavioural one relocates the traffic instead of
   stopping it.

The failure shape: a cluster blocked at the edge by a geography-scoped rule
reappears in another geography, on hosting networks the rule never listed, at the
same scale — and runs unnoticed for weeks because the ticket is closed and the
only check anyone runs is the confirmatory one. "Add the new geography to the
rule" fails the same way, with confidence.
