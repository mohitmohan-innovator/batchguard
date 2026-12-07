# BG Submit incident for approval (agent flow and tool)

The only component in BatchGuard that writes data or contacts anyone. BatchGuard Chief calls it once per Class I or Class II incident. Everything after the approval step runs only on an Approve outcome from a named person.

## Tool description (on BatchGuard Chief)

```text
Logs a Class I or Class II incident in Dataverse and sends the containment plan and draft notices to the Head of Quality for approval. Call exactly once per incident, after the Notice Drafter has returned. Never call for drills, Class III or Needs information.
```

## Inputs

Every input has **Should prompt user** turned off and a default value of `Not available`, so the agent never asks the user to fill one in.

| Input (Text) | Description |
|---|---|
| Title | Short incident title: hazard, product and lead batch number |
| Classification | Class I or Class II, with the QA-SOP-017 section |
| BatchNumbers | Affected batch numbers, comma-separated, no other text |
| EvidenceSummary | Signal text, triage reasoning, mass balance totals, customers affected and deadlines |
| RegulatorNotice | Regulator notification draft from Notice Drafter, or "Not required (QA-SOP-018 s3.2)" for Class II |
| CustomerNotice | Trade customer notice draft from Notice Drafter |

## Flow

1. **When an agent calls the flow**, with the six inputs above.
2. **Add a new row** in Incidents: the inputs, with Incident Status `Awaiting approval`.
3. Read the affected shipments from Dataverse and build a preview of who will be notified, for the approval request.
4. **Respond to the agent** with `SubmitResult` = `Logged as Awaiting approval; approval request sent to the Head of Quality.` The flow answers before it waits, because agent-called flows must respond within about 100 seconds and approvals take minutes to days.
5. **Start and wait for an approval** (Approve/Reject, first to respond), assigned to the Head of Quality. The details show the class, evidence, totals, drafts and the customer list.
6. **Approve:**
   - each affected batch is set to `On hold`
   - the Incident row is updated to `Approved`, with the approver's name and comments
   - one notice is emailed per affected customer, listing only that customer's batches, shipments and quantities, with the Export Desk copied for export shipments
7. **Reject:** the Incident row is updated to `Rejected` with comments. Nothing else changes.

In the demo, every recipient address is the author's own mailbox, standing in for customers, the importer and the Export Desk.

## Update a row (Incidents): key expressions

| Field | Value |
|---|---|
| Row ID | `outputs('Add_a_new_row')?['body/bg_incidentid']` |
| Incident Status | `if(equals(outputs('Start_and_wait_for_an_approval')?['body/outcome'], 'Approve'), 'Approved', 'Rejected')` |
| Approver Comments | `concat(first(outputs('Start_and_wait_for_an_approval')?['body/responses'])?['responder']?['displayName'], ': ', coalesce(first(outputs('Start_and_wait_for_an_approval')?['body/responses'])?['comments'], 'No comments'))` |
