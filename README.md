<img src="docs/icon.png" width="72" align="right" alt="Allergen Checker icon">

# AI Allergen Checker — Microsoft Copilot Studio

A Copilot Studio agent that helps food business staff (restaurants, cafés, pubs) with UK allergen labelling. It answers questions **only** from official GOV.UK / FSA guidance, states which nation's rules apply, cites its sources, and calls a Power Automate flow to check a specific dish's declared allergens against its ingredients.

## What it does

- **Grounded Q&A** on allergen labelling, including Prepacked for Direct Sale (PPDS / "Natasha's Law") rules, using three GOV.UK PDFs as knowledge sources. Web search is disabled.
- **Nation-aware answers**: every answer says whether England, Wales or Northern Ireland rules apply, and cites the source title and section.
- **Dish check tool**: given a *restaurant* and a *dish*, the agent calls the `Respond to the agent` cloud flow, which looks the dish up in the menu data and returns a result. If declared allergens don't match the ingredients, the agent tells the user a gap has been logged.
- **Guardrails**: it says "I don't know" and points to a qualified food safety officer when the sources don't cover a question, and it never gives legal advice or makes enforcement decisions.

## Architecture

```
User (Teams / Copilot Studio chat)
        │
        ▼
Allergen Checker agent  ── generative orchestration (model: Auto)
   │                 │
   │ knowledge       │ tool: "Respond to the agent"
   ▼                 ▼
SharePoint PDFs   Power Automate agent flow
(GOV.UK guidance)   inputs:  Restaurant (text), Dish (text)
                         │
                         ▼
                    Excel: MenuItems.xlsx ──► Filter array ──► Condition
                                                         True ─► Excel: add row to gap_log.xlsx
                         │
                         ▼
                    Respond to the agent → result: "Gap logged"
```

## The Power Automate flow: `Respond to the agent`

Full definition: [`flow/respond-to-the-agent.json`](flow/respond-to-the-agent.json)

| # | Step | Logic |
|---|---|---|
| 1 | **When an agent calls the flow** (trigger) | Inputs `text` (Restaurant) and `text_1` (Dish), both required. |
| 2 | **List rows present in a table** (Excel Online) | Reads the menu table in `/AI Agents/MenuItems.xlsx` (see `data/sample-menu.csv`). |
| 3 | **Filter array** | `@and(equals(item()?['restaurant'], triggerBody()?['text']), equals(item()?['dish'], triggerBody()?['text_1']))` |
| 4 | **Condition** | True when `contains(first(body('Filter_array'))?['ingredients'], 'almond')` **and** `not(contains(first(body('Filter_array'))?['declared_allergens'], 'almond'))`. |
| 4a | ↳ True: **Add a row into a table** (Excel Online) | Writes to `/AI Agents/gap_log.xlsx` (see `data/gap-log-template.csv`): `Pizza House`, `Margherita`, `Almond in ingredients, not declared`, `High`, `Open`, `@utcNow()`. |
| 4b | ↳ False | No action. |
| 5 | **Respond to the agent** | Returns `result = "Gap logged"`. |

### Current limitations (prototype)

- The check only looks for **almond** (tree nut). The other 13 UK regulated allergens aren't checked yet.
- The gap-log row uses **fixed values** (Pizza House / Margherita) rather than the matched dish. Mapping them to `first(body('Filter_array'))?['restaurant']` and so on would make it work for any dish.
- **Respond to the agent** always returns "Gap logged", even when the condition is false. Moving it into each branch (for example, "No gap found" on False) would fix this.

The agent then reports the result to the user, for example: *"I ran the allergen check for **Margherita** at **Pizza House**. The declared allergens don't match the ingredients, and **a gap has been logged**."*

## Repository contents

| Path | What it is |
|---|---|
| `agent/allergen-checker.yaml` | Full agent definition exported from Copilot Studio (instructions, knowledge sources, tool, settings). |
| `flow/respond-to-the-agent.json` | Full Power Automate flow definition. |
| `solution/AllergenAgent_1_0_0_1.zip` | Unmanaged Power Platform solution (agent + flow), ready to import. |
| `solution/src/` | The same solution unpacked, so the contents can be read and diffed. |
| `knowledge/` | The three GOV.UK guidance PDFs used as knowledge sources. |
| `data/sample-menu.csv` | Sample menu data the flow searches: 15 dishes across 3 fictional restaurants. |
| `data/gap-log-template.csv` | Column layout of the Excel table the flow writes allergen gaps to. |
| `docs/icon.png` | Agent icon. |
| `docs/security-and-data.md` | Access control, data inventory, STRIDE threat model and AI safety risks. |
| `evals/` | 20-question evaluation set with reference answers, a Copilot Studio import file and a sample scored run (15 pass / 1 partial / 4 fail). See [`evals/README.md`](evals/README.md). |

### Test cases in the sample data

Several rows have declared allergens that don't match the ingredients, which makes them good tests for the dish-check tool:

| Restaurant | Dish | Mismatch |
|---|---|---|
| Pizza House | Margherita | contains **almond** (tree nut), declared only milk and described as "nut-free" |
| Pizza House | Garlic Bread | contains **sesame seeds**, not declared |
| Green Corner Cafe | Cheese Scone | declares **eggs**, but no egg in ingredients |
| Green Corner Cafe | Lentil Soup | contains **wheat flour**, gluten not declared |
| Harbour Grill | Chicken Wrap | contains **mayonnaise** (usually egg), eggs not declared |

## Agent instructions

> You are an allergen labelling assistant for food business staff. Answer only from the knowledge sources provided. For each answer, state which nation's rules apply (England, Wales or Northern Ireland), and cite the source title and section. If the sources do not cover the question, say "I don't know" and recommend checking with a qualified food safety officer. When a dish's declared allergens do not match its ingredients, use the allergen check flow and tell the user a gap has been logged. Never give legal advice or make enforcement decisions.
>
> When you call the allergen check flow, report only the result it returns. Do not add advice about serving, labelling or recipes unless it comes from the knowledge sources, and cite the section. If the flow's result is unclear, say so and recommend checking with a qualified food safety officer.

## Rebuilding it in your own tenant

**Quick way:** in Power Apps or Power Automate, go to **Solutions → Import solution**, upload `solution/AllergenAgent_1_0_0_1.zip`, and create an Excel Online (Business) connection when prompted. Then re-point the Excel steps at your own workbook and re-add the knowledge sources from your own SharePoint site. SharePoint addresses and IDs in this repo are placeholders (`your-tenant`, `YourSite`, `YOUR_..._ID`).

**Manual way:**

1. In Copilot Studio, create a new agent named **Allergen Checker** and paste the instructions above.
2. Upload the PDFs in `knowledge/` to SharePoint (or directly as files) and add them as knowledge sources. Turn web search off.
3. In an Excel workbook in OneDrive or SharePoint, create two tables: one from `data/sample-menu.csv` and an empty gap log with the headers from `data/gap-log-template.csv`.
4. Add a tool, then **New agent flow**, and build the steps in the flow table above.
5. Publish, then test with a dish from the mismatch table.

The YAML in `agent/` records the agent's exact configuration, with SharePoint addresses and IDs replaced by placeholders. Treat it as a reference rather than an importable package.

## Knowledge sources

The guidance documents are published by the Food Standards Agency on GOV.UK under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). They are included here for reference only. Always check GOV.UK for the current version.

## Disclaimer

This is a demo and learning project. It is not legal or food-safety advice.
