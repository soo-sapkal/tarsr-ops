# Notifications, Auditability, and Open Product Decisions

## 1. Notifications

The platform should have a central notification centre for relevant operational updates.

Potential notification events:
- Task assignment.
- Task responsibility or executor changes.
- Task progress or blocker updates.
- Completion submitted for verification.
- Task verification or changes requested.
- Attendance correction decision.
- Leave or unavailability decision.
- Night report awaiting verification.
- Night report verified or sent back.
- Event published or updated.
- Event registration locked.
- Event started, completed, or cancelled.
- Purchase request status changed.
- Purchase group opened or closed.
- Procurement list ready for processing.
- Payment record submitted or updated.
- Important administrative announcement.

Notifications should be relevant to the recipient's role and involvement. The platform must not reintroduce alarm/countdown functionality that has been excluded.

## 2. Announcements

A central announcement facility may be used for:
- Team-wide notices.
- Domain-specific announcements.
- Project updates.
- Event notices.
- Operational instructions.

The exact roles allowed to publish announcements and whether announcements require acknowledgement are open decisions.

## 3. Audit trail

Important actions must be traceable.

At minimum, audit:
- Member creation and profile changes.
- Role assignments, transfers, and vacancies.
- Domain membership changes.
- Attendance creation and correction.
- Task creation, assignment, progress, and verification.
- Night-session submission and verification.
- Event creation, response, locking, and lifecycle changes.
- Purchase request creation and status changes.
- Purchase group creation, membership changes, closure, and reopening.
- Purchase/order status changes.
- Payment record creation and correction.
- Document upload, replacement, and association changes.
- Permission or organisational setting changes.

An audit record should include:
- Actor.
- Actor's active role at the time.
- Action.
- Target record.
- Timestamp.
- Previous and new values where applicable.
- Reason or comment where required.

## 4. Historical integrity

- Do not silently overwrite important records.
- Role changes must not rewrite historical actions.
- Domain removal must not erase historical contributions.
- Attendance corrections must retain original values.
- Task verification decisions must remain visible in history.
- Financial records and supporting proof must remain traceable.
- Document revisions should preserve prior versions where appropriate.

## 5. Privacy and access

The platform contains member, attendance, performance, and financial information. Access should be role- and scope-aware.

The exact retention periods, export restrictions, and privacy policy need to be established by TARSR before deployment.

## 6. Explicit exclusions

Do not include these features as part of this operations platform unless the product owner later changes scope:
- Walkie-talkie or push-to-talk.
- Bluetooth communication.
- Wi-Fi Direct communication.
- Mesh or multi-hop device communication.
- Continuous/background GPS monitoring.
- Attendance alarms.
- Automatic event locking one hour before the event.
- Alarm-based session closing reminders.

## 7. Open product decisions

The following are intentionally left open rather than invented:

### Organisation and permissions
1. Can members create tasks in every domain they belong to, or must they be explicitly granted access?
2. Can a member hold multiple domain memberships while having only one active designation? Current understanding says yes.
3. What happens if a member is removed from a domain while they still own an active task?
4. Are same-level assignments allowed in all execution roles, as implied by the “same level or below” rule?

### Tasks and projects
5. Does a multi-domain task need approval from each involved Domain Lead, or only its primary checker?
6. Who can create projects?
7. Who appoints a Project Lead?
8. What is the formal project lifecycle and approval workflow?
9. Can tasks be reassigned after work begins, and who can do so?

### Attendance and night work
10. Which roles can create regular attendance sessions?
11. What are the full cross-domain manual attendance permissions?
12. What are the detailed leave approval rules?
13. If a night session involves multiple domains, do all relevant Domain Leads need to verify it?

### Procurement and finance
14. Are individual requests approved before grouping, or is the consolidated group approved?
15. Does a purchase group close automatically at its deadline, manually, or both?
16. Can a closed group be reopened, and who can do so?
17. Does the platform place orders, or does it prepare and track orders placed externally?
18. Is a payment verification/reconciliation step required?
19. Who can correct a submitted payment record?
20. What are the final expense categories and required domain/project associations?

### Documentation and reporting
21. What are the final document access levels?
22. Which documents require version approval?
23. Which reports must be exportable, and in what formats?
24. What personal and financial information should be restricted from ordinary members?

### General operations
25. Which roles can publish team-wide announcements?
26. Which notifications are mandatory versus optional?
27. What record-retention periods should apply?
28. Are performance reviews, skill matrices, training, inventory, asset management, and expense budgets part of the first release or later phases?

## 8. Implementation guidance

These documents describe product behaviour and business rules, not a mandated technical architecture.

Before implementation:
- Resolve open decisions that materially affect permissions, financial controls, or record structure.
- Keep the agreed exclusions out of scope.
- Do not silently invent new approval layers.
- Preserve auditability and historical data.
- Treat role occupancy limits as enforced business rules.
- Keep source records central and link related records rather than creating disconnected duplicates.
