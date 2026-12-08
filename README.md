# Hospital Management System

**Concept / Architecture Study** · Shebayan technology

A shared front-desk view can expose clinical information to staff who only need to coordinate a visit. **Separate appointment operations from clinical access.**

[Portfolio hub](https://github.com/ThisRobiul/shebayantechnology-software-portfolio)

![Hospital Management System cover showing reception queue and encounter access.](assets/cover.png)

## Product and scope

For hospital reception teams, clinicians and diagnostic staff. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.

রিসেপশন, রোগীর সিরিয়াল ও চিকিৎসা নথিতে ভূমিকা অনুযায়ী তথ্য দেখানোর পরিকল্পনা এখানে আছে।



## Engineering decisions

- **Architecture:** Reception workspace → Encounter policy service → Clinical record store. Relational visit and billing boundaries, a restricted clinical store and audited access.
- **Consistency:** Use record and department policies on top of user roles. Approve emergency exceptions with a reason and scope. Record access in a restricted audit sink. Keep exports purpose-limited and no clinical text in general logs.
- **Trade-off:** A single patient identifier supports continuity, while separate record-level policies restrict different teams. Store exception reasons and send audit alerts.

![Reference architecture for Hospital Management System](assets/diagrams/architecture.png)

## Follow the workflow

1. Register a fictional patient.
2. Check in and allocate queue number.
3. Open encounter under assigned clinician.
4. Complete visit and export minimum billing metadata.

Intended outcome: A receptionist moves a fictional patient through check-in while only assigned care staff see the encounter.

## Features and operating roles

- Registration
- Doctor schedule and serial
- OPD encounter
- Diagnostic order
- Billing handoff
- Privacy audit

Receptionist coordinates attendance. Assigned clinician views encounter records. Lab operator records assigned order results. Billing staff sees billing items only.

## Data, API and security

The core model covers `visit` and related records. The reference write route is `POST /v1/visits` with a scoped receptionist. Use assignment or a time-bounded approved exception for clinical access. Audit reads as well as edits without recording clinical text in logs. Reception searches return limited appointment fields. Retention and access policy require Institutional approval and jurisdiction-specific review.

## UI, test strategy and deployment

[Workflow preview](docs/ui-ux-design.md) · [Proposed acceptance matrix](docs/testing.md) · [Deployment boundary](docs/deployment.md)

## Roadmap and limitations

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. Review prerequisites and next scope in the [roadmap](docs/roadmap.md).

## Technical documentation

[Overview](docs/overview.md) · [Problem Statement](docs/problem-statement.md) · [Requirements](docs/requirements.md) · [System Architecture](docs/system-architecture.md) · [Database Design](docs/database-design.md) · [Api Design](docs/api-design.md) · [Ui Ux Design](docs/ui-ux-design.md) · [User Roles](docs/user-roles.md) · [Workflows](docs/workflows.md) · [Security](docs/security.md) · [Testing](docs/testing.md) · [Deployment](docs/deployment.md) · [Technical Decisions](docs/technical-decisions.md) · [Roadmap](docs/roadmap.md) · [Limitations](docs/limitations.md)

## Portfolio and examples

[Examples](examples/sample-workflow.md) · [Reference OpenAPI](examples/openapi.json) · [Interview walkthrough](portfolio/interview-explanation.md) · [Architecture presentation](portfolio/project-presentation.md) · [LinkedIn post](portfolio/linkedin-post.md)

[Shebayan technology](https://shebayantechnology.com/) · [Robiul Islam](https://github.com/ThisRobiul)
