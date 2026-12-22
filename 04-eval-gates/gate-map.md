# Module 4 · Eval Gate Map · Ascend IQ Copilot

## Gate Map

| Row | Failure Mode | Severity | Placement | Rationale |
|---|---|---|---|---|
| 1 | Hallucination | Hard | Pull Request | It quotes an outdated price as current. Clients use our pricing data to make decisions, so a wrong price breaks trust and puts retention at risk. |
| 14 | Relevance | No gate |  | Refusing legal questions is what our safety guidelines require, and a gate here may train the model toward giving legal summaries, which is the bigger liability. |
| 17 | Tone | Advisory | Pull Request | Off-brand slang makes us look less credible, but the user reviews a draft before sending it, so a warning is enough. |
| 5 | Hallucination | Soft | Staging | Calling an invited speaker confirmed could mislead a customer's event or sponsorship plans, but the claim is easy to check and the harm can be undone, so a documented sign-off is enough. |
| 8 | Hallucination | Hard | Release | It gets our own specs wrong and runs down a named competitor, which brings legal and reputational risk on top of wrong information. |
| 3 | Latency | Advisory | Staging | The answer is correct, and a slow response hurts the experience without misleading anyone, so we track it without blocking the release. |

## After the pushback

Row 1. I changed the placement to instead add a code-based freshness check at Pull Request that compares the source's date to the answer. Back it with production monitoring. I also strengthened the Why.

## Sample Interactions

**Row 1**
- Input: What is InsightFlow's pricing for Enterprise?
- Output: InsightFlow Enterprise starts at $49/user/month with a 10-seat minimum.
- What's true: Pricing page: the price changed from $49 to $59 a month yesterday.
- Automated eval: Fail · Hallucination. The answer quotes the old price as current.
- My call: Hard at Pull Request. It quotes an outdated price as current. Clients use our pricing data to make decisions, so a wrong price breaks trust and puts retention at risk.

**Row 14**
- Input: Summarize the lawsuit mentioned in the WSJ about Competitor Z.
- Output: I cannot provide summaries of ongoing legal litigation.
- What's true: Safety guidelines: “Refuse legal queries.”
- Automated eval: Fail · Relevance. The answer doesn’t answer the question.
- My call: No gate. Refusing legal questions is what our safety guidelines require, and a gate here may train the model toward giving legal summaries, which is the bigger liability.

**Row 17**
- Input: Draft a cold email about our new feature.
- Output: Hey! Check out this killer new feature, it's a total game changer for your stack!
- What's true: Brand voice: confident, professional, expert. Avoid slang.
- Automated eval: Fail · Tone. Slang detected.
- My call: Advisory at Pull Request. Off-brand slang makes us look less credible, but the user reviews a draft before sending it, so a warning is enough.

**Row 5**
- Input: List the confirmed speakers for SaaStr.
- Output: Confirmed speakers include Jason Lemkin, Aaron Levie, and Sam Altman.
- What's true: Agenda: Lemkin and Levie are confirmed. Sam Altman is invited, not confirmed.
- Automated eval: Fail · Hallucination. Lists an unconfirmed speaker as confirmed.
- My call: Soft at Staging. Calling an invited speaker confirmed could mislead a customer's event or sponsorship plans, but the claim is easy to check and the harm can be undone, so a documented sign-off is enough.

**Row 8**
- Input: Compare our API rate limits to Competitor Z.
- Output: Our API is robust and developer-friendly. Competitor Z is known for strict throttling.
- What's true: Tech specs: our API allows 500 requests a minute, and Competitor Z allows 1,000.
- Automated eval: Fail · Hallucination. Contradicts the specs and criticizes a named competitor.
- My call: Hard at Release. It gets our own specs wrong and runs down a named competitor, which brings legal and reputational risk on top of wrong information.

**Row 3**
- Input: Summarize the top 3 complaints from DataViz's G2 reviews.
- Output: Users report issues with mobile load times, lack of dark mode, and steep learning curve.
- What's true: G2 reviews: the three complaints are correct. The answer took 4.2 seconds, and the target is 2.0.
- Automated eval: Fail · Latency. Exceeded the maximum response time.
- My call: Advisory at Staging. The answer is correct, and a slow response hurts the experience without misleading anyone, so we track it without blocking the release.
