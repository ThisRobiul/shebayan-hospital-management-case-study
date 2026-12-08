# Workflows · Hospital Management System

## Primary flow

1. Register a fictional patient.
2. Check in and allocate queue number.
3. Open encounter under assigned clinician.
4. Complete visit and export minimum billing metadata.

### Business process

```mermaid
flowchart TD
    S0["Register a fictional patient"] --> S1
    S1["Check in and allocate queue number"] --> S2
    S2["Open encounter under assigned clinician"] --> S3
    S3["Complete visit and export minimum billing metadata"]
```

### Request and retry

```mermaid
sequenceDiagram
    actor U as Receptionist
    participant A as Encounter policy service
    participant S as Clinical record store
    U->>A: POST /v1/visits
    A->>S: Check scope, key and current state
    alt First valid write
        S-->>A: Commit and return CHECKED_IN
    else Same key and payload
        S-->>A: Return recorded result
    else Version or payload conflict
        S-->>A: Reject update
    end
    A-->>U: Record, replay or conflict
```

### Domain lifecycle

```mermaid
stateDiagram-v2
    [*] --> Scheduled
    Scheduled --> CheckedIn
    CheckedIn --> InConsultation
    InConsultation --> Completed
    Scheduled --> Cancelled
    CheckedIn --> NoShow
```

Scheduling and reception state are separate from clinical document access and processing status.
