# Database Design · Hospital Management System

## Reference relational model


```mermaid
erDiagram
    VISIT ||--o{ CLINICAL_NOTE : relates_to
    VISIT ||--o{ DIAGNOSTIC_ORDER : relates_to
    VISIT ||--o{ RECORD_ACCESS_LOG : relates_to
    VISIT {
        uuid id PK
        string patient_id
        string facility_id
        string queue_number
        string status
    }
    CLINICAL_NOTE {
        uuid id PK
        string visit_id
        string clinician_id
        string record_class
        string updated_at
    }
    DIAGNOSTIC_ORDER {
        uuid id PK
        string visit_id
        string assigned_lab_id
        string test_code
        string status
    }
    RECORD_ACCESS_LOG {
        uuid id PK
        string visit_id
        string actor_id
        string purpose
        string accessed_at
    }
```

| Table | Primary key | Domain fields |
| --- | --- | --- |
| `visit` | `id` | patient_id, facility_id, queue_number, status |
| `clinical_note` | `id` | visit_id, clinician_id, record_class, updated_at |
| `diagnostic_order` | `id` | visit_id, assigned_lab_id, test_code, status |
| `record_access_log` | `id` | visit_id, actor_id, purpose, accessed_at |

**Constraints and indexes:** queue number unique per facility and day; role and assignment check before each clinical payload; audit actor/time index. Use record and department policies on top of user roles. Approve emergency exceptions with a reason and scope. Record access in a restricted audit sink. Keep exports purpose-limited and no clinical text in general logs.

Use a stable primary key for each row and foreign keys for the modeled parent relationships. Materialize foreign key columns from the child reference fields where the business association is direct. Canonical rule, period, device and deployment metadata may be independently owned in a full model. Prevent cross-tenant foreign references with scope-aware keys or equivalent constraints. Use staged additive migrations, backfill fixtures, validate constraints and deploy readers before removing any legacy fields.
