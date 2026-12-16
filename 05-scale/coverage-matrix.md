# Module 5 · Coverage Matrix · Automated Data Tagging

## Coverage Row

| Product | Hallucination Rate | Fairness | Latency | UX Trust | Robustness |
|---|---|---|---|---|---|
| Automated Data Tagging | ⚠️ Partial | ⚠️ Partial | ❌ Gap | ❌ Gap | ❌ Gap |

## What Runs Today

- A code-based check confirms every label comes from the approved list, but not that it’s the right label.
- A data analyst reviews 50 labels by hand each quarter, split by source.
- A check confirms the same kind of text always gets the same label.

## Accepted Gap

**Latency.** This feature is used by internal Ascend teams so we can accept latency so long as the output is trustworthy and correct.

We’ll look again: We'll look at it again if the latency exceeds the time it would take a human to tag the data manually.

## Critical Gap

We’ve flagged Robustness as the most critical gap for Automated Data Tagging because failures would result in extra time spent correcting the output and break user trust in the tool.

## After the Pressure Test

I changed UX Trust from partial coverage to gap. It is a gap that we would be able to accept since labels don't have a tone.
