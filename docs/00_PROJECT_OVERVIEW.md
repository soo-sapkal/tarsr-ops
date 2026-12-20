# TARSR Operations Management Platform
## Project Overview and Product Requirements

**Document purpose:** Define the product vision, scope, users, modules, workflows, and business rules for the internal operations platform of Team Anantam Rocketry and Space Research (TARSR).

**Status:** Product requirements draft based on decisions discussed so far. Items explicitly marked **Open decision** require confirmation before implementation.

---

## 1. Product vision

Build a central internal platform for managing TARSR's people, work, attendance, projects, events, procurement, finance records, and technical documentation.

The platform should give members a clear place to understand what they need to do, record their work, request resources, and participate in team operations. Leadership should be able to understand the state of the organisation through reliable records and analytics rather than scattered spreadsheets, chats, and documents.

The platform is intended to become the team's operational source of truth.

## 2. Primary objectives

1. Maintain a central and accurate member directory.
2. Represent TARSR's organisational hierarchy and domain structure.
3. Record regular attendance and individual night work.
4. Enable members to create, execute, update, and complete tasks.
5. Make task responsibility and verification explicit.
6. Track projects and their work through tasks and milestones.
7. Organise team events and participant interest.
8. Manage purchase requests, consolidated procurement groups, payments, and supporting proofs.
9. Maintain a central repository of technical and administrative documentation.
10. Provide useful individual, domain, project, and team-level analytics.
11. Preserve an audit trail for important operational and financial actions.

## 3. Product principles

- **One source of truth:** Member, domain, task, attendance, procurement, and document records should not be duplicated in disconnected lists.
- **Role-based authority:** Access and actions are determined by the member's active role and applicable domain scope.
- **Traceability:** Important changes should retain who performed them and when.
- **Contribution over hours:** Attendance duration is useful context, but should not be treated as a substitute for quality or value of work.
- **Member initiative:** Members can identify useful work and create tasks rather than waiting for every task to be issued by leadership.
- **Clear accountability:** Every task has an executor and a person responsible for checking its outcome.
- **Historical integrity:** Role changes, domain changes, corrections, and status changes must not erase historical contributions.
- **Simple field operation:** Members should be able to use the platform from a mobile device during regular team operations and field activities.

## 4. Users

The platform serves:
- Managing Director
- Executive Director
- Director of Operations
- Project Director
- HR Manager
- Domain Leads
- Senior Engineers
- Junior Engineers
- Interns

Every member has an individual account. A member profile is the central record for identity, active designation, domain memberships, and operational history.

## 5. Main modules

### 5.1 Member and HR management
Member profiles, academic details, domain membership, designations, account status, role history, and team directory.

### 5.2 Role and permission management
The organisational hierarchy, one-person leadership positions, domain-scoped authority, and task assignment boundaries.

### 5.3 Attendance
Regular attendance sessions, check-in/check-out intervals, geofence verification, manual attendance, and correction requests.

### 5.4 Task management
Task creation, assignment, responsibility, contributors, progress, completion submission, verification, and task history.

### 5.5 Night operations
Individual night sessions, mandatory task association, multiple task entries per session, written end-of-session report, and lead verification.

### 5.6 Project management
Projects, project ownership, milestones, deliverables, linked tasks, deadlines, and progress. The exact project workflow is an **Open decision** and is not yet fully specified.

### 5.7 Event management
Event creation, event details, interested/not-interested responses, registration locking, event start and completion.

### 5.8 Procurement and finance
Purchase requests, request grouping, procurement lists, purchase tracking, payment entries, invoices, and expense reporting.

### 5.9 Documentation
Central storage and organisation of technical, project, testing, administrative, and procurement records.

### 5.10 Analytics
Team, member, domain, project, attendance, task, night-session, event, and finance reporting.

## 6. Typical operational flow

1. A member is added to the platform and receives an individual account.
2. The member is assigned one active designation and one or more domain memberships.
3. A member or authorised leader creates a task.
4. The task records who is responsible for checking it and who will execute it.
5. Members record progress and submit completed work for verification.
6. Attendance and night work are recorded through their respective workflows.
7. Members can submit purchase requests for materials or services needed by the team.
8. Leads consolidate requests into purchase groups.
9. An authorised senior role can process the consolidated list for purchasing.
10. The person who pays records the payment and uploads supporting proof.
11. Bills, payment records, and technical documents are retained in the central documentation system.
12. Leadership reviews the resulting operational and financial analytics.

## 7. Scope boundaries and exclusions

The following are not part of this operations platform's currently agreed scope:
- Walkie-talkie or push-to-talk communication.
- Bluetooth, Wi-Fi Direct, or mesh communication.
- Continuous/background GPS tracking.
- Attendance alarms or countdown-based closing alarms.
- Automatically locking event registration a fixed time before an event.

The separate offline walkie-talkie/mesh communication concept is not included in this project specification.

## 8. Data integrity and audit requirements

At minimum, preserve:
- Member role and domain membership history.
- Attendance creation and correction history.
- Task creation, assignment, progress, and verification history.
- Night-session report and verification history.
- Event creation, response, locking, and lifecycle history.
- Purchase request, grouping, purchasing, and payment history.
- Document upload and relevant record associations.

Where a record is corrected, the platform should retain the original value and the correction details rather than silently overwriting history.

## 9. Important unresolved product decisions

These points should be confirmed during product refinement:
1. Whether a member may hold more than one active domain membership while holding only one active designation. Current understanding: yes.
2. Whether members can create tasks in any domain they belong to, or only in a domain where they have been granted task access.
3. Whether a task involving multiple domains requires verification from every involved Domain Lead.
4. Whether purchase requests require individual approval before grouping, or whether a senior role can approve a consolidated group. The current workflow allows requests to be collected and grouped; approval mechanics need final confirmation.
5. Whether purchase-group closure is automatic at its deadline, manually controlled, or both.
6. Whether payments require a separate verification/reconciliation step after submission.
7. The exact project lifecycle, project creation authority, and project-level roles.
8. Whether attendance sessions can be created for multiple domains and how cross-domain eligibility is selected.
9. Whether event attendance after registration is recorded through a separate attendance mechanism.
10. Retention and access rules for sensitive HR and financial records.

## 10. Product success criteria

The platform should make it possible to answer reliably:
- Who is currently part of TARSR, and what is each member's role and domain?
- Who was present during a given session?
- What work was assigned, who executed it, and who verified it?
- What did a member contribute over a period?
- Which projects and tasks are delayed or awaiting verification?
- What work happened during night operations?
- Who expressed interest in an event?
- What materials have been requested and purchased?
- Who paid, how much was paid, and where is the proof?
- How much has been spent by category, project, or period?
- Where are the team's technical and administrative records?
