# Module 4 · Launch Strategy · Ascend IQ Copilot

## 4.0 Release Criteria

| Gate | Failure | Metric | Threshold | Dataset | Method | Runs at |
|---|---|---|---|---|---|---|
| Hard | Inaccurate comparison (#HALLUCINATION) | The share of competitor-comparison answers where every number matches the tech specs and there are no unsupported claims about a named competitor. | At least 95% pass | Ascend IQ golden set | LLM judge | Staging |
| Soft | Row 5 · Hallucination: lists an unconfirmed speaker as confirmed | The share of speaker or attendee answers where every person called "confirmed" is confirmed on the official agenda. | At least 90% pass | Ascend IQ golden set | LLM judge | Staging |
| Advisory | Row 3 · Latency: exceeded the maximum response time | 95th-percentile response time on the golden set, meaning 95% of answers come back this fast or faster. | 2.0 seconds or less | Ascend IQ golden set | Code-based check | Staging |

## CI Gate Request for Engineering

- **Hard gate · Inaccurate comparison (#HALLUCINATION).** Check: the LLM judge, run on the Ascend IQ golden set at Staging. Measures: The share of competitor-comparison answers where every number matches the tech specs and there are no unsupported claims about a named competitor.. Passes when: At least 95% pass. On a fail: block the merge.
- **Soft gate · Row 5 · Hallucination: lists an unconfirmed speaker as confirmed.** Check: the LLM judge, run on the Ascend IQ golden set at Staging. Measures: The share of speaker or attendee answers where every person called "confirmed" is confirmed on the official agenda.. Passes when: At least 90% pass. On a fail: pause the release until the PM signs off on an override.
- **Advisory gate · Row 3 · Latency: exceeded the maximum response time.** Check: the code-based check, run on the Ascend IQ golden set at Staging. Measures: 95th-percentile response time on the golden set, meaning 95% of answers come back this fast or faster.. Passes when: 2.0 seconds or less. On a fail: post a warning, and don't block.

## Mitigation Plan · Soft Gate

Feature flag: If our Soft gate fails (fewer than 90% of speaker answers match the official agenda), I recommend a feature flag because it lets us launch while a live eval checks every "confirmed" speaker against the agenda and automatically switches off speaker answers if the failure rate goes past 10%, so we limit how many clients could make sponsorship or event plans on a wrong answer while we collect more data.
