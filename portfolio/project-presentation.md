# Architecture presentation

1. Introduce hospital reception teams, clinicians and diagnostic staff and the workflow issue. A shared front-desk view can expose clinical information to staff who only need to coordinate a visit.
2. Show the workflow: Register a fictional patient → Check in and allocate queue number → Open encounter under assigned clinician → Complete visit and export minimum billing metadata.
3. Walk through [the component boundary](../docs/system-architecture.md) and [the data model](../docs/database-design.md).
4. Discuss the main trade-off. A single patient identifier supports continuity, while separate record-level policies restrict different teams. Store exception reasons and send audit alerts.
5. Demonstrate a failure scenario: Front desk opens a clinical note.
6. Close with the current status and [roadmap](../docs/roadmap.md).
