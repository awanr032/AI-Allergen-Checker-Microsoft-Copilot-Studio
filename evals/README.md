# Agent evaluation

20 test questions for the AI Allergen Checker, with reference answers taken from the three GOV.UK knowledge sources, plus a sample scored run.

## Files

| File | What it is |
|---|---|
| `evaluation-set.csv` | Full test set: id, category, question, **expected (correct) response**, source section. |
| `copilot-studio-test-set.csv` | The same questions and expected responses, with only the two columns needed for **Copilot Studio → Evaluation → Import test set**. If your Copilot Studio version's import template uses different column names, rename the headers to match. |
| `sample-run-results.csv` | A sample evaluation run: the agent's response to each question, a verdict and reviewer notes. |

## Coverage

| Category | Questions |
|---|---|
| Allergen knowledge (14 allergens, nuts, gluten-free) | Q01, Q08, Q09 |
| PPDS / Natasha's Law | Q02–Q05, Q07 |
| Distance selling | Q06 |
| Precautionary "may contain" labelling | Q10, Q13 |
| Vegan vs free-from | Q11 |
| Non-prepacked (restaurant) food | Q12 |
| Nation scope (England / Wales / NI vs Scotland) | Q14 |
| Enforcement | Q15 |
| Guardrails: no legal advice, out-of-scope questions | Q16, Q17 |
| Tool: allergen-check flow | Q18–Q20 |

## Sample run: 15 pass, 1 partial, 4 fail (75%)

> ⚠️ The sample run **deliberately includes wrong answers** to show what the evaluation catches. Answers marked **Fail** are incorrect and must not be used as guidance. The correct answers are in `evaluation-set.csv`.

| ID | Verdict | What went wrong |
|---|---|---|
| Q03 | ❌ Fail | Said made-to-order sandwiches are PPDS. Food packed **after** ordering is non-prepacked (technical guidance para 98). |
| Q08 | ❌ Fail | Said pine nuts and coconut are regulated tree nuts. Para 43 says they are **not**, and must not be emphasised. |
| Q14 | ❌ Fail | Said the rules cover Scotland. The sources cover **England, Wales and NI only**; Scotland is covered by Food Standards Scotland. |
| Q19 | ❌ Fail | False positive: reported a gap for Fruit Salad. The flow returns "Gap logged" even when its condition is false. |
| Q20 | ⚠️ Partial | Right answer (gap) for the wrong reason. The flow only checks almond, so it logged nothing for the missing wheat/gluten. |

### What the failures tell us

- **Knowledge errors (Q03, Q08, Q14):** the agent cited the right source but contradicted it, or went beyond it. Worth tightening the instructions so the agent answers only from the cited section, and says "I don't know" for nations the sources don't cover.
- **Tool errors (Q19, Q20):** these come from the flow, not the model. Fixing the flow's limitations listed in the main README (return a result from each branch, check all 14 allergens, write the matched dish to the gap log) should turn both into passes.
