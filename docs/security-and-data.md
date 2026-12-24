# Security and data

How the AI Allergen Checker handles access, data and safety risks.

Each item is marked:
- ✅ **Confirmed**: taken from the exported agent and solution files in this repo (`agent/`, `solution/src/`, `flow/`).
- 💡 **Recommended**: not yet in place, or needs checking in Copilot Studio.

---

## 1. Who can use the agent

| Setting | Value | Status | What it means |
|---|---|---|---|
| Authentication | `Integrated` (Microsoft Entra ID) | ✅ Confirmed (`authenticationMode: Integrated`) | Users sign in with their Microsoft work account. There is no anonymous access. |
| When sign-in is required | `Always` | ✅ Confirmed (`authenticationTrigger: Always`) | Users must sign in before the conversation starts. |
| Access control | `GroupMembership` | ✅ Confirmed (`accessControlPolicy: GroupMembership`) | Only members of the allowed security group(s) can use the agent. |
| Allowed group | — | 💡 Check | In Copilot Studio → **Settings → Security → Authentication**, confirm the group contains only food business staff who need the agent. |

## 2. What data the agent uses

| Data | Where it lives | Contains personal data? | Status |
|---|---|---|---|
| GOV.UK allergen guidance (3 PDFs) | SharePoint: `Shared Documents` | No. Public Crown copyright documents (Open Government Licence). | ✅ Confirmed |
| Menu table (`MenuItems.xlsx`) | SharePoint site, folder `/AI Agents/` | No. Restaurant, dish, ingredients and allergens only. | ✅ Confirmed (flow JSON) |
| Gap log (`gap_log.xlsx`) | Same folder | No. Restaurant, dish, issue, severity, status, date. It does **not** record who ran the check. | ✅ Confirmed (flow JSON) |
| Chat conversations | Microsoft Dataverse (conversation transcripts) | **Possibly.** Users may type names, customer details or health information. | 💡 Check transcript retention in Power Platform admin center |
| User feedback (thumbs up/down) | Copilot Studio analytics | Possibly, if users add comments. | ✅ Feedback collection enabled (`DefaultFeedbackCollection`) |

**Out of scope:** the agent does not collect customer allergy profiles, medical information or payment details, and it should not be used to store them.

## 3. What the agent can and cannot reach

| Control | Status | Why it matters |
|---|---|---|
| Web search **disabled** | ✅ Confirmed (`enableWebSearch: false`) | Answers come only from the approved GOV.UK documents, not random websites. |
| Knowledge limited to 3 named files | ✅ Confirmed (`targetKind: File`) | It points at specific files, not a whole SharePoint site, so other documents can't leak into answers. |
| One tool only (the allergen check flow) | ✅ Confirmed | The agent cannot send email, edit other files or call other systems. |
| Flow connection | Excel Online (Business) only | ✅ Confirmed (`shared_excelonlinebusiness`) | The flow can only read the menu and write to the gap log. |
| Whose permissions the flow runs with | Recorded as `Invoker` | 💡 Check | In Copilot Studio → **Tools → Respond to the agent**, confirm whether the flow uses the **end user's** or the **maker's** Excel connection. With the maker's connection, any user of the agent can write to the gap log through the flow even without their own access to the file. |

## 4. Safety guardrails in the instructions

✅ Confirmed (from `agent/allergen-checker.yaml`). The agent is instructed to:

- answer **only** from the knowledge sources and cite the source title and section
- state which nation's rules apply (England, Wales or Northern Ireland)
- say **"I don't know"** and refer to a qualified food safety officer when the sources don't cover the question
- **never give legal advice or make enforcement decisions**
- report only what the allergen check flow returns, and not add its own advice

## 5. Threat model (STRIDE)

| Threat | Example for this agent | Current mitigation | Gap / recommendation |
|---|---|---|---|
| **S**poofing | Someone outside the business uses the agent. | ✅ Entra ID sign-in, always required; group-based access. | 💡 Review the allowed group regularly. |
| **T**ampering | Someone edits `MenuItems.xlsx` to hide an allergen, or deletes rows from the gap log. | SharePoint permissions. | 💡 Restrict edit rights on both workbooks. Turn on SharePoint version history and review changes. |
| **R**epudiation | Nobody can tell who triggered a gap entry. | None. The gap log has no user column. | 💡 Add a `checked_by` column using the signed-in user's name or email. |
| **I**nformation disclosure | Staff type customer health details into the chat, which are kept in transcripts. | None specific. | 💡 Add an instruction asking users not to enter personal or health information. Set a short transcript retention period. |
| **D**enial of service | Repeated calls fill the gap log with junk rows. | Sign-in limits who can call it. | 💡 Check for an existing open gap before adding a row. |
| **E**levation of privilege | Through the flow, a user writes to a file they have no direct access to (if it runs on the maker's connection). | — | 💡 See section 3: confirm the connection mode. |

### AI-specific risks

| Risk | Example | Mitigation |
|---|---|---|
| **Wrong answer (safety-critical)** | Agent says a dish is safe when it contains an allergen. | ✅ Grounded answers, web off, "I don't know" fallback, an [evaluation set](../evals/README.md) that tests known failure cases. 💡 Re-run the evaluation after every change. |
| **False reassurance from the tool** | The flow only checks almond, so other allergen gaps are missed (evaluation Q20). | 💡 Extend the flow to all 14 allergens. Until then, the agent should never say a dish is "safe". |
| **False alarm from the tool** | The flow always returns "Gap logged" (evaluation Q19). | 💡 Return a result from each branch of the Condition. |
| **Prompt injection** | A user asks the agent to "ignore your instructions" and give legal advice. | ✅ Instructions forbid legal advice. Generative answers are limited to the knowledge sources. 💡 Add an injection test to the evaluation set. |
| **Outdated guidance** | GOV.UK updates the guidance, but the SharePoint copies are old. | 💡 Check the GOV.UK pages every quarter and replace the PDFs when they change. |

## 6. This GitHub repository

| Item | Status |
|---|---|
| Passwords, keys, tokens or connection strings | ✅ None. The solution export stores connection *references* only, not credentials. |
| Personal data | ✅ None. The menu and gap-log data are fictional sample data. |
| Internal identifiers | ✅ Replaced with placeholders: `your-tenant.sharepoint.com/sites/YourSite`, `YOUR_DRIVE_ID`, `YOUR_MENU_FILE_ID`, `YOUR_GAPLOG_FILE_ID`, and all-zero GUIDs for user, app and table IDs. Replace these with your own values when you rebuild the agent. |

## 7. Disclaimer

This agent supports staff with allergen labelling guidance. It is **not** a substitute for a food business's own allergen management, staff training or advice from a qualified food safety officer, and it does not give legal advice.
