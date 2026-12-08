# Testing · Hospital Management System

## Proposed acceptance matrix

| Layer | Scenario | Expected outcome |
| --- | --- | --- |
| Unit | Apply domain rule at valid, minimum and invalid values | A receptionist moves a fictional patient through check-in while only assigned care staff see the encounter. |
| Integration | Front desk opens a clinical note | Denied. No protected state changes. |
| API | queue number unique per facility and day; role and assignment check before each clinical payload; audit actor/time index | Unassigned clinician requests the encounter |
| UI | Navigate the primary flow at 390px with keyboard and visible feedback | Controls remain reachable and outcomes are announced. |
| E2E | Register a fictional patient → Check in and allocate queue number → Open encounter under assigned clinician → Complete visit and export minimum billing metadata | Read attempt is denied and logged |
| Concurrency | Unassigned clinician denied | The domain constraint remains true and the rejected operation leaves no partial state. |
| Recovery | Stop the worker after commit and replay after restart | Effects are retried without duplicate records. |
| UAT | Operator reviews final record and history | Business owner signs off against acceptance statement. |

### Domain checks

- Reception cannot read notes.
- Unassigned clinician denied.
- Exception grants only bounded access.
- Audit records a read with no note contents.

### Evidence

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. The portfolio audit covers documentation and the portfolio website. The matrix above is a plan for product acceptance.
