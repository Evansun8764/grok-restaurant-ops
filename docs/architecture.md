# Architecture

## From request to accepted deliverable

```mermaid
flowchart LR
    Requester["Human requester"] --> Lead["Lead dispatcher"]
    Lead --> Dispatch["Triage and routing"]
    Dispatch --> Specialists["Specialist agents"]
    Specialists --> Review["Deliverable review"]
    Review --> Result["Result returned to requester"]
    Review -->|Needs revision| Specialists
    Review -->|Needs a decision| Requester
```

The lead dispatcher is the default point of contact and handles business messaging questions and reply drafts. A dispatch specialist also handles triage, routing, and deliverable review. When a requester names a specialist, the dispatcher verifies the recipient and routes the work accordingly.

A handoff carries the objective, relevant context, allowed actions, expected output, and acceptance criteria. Review checks that the designated specialist responded, that the evidence is current and applicable, and that the deliverable meets the request. The task board tracks responsibility and follow-up. Claude and Codex can collaborate with the Grok Bot team on work tracked there.

## From data collection to human action

```mermaid
flowchart LR
    Collect["Cloud promotion data collectors"] --> Board["Operations dashboards"]
    Board --> Patrol["Automated monitoring and recovery checks"]
    Patrol -->|Known failure with an approved fix| Recover["Apply fix and verify recovery"]
    Recover --> Report["Record outcome"]
    Patrol -->|Needs human action| Alert["Notify the responsible person"]
    Patrol -->|Report only| Report
```

Cloud collectors retrieve delivery promotion data throughout the day. The operations dashboards surface that data, and the task board tracks outstanding work. The monitoring layer checks collectors, backups, and services. When an approved fix covers a known failure, it applies the fix and verifies recovery. Notifications are reserved for issues that need human action. The board inspection also keeps findings designated for reporting in its report.
