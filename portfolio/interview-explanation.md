# Interview walkthrough

Open with the user handoff: reception → clinician → diagnostic staff. Explain the consequence of failure using this scenario: A shared front-desk view can expose clinical information to staff who only need to coordinate a visit.

Describe how the service and datastore protect the primary write. Use assignment or a time-bounded approved exception for clinical access. Audit reads as well as edits without recording clinical text in logs. Reception searches return limited appointment fields. Retention and access policy require Institutional approval and jurisdiction-specific review.

Explain the trade-off. A single patient identifier supports continuity, while separate record-level policies restrict different teams. Store exception reasons and send audit alerts.

Close with the acceptance criteria and the evidence boundary. A receptionist moves a fictional patient through check-in while only assigned care staff see the encounter. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.
