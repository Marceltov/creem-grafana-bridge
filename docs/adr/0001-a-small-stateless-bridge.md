---
status: accepted
date: 2026-10-26
---

# A small stateless bridge between Creem and Grafana

Taken over from the design of 2026-10-26, written down here on 2026-12-01.

## Context and Problem Statement

Revenue, cashflow, a forecast and estimated payouts of several Creem stores should be in Grafana and stay right as products are added. Creem's dashboard shows one store at a time, no net figures and no forecast.

## Considered Options

1. **A Prometheus exporter.** Prometheus can't revise the past after a refund and has no future timestamps for a forecast.
2. **A sync into a database** that Grafana reads with SQL. Exact, but a sync and a database to run, and a second place to keep in step with Creem.
3. **Grafana calls Creem itself** (Infinity plugin). Nothing new to run, but spreading, fees, forecast and payout rules would be untested expressions in each panel.
4. **A route inside one product.** Smallest for one product, but ties a generic need to its code.
5. **A small stateless bridge** that fetches from Creem, does the arithmetic once in tested code and serves ready series.

## Decision Outcome

Option 5. A new store needs configuration, not code.

- Nothing is stored but a few minutes' cache: Creem is the only copy, so a refund corrects past months by itself.
- The bridge only reads, and only sums leave it: no name, e-mail or id of a customer, order or subscription.
- Currencies are never converted or added together.
- A wrong number is worse than none: what the bridge doesn't understand is an error ([how the numbers are made](../numbers.md#refused-rather-than-guessed)), and every figure is tested against worked examples.
- Python's standard library only, with exact decimals for money. There is no UI, so no web framework.

### Consequences

* Good, because the arithmetic is in one place, with tests.
* Good, because there is no second copy of the sales to keep right.
* Bad, because payouts, and when a refund was made, aren't in Creem's API: the first are estimates, the second counts in the payment's month.
* Bad, because without Creem there are no figures.
* Bad, because Creem has no read-only keys (2026-10-26): the bridge holds a key that could write.
