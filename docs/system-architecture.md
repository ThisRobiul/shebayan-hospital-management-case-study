# System Architecture · Hospital Management System

## Component boundary


```mermaid
flowchart LR
    A["Reception workspace"] --> B["Encounter policy service"]
    B --> C["Clinical record store"]
    B --> D["Restricted audit export"]
```

| Component | Ownership |
| --- | --- |
| Reception workspace | Collects role-scoped inputs and presents the result. |
| Encounter policy service | Authorizes the operation, validates state and coordinates the write. |
| Clinical record store | Owns transactions and canonical records for this case study. |
| Restricted audit export | Receives scoped work or reads committed records, with independent retries when necessary. |

**Technology decision:** Relational visit and billing boundaries, a restricted clinical store and audited access.

**Write path:** Use assignment or a time-bounded approved exception for clinical access. Audit reads as well as edits without recording clinical text in logs. Reception searches return limited appointment fields. Retention and access policy require Institutional approval and jurisdiction-specific review.

**Scale:** Keep the authoritative domain store in one transaction boundary. Optimize read-heavy reporting with a scoped projection and add background capacity for external work when measured load warrants it.
