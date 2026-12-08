# Security · Hospital Management System

## Defensive design

- **Authentication:** Use a server-managed session or short-lived access token appropriate for the client and a revocable refresh mechanism.
- **Authorization:** Use record and department policies on top of user roles. Approve emergency exceptions with a reason and scope. Record access in a restricted audit sink. Keep exports purpose-limited and no clinical text in general logs.
- **Exposure:** Scope the API and screens to each role. Check this explicit denial scenario: Front desk opens a clinical note.
- **Sensitive data:** Limit payload fields and exports to operational need. Restrict backups, avoid raw payloads in logs and apply authorized retention.
- **Validation:** Validate input size, types, limits and enum values server-side. Use parameterized persistence and controlled rendering of rich text.
- **Transport and secrets:** Enforce HTTPS, use environment-managed secrets, restrict service identities, isolate the data tier and scope deployment access.
- **Audit:** Log business state transitions, changes to access policy and sensitive operations with a correlation ID and scoped actor reference.
- **Review reference:** [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) informs release acceptance. Domain-specific regulatory obligations require separate verification.
