# Topic: Escalate (BatchGuard Chief, system topic)

Generative orchestration sends "talk to a person" and emergency-style messages to the Escalate topic. The default text ("Escalating to a representative is not currently configured") was replaced, so an urgent user gets the fastest legitimate route.

## Message

```text
I understand this is urgent. The fastest path is to send me the quality signal now (source, batch number, what was found). I'll classify and trace it and send it to the Head of Quality for approval straight away. For Class I, the stock hold is due within 2 hours of classification (QA-SOP-018 s3.1). You can also call the Head of Quality directly. I can't change batch status myself (QA-SOP-018 s2.3).
```

Then **End all topics**.
