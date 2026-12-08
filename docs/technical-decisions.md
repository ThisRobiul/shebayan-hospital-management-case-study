# Technical Decisions · Hospital Management System

## Decision record

**Workflow:** Separate appointment operations from clinical access.

Use assignment or a time-bounded approved exception for clinical access. Audit reads as well as edits without recording clinical text in logs. Reception searches return limited appointment fields. Retention and access policy require Institutional approval and jurisdiction-specific review.

**Trade-off:** A single patient identifier supports continuity, while separate record-level policies restrict different teams. Store exception reasons and send audit alerts.

**Technology:** Relational visit and billing boundaries, a restricted clinical store and audited access.

**Revisit trigger:** Reconsider the design when acceptance shows that it cannot operations can complete without exposing clinical notes, or when measured throughput or regulatory requirements justify a different model.
