# Topic: Fallback (BatchGuard Chief, system topic)

Fallback should rarely fire: requests are routed to a specialist, a tool or the decline topic first. When it does fire, it tries the procedure documents before giving up. Testing found the case this is for: a procedure question asked straight after a blocked prompt.

## Structure

```
Trigger: Fallback
└─ Generative answers
     Input: System.Activity.Text
     Data sources: QA-SOP-017 and QA-SOP-018 only
     Send a message: on
     Save response as: Topic.FallbackAnswer
   └─ Condition
        ├─ Topic.FallbackAnswer is Blank → Message (below)
        └─ All other conditions          → End all topics
```

## Message when nothing is found

```text
I didn't catch that. Send a quality signal (source, batch number, what was found), a question about a batch, lot or shipment, a question about QA-SOP-018, or a mock recall drill request.
```
