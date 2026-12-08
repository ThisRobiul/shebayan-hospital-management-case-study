# Requirements · Hospital Management System

## Functional requirements

| ID | Module | Primary role | Preconditions | Behaviour and acceptance |
| --- | --- | --- | --- | --- |
| HOSPITAL-MANAGEMENT-01 | Registration | Reception | Scope and state must be valid | Configure the scoped record; unauthorized or invalid transitions return an actionable error. |
| HOSPITAL-MANAGEMENT-02 | Doctor schedule and serial | Clinician | Scope and state must be valid | Operate the scoped record; unauthorized or invalid transitions return an actionable error. |
| HOSPITAL-MANAGEMENT-03 | OPD encounter | Diagnostic Staff | Scope and state must be valid | Review the scoped record; unauthorized or invalid transitions return an actionable error. |
| HOSPITAL-MANAGEMENT-04 | Diagnostic order | Diagnostic Staff | Scope and state must be valid | Control the scoped record; unauthorized or invalid transitions return an actionable error. |
| HOSPITAL-MANAGEMENT-05 | Billing handoff | Diagnostic Staff | Scope and state must be valid | Reconcile the scoped record; unauthorized or invalid transitions return an actionable error. |
| HOSPITAL-MANAGEMENT-06 | Privacy audit | Diagnostic Staff | Scope and state must be valid | Audit the scoped record; unauthorized or invalid transitions return an actionable error. |

Primary operation requires a scoped actor, valid fields (`appointment`, `arrival`) and a valid state. The service shall reject an invalid payload, a stale version or missing permissions without committing business effects. Repeat the command with its original request key to retrieve its result where replay is supported.

### Feature acceptance scenarios

- Reception cannot read notes.
- Unassigned clinician denied.
- Exception grants only bounded access.
- Audit records a read with no note contents.

### Scope inventory

- Patient Registration
- Doctor Management
- Doctor Appointment
- Serial and Queue Management
- Reception Dashboard
- OPD Workflow
- Billing and Payments
- Diagnostic Test Management
- Staff Management
- Hospital Administration
- Patient Reports
- Electronic Medical Records Design
- Prescription Management
- Department Management
- Bed Management
- Lab Information Workflow
- Medical Data Privacy
- Audit Trails
- Healthcare Interoperability Concepts

## Non-functional requirements

- **Performance:** Index the operator’s scoped search path and measure list and posting latency using a representative test fixture. Establish numeric budgets during discovery.
- **Reliability:** Persist domain writes atomically. Introduce a durable outbox for job delivery that crosses the transaction boundary.
- **Availability and recovery:** Carry out a staged backup restore and verify persisted records and authorization before approving production cutover.
- **Accessibility and localization:** Support keyboard-only navigation, accessible names and status announcements. Format locale-specific amounts and dates according to the operator’s configured locale.
- **Maintainability:** Keep domain transitions behind a service interface with targeted input contracts and versioned migrations.
- **Observability:** Record operation outcomes and latency with correlation IDs and alert on failed jobs or inconsistent projections. Apply purpose-specific retention.
