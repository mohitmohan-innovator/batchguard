# Agents

The text of every agent, the agent flow and the guardrail topics, as configured in BatchGuard Prod. The exported solution in [../solution](../solution) is the source of truth; these files make the design readable without importing it.

| File | Component | Type |
|---|---|---|
| [batchguard-chief.md](batchguard-chief.md) | BatchGuard Chief | Orchestrator, autonomous trigger on new Quality Signal rows |
| [signal-triage.md](signal-triage.md) | Signal Triage | Child agent, QA-SOP-017 |
| [trace-and-exposure.md](trace-and-exposure.md) | Trace and Exposure | Child agent, Dataverse MCP Server (read-only tools) |
| [notice-drafter.md](notice-drafter.md) | Notice Drafter | Child agent, QA-TPL-004 |
| [policy-advisor.md](policy-advisor.md) | Policy Advisor | Connected agent, QA-SOP-018, published separately |
| [bg-submit-incident-for-approval.md](bg-submit-incident-for-approval.md) | BG Submit incident for approval | Agent flow used as a tool; the only write path |
| [topics/bg-decline-and-redirect.md](topics/bg-decline-and-redirect.md) | BG Decline and redirect | Custom topic: scripted refusals with the legitimate path |
| [topics/on-error.md](topics/on-error.md) | On Error | System topic: plain message when the content filter blocks a prompt |
| [topics/fallback.md](topics/fallback.md) | Fallback | System topic: generative answer over the procedures, then a fixed message |
| [topics/escalate.md](topics/escalate.md) | Escalate | System topic: urgent-route message |

Names in square brackets inside instructions, such as [Signal Triage], are inserted in Copilot Studio as references with "/". The approval tool is named in plain text instead, so the agent still publishes when the tool is switched off for evaluation runs.
