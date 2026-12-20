# Documentation Management and Analytics

## Part A — Documentation Management

### 1. Purpose

The documentation module is the central repository for TARSR's technical, project, testing, administrative, and procurement records.

The goal is to organise documents and connect them to the real operational records they describe.

### 2. Document categories

The repository should support categories such as:
- Technical reports.
- Project documentation.
- Design files and drawings.
- CAD and engineering files.
- Testing and experiment reports.
- Manuals and operating procedures.
- Meeting minutes.
- Competition documents.
- Research material.
- Administrative documents.
- Procurement records.
- Bills, invoices, and payment proofs.
- Training and onboarding material.

Categories should be extensible and maintainable by authorised users.

### 3. Document metadata

A document record should support:
- Document title.
- Description.
- Category.
- Project association.
- Domain association.
- Related task, event, purchase group, or payment.
- Uploaded by.
- Upload date and time.
- Version or revision information, where needed.
- Tags.
- Access classification, if the team decides to use one.

### 4. Linking documents to operational records

Documents should be attachable to the records they support.

Examples:
- A test report linked to a project and relevant task.
- A design drawing linked to a project and domain.
- A purchase invoice linked to a payment and purchase group.
- A meeting record linked to an event or meeting.
- A night-session attachment linked to its session report.

The same document should not need to be uploaded repeatedly to unrelated folders merely to make it visible from different records. The platform should support references or associations to a central document record.

### 5. Search and organisation

Users should be able to find documents by:
- Title.
- Category.
- Project.
- Domain.
- Date.
- Uploader.
- Tags.
- Related task or purchase record.

The exact folder structure and access rules remain to be finalised. Senior leadership roles have shared access to team documentation; the Project Director does not have exclusive document access.

### 6. Document history

Where a document is replaced or revised, the platform should retain appropriate version history rather than silently losing the previous version.

Record upload and replacement actions with the responsible user and timestamp.

---

## Part B — Analytics and Reporting

### 7. Purpose

Analytics should help leadership understand team operations and member contributions. It should not reduce performance to a single score or rank members solely by attendance hours.

### 8. Team dashboard

Potential team-wide metrics:
- Active members.
- Members by academic year and designation.
- Domain membership counts.
- Current attendance.
- Attendance trends.
- Active tasks.
- Completed and verified tasks.
- Tasks awaiting verification.
- Overdue tasks.
- Active projects and milestone status.
- Night sessions and pending reports.
- Upcoming and completed events.
- Procurement requests and open purchase groups.
- Expenditure by category and period.

### 9. Individual member profile analytics

Potential individual metrics:
- Attendance history and frequency.
- Recorded presence duration.
- Tasks created.
- Tasks assigned.
- Tasks completed.
- Tasks verified.
- Contribution records.
- Projects participated in.
- Night sessions and reports.
- Event participation.
- Skills and training records, if those modules are introduced.
- Lead feedback or performance review history, if introduced.

The system should distinguish assigned tasks from actual contributions and verified outcomes.

### 10. Domain analytics

Potential domain metrics:
- Member list and designation distribution.
- Attendance trends.
- Task distribution.
- Task completion and verification.
- Pending and overdue tasks.
- Night operations.
- Project participation.
- Procurement expenditure associated with the domain.
- Technical documents and reports.

### 11. Project analytics

Potential project metrics:
- Project status.
- Milestone completion.
- Task status.
- Work awaiting verification.
- Participation by domain.
- Blockers and issues.
- Linked documentation.
- Project expenditure, where linked finance records exist.

### 12. Finance analytics

Finance reporting is described in the Procurement and Finance document. It should connect with project, domain, and team dashboards without duplicating the source payment records.

### 13. Performance interpretation

The platform should not:
- Treat longer attendance as automatically better performance.
- Rank members solely by hours spent.
- Assume task assignment equals contribution.
- Assume task completion without verification equals accepted output.

It should distinguish:
- Presence.
- Work activity.
- Assigned responsibility.
- Actual contribution.
- Verified outcome.
- Collaboration.
- Consistency over time.

Any composite performance scoring system is an **Open decision** and should not be invented during implementation.

### 14. Reports and exports

The system should support relevant reports and exports for:
- Team directory.
- Attendance.
- Task status and contribution.
- Project progress.
- Night operations.
- Event participation.
- Procurement and finance.
- Domain analytics.

PDF, spreadsheet, and CSV export are useful candidate formats; final export requirements can be confirmed during detailed design.
