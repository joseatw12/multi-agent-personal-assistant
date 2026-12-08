# Multi-Agent Personal Assistant

I set up and run my own team of AI agents: a personal assistant plus specialists.

## What it handles
- Calendar
- Email triage
- Price checks
- Research

## Guardrail
Actions such as sending messages or buying something wait for my approval.

```mermaid
flowchart LR
    Me --> A[Personal assistant]
    A --> E[Everyday work: calendar, email, prices]
    A --> S[Specialist agents, e.g. research]
    A -. sending or buying .-> OK{My approval}
```

This repository is an overview of the setup; it does not include code or personal data.
