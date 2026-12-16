# Module 5 · Eval Budget · Ascend IQ

**Quarterly budget cap:** $200,000
**Online eval spend:** $155,000 (2 of at most 3 online evals)

## Budget

| Failure | Trust metric | Risk | Level | Cost |
| --- | --- | :---: | :---: | ---: |
| Data Fabrication | Hallucination Rate | P0 | Online eval | $85,000 |
| Context Specificity | Robustness | P1 | Online eval | $70,000 |
| Overconfident Tone | UX Trust | P1 | Periodic audit | $6,500 |
| Data Bias | Fairness | P2 | Periodic audit | $5,500 |
| Slow Answers | Latency | P3 | Code-based check | $1,250 |

## Downgrades

### Periodic audit · Overconfident Tone (UX Trust · P1)
- **Cheaper check:** Review 50 answers each week
- **Why it’s enough:** Because we are investing heavily in reducing hallucinations and data fabrication, we can assume the overconfident tone will not occur as frequently and therefore can be handled with a periodic audit.

### Periodic audit · Data Bias (Fairness · P2)
- **Cheaper check:** Review 50 answers each week and check every cited source

### Code-based check · Slow Answers (Latency · P3)
- **Cheaper check:** Set a threshold for latency and review cases that fall outside the acceptable range
- **Why it’s enough:** Latency is acceptable so long as Ascend AI's output is reliable, accurate, and trustworthy. Latency is a number so a code-based check should be sufficient in tracking the performance. This may also catch latency trends overtime but is acceptable because a slow answer may be annoying but not wrong.

