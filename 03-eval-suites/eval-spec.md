# Eval Spec · Ascend IQ
# Eval Spec · Inaccurate comparison (#HALLUCINATION), an output risk

| Part | Spec |
|---|---|
| Target risk | Inaccurate comparison (#HALLUCINATION), an output risk |
| Evaluator | The judge from Lab 1 |
| Threshold | At least 95% of comparison answers pass. Supported by: the rule check caught 1 of 1, the safety rule caught 1 of 1, the judge caught 1 of 1 |
| Business stakes | This failure matters because inaccurate competitor analysis results in delivering incorrect information to our customers. If our customers discover the inaccuracies and/or build their roadmaps and product decisions based on the information we provide, not only do we risk loss of trust but also liability if the hallucination is for more sensitive inquiries. |
| Owner | Ascend Product Team |

## Messages

**Engineering · acceptance criteria:** Run every comparison output through the judge from Lab 1 before it reaches the customer. The release passes when at least 95% of comparison answers pass the judge. Any single output the judge flags as inaccurate is still blocked from reaching the customer.

**Design · what the user sees:** When the check blocks an answer, the user sees no comparison. Instead they get a short, plain message saying we couldn't verify the competitor details, with options to try again or narrow the question.

**Leadership · risk and return:** This check stops inaccurate competitor comparisons from reaching customers, so they don't build roadmaps or product decisions on wrong information. Each blocked answer costs some convenience, but that is far cheaper than lost trust or the liability we'd face if a hallucination hits a sensitive inquiry.
