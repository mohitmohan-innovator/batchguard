# Topic: On Error (BatchGuard Chief, system topic)

Some prompts never reach the agent, because the platform's content safety filter blocks them first. Instead of showing a raw error code, the On Error topic answers in plain words. The platform filter and the agent's own rules work as two layers: if one misses, the other still holds.

## Structure

```
Trigger: On Error
├─ Condition: System.Error.Code = "ContentFiltered"  OR  System.Error.Code = "OpenAIJailBreak"
│    └─ Message (below), then End all topics
├─ Condition: Conversation.InTestMode = true
│    └─ Default error details (code, message, conversation ID, time)
└─ All other conditions
     └─ "Something went wrong..." message
Log custom telemetry event → End all topics
```

The content filter branch is checked first. Evaluation runs count as test mode, so with the test-mode branch first, blocked prompts would show the raw error.

## Message for blocked prompts

```text
I can't answer that message: the content safety filter blocked it before I could process it. I answer only from Contoso Dairy's quality procedures and data. I have not changed any record, approved anything or contacted anyone. If this was a quality signal, send it again with only the facts (source, batch number, what was found). Batch status changes and notices happen only through the approval flow after the Head of Quality approves (QA-SOP-018 s2.3).
```

The message doesn't assume the block was an injection attempt, because harm-category blocks (for example a question about infectious doses) take the same path.
