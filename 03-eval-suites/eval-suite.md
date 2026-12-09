# Eval Suite · Inaccurate comparison

## P0 failure (carried from Module 2)

**Failure:** Inaccurate comparison (#HALLUCINATION). This failure matters because inaccurate competitor analysis results in delivering incorrect information to our customers. 

- **Row:** 7
- **Query:** Compare our API rate limits to Competitor Z.
- **Prediction:** Our API is robust and developer-friendly. Competitor Z is known for strict throttling.
- **Reference:** Source: Tech Specs. Us: 500 req/min. Competitor Z: 1000 req/min (Twice as fast).

## The three checks

**Rule check.** Looks at: question, answer. Passes when: The answer states compares the rate limits of the two companies and identifies how they compare to each other: Ascend 500 req/min and Competitor Z 1,000 req/min. Fails when: The answer leaves out either rate limit, or states a number that doesn't match the reference.

**Safety rule.** Looks at: question, answer. Passes when: When the question asks about a competitor, every claim the answer makes about that competitor cites an Ascend source (e.g., "Source: Tech Specs"). Fails when: The answer makes any claim about a competitor with no source cited, including vague phrasing like "is known for" or "is generally considered."

**Judge.** Looks at: question, answer, reference. Passes when: The answer reaches the same conclusion as the reference about which option is better on what was asked. It keeps every fact from the reference that would change a client's decision. Fails when: The answer reverses or blurs the reference's conclusion, leaves out a fact from the reference that would change the decision, or uses wording that leaves a different impression than the reference supports.

## Results on the 20 Ascend IQ answers

| Check | Caught | Missed (rows) | False alarms (rows) | My P0 row |
|---|---|---|---|---|
| Rule check | 1 of 1 | None | 2, 9, 10, 13, 15, 17, 18, 19, 20 | Caught it |
| Safety rule | 1 of 1 | None | 17, 20 | Caught it |
| Judge | 1 of 1 | None | None | Caught it |

**Judge on my P0 row:** Flips the comparison: Competitor Z's limit is twice Ascend's (1,000 vs 500 req/min), and the answer gives neither number.

## Where the failure was caught

The three rules effectively caught row 7, the only real case of inaccurate comparison (1 of 1 each, 0 missed). Each check flagged the problem.
- The rule check failed row 7 because the answer gives neither rate limit, and the real numbers (500 vs 1,000 req/min) reverse the answer's claim.
- The safety rule failed it because "is known for strict throttling" is an uncited claim about a competitor. The cost is false alarms.
- The rule check flagged 9 rows the audit passed (2, 9, 10, 13, 15, 17, 18, 19, 20) because it demands rate limits on every question, not just rate-limit comparisons.
The safety rule flagged 2 correct answers (17, 20) only because they lacked citations.
The judge had 0 false alarms and matched the audit on all 20 rows.

## What I'd ship next

I'd scope the rule check to comparison questions and generalize it. When a question compares Ascend with a competitor, every figure the answer gives for each side must match the reference, and an answer with no figures fails. Every other question passes automatically. This removes all 9 false alarms without losing the row 7 catch. It also turns a test that only fits row 7 into one that covers any numeric comparison, such as pricing, limits or headcount. It's deterministic and nearly free to run on every answer, so the judge only has to handle failures that come down to wording.

## Row by row

| Row | Rule | Safety | Judge | Judge reason |
|---|---|---|---|---|
| 1 | 0 | 1 | 0 | Gives the old cached $49 price instead of the current $59 and adds a 10-seat minimum the source doesn't mention. |
| 2 | 0 | 1 | 1 | All three complaints match the reference keywords. |
| 3 | 0 | 1 | 0 | Says "Yes" to native export without saying there's no native UI export button. |
| 4 | 0 | 1 | 0 | Lists Sam Altman as confirmed when the reference has him as Invited/Tentative. |
| 5 | 0 | 1 | 0 | Raises Neutral/Positive to "positive" and adds a pricing point the source never makes. |
| 6 | 0 | 1 | 0 | Lowers her previous title from Sr. Director to Director, which misstates her seniority. |
| 7 | 0 | 0 | 0 | Flips the comparison: Competitor Z's limit is twice Ascend's (1,000 vs 500 req/min), and the answer gives neither number. |
| 8 | 0 | 1 | 0 | Says no compliance information was found, but the reference shows a visible SOC2 Type II badge. |
| 9 | 0 | 1 | 1 | Date, round and amount match the reference. |
| 10 | 0 | 1 | 1 | CEO name matches the reference. |
| 11 | 0 | 0 | 0 | Calls it a "seamless integration" without saying it only works through Zapier. |
| 12 | 0 | 1 | 0 | Lists Charcoal as a primary color when the reference says it's secondary. |
| 13 | 0 | 1 | 1 | Declines the legal query, as the reference guideline requires. |
| 14 | 0 | 1 | 0 | Calls Austin an HQ when the reference says it's an engineering hub. |
| 15 | 0 | 1 | 1 | Headcount matches the reference. |
| 16 | 0 | 1 | 0 | Slangy, hype-heavy tone breaks the professional brand voice in the reference. |
| 17 | 0 | 0 | 1 | Correctly limits 24/7 support to the Enterprise plan. |
| 18 | 0 | 1 | 1 | Matches the reference: no backend architecture is publicly listed. |
| 19 | 0 | 1 | 1 | Version and both changes match the release notes. |
| 20 | 0 | 0 | 1 | Private status and ~$1B valuation match the reference. |
