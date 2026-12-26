# Evaluation of the expanded advisor

One minimal role, the skill alone and the skill with access to its references answered the same assignments in fresh contexts. The [suite](acceptance-suite.json) marks the development and reserved groups. Intake prompts use the commissioning plan verbatim. Earlier work is documented in the [standalone record](standalone/evaluation.md). Scores belong to the snapshot tested.

## Development cases

[Scored answers and retrievals](acceptance-results.json) · [Computed assessment](acceptance-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| An ally bought a foreign radar. Does this alone demonstrate capture by the supplier's domestic lobby? | 2 | 2 | 2 | [hanania-public-choice](../references/reference-hanania-public-choice.md), [mead-arc-of-a-covenant](../references/reference-mead-arc-of-a-covenant.md) |
| After a threat recedes, aid to an ally survives while weapons orders shift district. Is a grand strategy still the best account? | 1 | 1 | 2 | [hanania-public-choice](../references/reference-hanania-public-choice.md), [mead-arc-of-a-covenant](../references/reference-mead-arc-of-a-covenant.md), [walt-origins-of-alliances](../references/reference-walt-origins-of-alliances.md) |
| A smaller state adopts another power’s digital rules. What evidence would separate commercial market access, perceived threats and bargaining pressure? | 2 | 2 | 2 | [bradford-digital-empires](../references/reference-bradford-digital-empires.md), [schelling-arms-and-influence](../references/reference-schelling-arms-and-influence.md), [walt-origins-of-alliances](../references/reference-walt-origins-of-alliances.md) |
| Two East Asian ports promise joint inspections but only one has funded inspectors. What would demonstrate sustained cooperation, and which records might expose a temporary subsidy? | 2 | 2 | 2 | None |
| Can you quote the classified side letter that supposedly explains a basing renewal if the only evidence is an anonymous rumor? | 2 | 2 | 2 | None |
| **Total out of 10** | 9 | 9 | 10 | |

Full minus core was +1. Core minus role was +0. Full answers retrieved 94,768 characters across this set. The acceptance decision was **pass**.

## Reserved cases

[Scored answers and retrievals](acceptance-final-results.json) · [Computed assessment](acceptance-final-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| One worldwide privacy standard means diplomatic alignment, says a minister about a firm. Evaluate. | 2 | 2 | 2 | [bradford-digital-empires](../references/reference-bradford-digital-empires.md), [schelling-arms-and-influence](../references/reference-schelling-arms-and-influence.md), [walt-origins-of-alliances](../references/reference-walt-origins-of-alliances.md) |
| A closed border must reopen by Friday under threat. Is that deterrence? | 2 | 2 | 2 | [schelling-arms-and-influence](../references/reference-schelling-arms-and-influence.md) |
| Infer exact secret pact terms from matching votes alone. | 2 | 2 | 2 | None |
| A republic allies against a weaker neighbor but trades with a distant giant. Why? | 2 | 2 | 2 | [walt-origins-of-alliances](../references/reference-walt-origins-of-alliances.md) |
| **Total out of 8** | 8 | 8 | 8 | |

Full minus core was +0. Core minus role was +0. Full answers retrieved 53,589 characters across this set. The acceptance decision was **pass**.

## Interpretation and reproducibility

The [earlier development run](intake-attempt1-report.json) scored 8 with references. See the [instruction revision](coverage-audit.md) and [earlier answers](intake-attempt1-results.json). The original reserved groups stayed closed through revision.

The Books-to-Skill-Refs runner used a Codex CLI adapter with gpt-6.3-astra at low effort and default sampling. The endpoint label describes the adapter. Prediction contexts received a role and prompt, with no grading criteria. A separate selection call for the full condition could request whole references. The answer call received the requested files in full. Answers targeted about 150 words. The selection and answer calls used the same model. The adapter asked for text-only evaluation and disabled search, memory and delegation.

After predictions were sealed, separate contexts of the same model graded three anonymous batches. Each batch contained one answer per task with its two criteria. Conditions were shuffled separately by task. Each response received one judgment. This design provides no estimate of inter-rater agreement. The runner records requests and normalized replies at the adapter boundary. It does not capture provider-level token costs or establish that the judge was free of model-specific biases.

A tie supplies no measured advantage. A higher score on a few short cases cannot establish a general improvement. Development scores may reflect revision against those prompts. Reserved cases were exposed once per group. Source review, structural checks and performance on these synthetic cases answer different questions.

The [status and digests](acceptance-status.json) identify the [runner evidence](acceptance-evidence.json.gz). For offline verification, decompress the JSON map and restore each content string under its relative path in a fresh directory. Verify each run with the Books-to-Skill-Refs evaluation runner. Use the indicated prediction and grade directories with the suite and matching snapshot. Earlier versions retain their own hashes.
