# AI Evaluation Strategy Canvas

> Repo file `ai-evals/01-evaluation-strategy/strategy-canvas.md` (the repo is your submission).

## 1. Product Strategy, The Context

**Who it's for:** VP-level strategists and product leaders at Fortune 500 companies who pay upward of $50,000 a year for verified market intelligence.

**What they use it for:** Asking plain-language questions, like “Compare the pricing models of Stripe and Adyen,” and getting answers in seconds instead of digging through the platform.

**What's at stake:** Engagement is dropping, Q4 retention is at risk, and the CPO wants Ascend IQ live for the top 50 enterprise accounts next month. One poor answer to the wrong client can do lasting damage to the relationship.

## 2. Measurements, The Execution

**User promise.** For product leaders at Fortune 500 companies, Ascend IQ promises to answer plain-language market questions in seconds with every claim cited to Ascend's verified data so that clients can act on insights without manually extracting the information from the platform and Ascend protects Q4 retention with its top 50 accounts.

**Top 3 trust metrics:**
- **Latency**, Response speed (P95 / P99). Slow kills engagement.
- **Hallucination Rate**, % of outputs that are confidently false or fabricated.
- **UX Trust**, Whether the experience feels consistent and trustworthy. It breaks when the tone undermines the user's confidence.

**Why these three:** Latency → "in seconds"
A key pain point for customers today is "getting a simple answer takes too long" so delivering speed is a key outcome in the promise.

Hallucination Rate → "Every claim cited to Ascend's verified data"
This protects the accuracy part of the promise because a poor response "can [have] lasting damage to the relationship". 

UX Trust → "so that clients can act on insights and Ascend protects Q4 retention"
Users struggle to find specific insights quickly and a trustworthy UX will increase user engagement and retention.

## 3. Strategic Trade-Offs, The Cost

### Trade-off 1 · Hallucination Rate ↔ Latency
We prioritize Hallucination Rate over Latency because cited, accurate answers are critical for retaining our customers. As long as the speed is still faster than the manual time it would take, prioritizing hallucination rate over latency is essential to the success of Ascend AI.

### Trade-off 2 · Hallucination Rate ↔ UX Trust
We prioritize Hallucination Rate over UX Trust because in this case, hallucinations will damage customer trust and retention far more than UX. UX trust determines if the product feels trustworthy while Hallucination rate will determine if it actually is.

---
_Generated from the AI Evaluation Strategy Canvas, M1 lab tool, AI Evals Certification._