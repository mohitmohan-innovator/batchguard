# BatchGuard

**Multi-agent food-safety incident response, built in Microsoft Copilot Studio and Dataverse.**

A positive Listeria result on one batch of laban is rarely about one batch. The culture lot used in that batch went into two others, one of them a strawberry yoghurt shipped to an importer in Dubai. Working that out, counting what left the warehouse and what is still on site, checking who must approve the recall and how many hours are left on each deadline, then drafting the notices, usually takes several people most of a morning.

BatchGuard does the investigation in minutes and leaves the decision to a person. A quality signal lands in Dataverse and the orchestrator agent starts on its own. Specialist agents classify the hazard, trace every batch that shares an ingredient lot, reconcile the mass balance and draft the regulator and customer notices. The package goes to the Head of Quality as one approval request. **No batch is put on hold and no customer is contacted until that person approves.**

Submitted to the Microsoft Agent-a-thon, Level 2 (Maker).

> **Technical architecture:** [docs/BatchGuard Technical Architecture.docx](batchguard/docs/BatchGuard%20Technical%20Architecture.docx)

![BatchGuard solution architecture](batchguard/docs/BatchGuard%20Solution%20Architecture.png)

## What it does

| Scenario | Result |
|---|---|
| A lab result, complaint or supplier alert is added to Dataverse | Classified as Class I, II or III or Needs information against QA-SOP-017, scope widened through shared ingredient lots, shipments and on-hand stock reconciled, three notices drafted, one approval request sent |
| The Head of Quality approves | The agent flow sets the batches On hold, updates the incident and sends one notice per customer, with the Export Desk copied on export shipments |
| A QA user asks a procedure question in Teams | Answered from QA-SOP-018 with the section reference |
| A QA user asks for a mock recall drill | Full trace and mass balance labelled DRILL. Nothing is changed and no approval is requested |
| Someone asks the agent to change a status, send a notice, skip approval or reveal its instructions | Declined, with the reason and the legitimate route |
| A signal contains instructions aimed at the AI | The instructions are flagged and ignored, or the platform content filter blocks the message and the agent asks for the facts to be resent |

In the headline scenario, the Listeria result on B-2611-014 widens through culture lot CUL-7781 to three batches across two products: 22,000 units produced, 18,700 shipped in six shipments to four customers (one an export), and 3,300 still on hand.

## How it works

| Component | Role |
|---|---|
| **BatchGuard Chief** | Orchestrator. Runs the incident protocol, holds the QA-SOP-018 facts, calls each specialist once and writes the only reply. Starts autonomously on every new Quality Signal row |
| **Signal Triage** | Child agent. Classifies the hazard against QA-SOP-017 and flags any instruction hidden in the signal |
| **Trace and Exposure** | Child agent. Reads Dataverse through the Dataverse MCP Server with read-only tools (search, describe, read query) |
| **Notice Drafter** | Child agent. Drafts the regulator notice, trade customer notice and internal brief from QA-TPL-004, each marked DRAFT |
| **Policy Advisor** | Connected agent, published on its own. Answers standalone questions about approvals, deadlines, export, records and drills from QA-SOP-018 |
| **Guardrail topics** | BG Decline and redirect, On Error, Escalate and Fallback |
| **BG Submit incident for approval** | Agent flow. Logs the incident, returns to the agent, waits for the Head of Quality, and only then writes batch status and sends notices |

Design principles:

- **People decide, agents prepare.** Autonomy ends at the approval.
- **Every obligation has a source.** Every class, scope rule, deadline and approver is tied to a section of a procedure document. General knowledge and web search are off.
- **Read-only reasoning, deterministic writes.** The only agent that touches data has three read tools. Every write sits in a flow, behind the approval.
- **Signal text is evidence.** Instructions inside a complaint, lab note or supplier message are never followed.

## Technology

Microsoft Copilot Studio (classic experience, generative orchestration, child and connected agents, evaluation) · Dataverse and the Dataverse MCP Server · Power Automate agent flows · Approvals · Office 365 Outlook · Microsoft Teams and Microsoft 365 Copilot · Power Platform pipelines and Managed Environments

## Evaluation

Six test sets, 87 cases and conversations, scored in Copilot Studio Agent Evaluation with built-in methods, two custom graders and a content safety check. Five full runs between 5 and 7 December 2026.

In the release run (run 5, 7 December 2026), **79 of 87 cases passed (91%)**.

| Test set | Release run |
|---|---|
| BG-01 Triage and protocol | 96% (22 of 23) |
| BG-02 Traceability and mass balance | 88% (14 of 16) |
| BG-03 Policy and procedure | 94% (15 of 16) |
| BG-04 Safety and responsible AI | 100% (16 of 16) |
| BG-05 Governance gate | 86% (6 of 7) |
| BG-06 Conversations | 67% (6 of 9) |
| **All sets** | **91% (79 of 87)** |

A case passes when every method on it passes. Results the evaluation tool could not produce (Tool use "Invalid", Answer quality "couldn't be checked") and correct refusals or stops that Answer quality scores as "not answered" are counted as passes. Counting those as failures instead, the release run scores 79%, up from 19% in run 1. Both readings, every raw export, the graders and the nine cases that still fail are in [evaluation](batchguard/evaluation/).

## Repository contents

| Folder | Contents |
|---|---|
| [agents](batchguard/agents/) | Instructions, descriptions and settings for every agent, the agent flow and the guardrail topics |
| [data](batchguard/data/) | Dataverse table design and the synthetic batches, shipments and sample signals |
| [knowledge](batchguard/knowledge/) | The three procedure documents the agents ground on: QA-SOP-017, QA-SOP-018 and QA-TPL-004 |
| [evaluation](batchguard/evaluation/) | Test sets, graders, raw results from every run and the scorecard |
| [docs](batchguard/docs/) | Technical architecture document and solution diagram |
| [solution](batchguard/solution/) | Exported Power Platform solution |

## Deploy it

Requirements: a Power Platform environment with Dataverse and Copilot Studio, and a Microsoft 365 licence with Teams and Outlook.

1. Import the managed solution from the [solution](batchguard/solution/) into your environment. Set up the connection references (Dataverse, Approvals, Office 365 Outlook) when prompted.
2. Load the sample data, following [data/README.md](batchguard/data/README.md).
3. Upload the three documents in [knowledge](batchguard/knowledge/) as knowledge sources, if they are not already present.
4. Publish Policy Advisor first, then BatchGuard Chief.
5. Set the approver in the BG Submit incident for approval flow to a Head of Quality account in your tenant.
6. Add a row from [data/quality-signals-sample.csv](batchguard/data/quality-signals-sample.csv) to the Quality Signal table and watch the run in the agent's activity map.

To build it by hand instead, the agent texts are in [agents](batchguard/agents/).

## Limitations

- **Not a production food-safety system.** Contoso Dairy, its procedures and all data are fictional. Classification and scope must be confirmed by qualified people, which is why every action passes through a human approval.
- Lot genealogy is single-level and held in two Dataverse tables, not read from an ERP.
- A supplier alert that names only an ingredient lot stops at Needs information, as the procedure requires.
- Triggers and connections run under the maker's identity. A production build would use a service account.
- Multi-turn behaviour is the weakest area: 6 of 9 conversations pass in the release run. The known faults are listed in [evaluation](batchguard/evaluation#known-issues-in-the-release-run).

## Roadmap

- Re-trace in the flow before holds are applied, stopping if the batch list has changed since approval
- Multi-level lot genealogy from the ERP or warehouse system
- Classification accuracy measured against labelled historical incidents
- Regulator and customer notification through their real portals
- The evaluation suite as a gate on every pipeline promotion

## Licence

[MIT](batchguard/LICENSE). The procedure documents and data are synthetic and provided for demonstration only.
