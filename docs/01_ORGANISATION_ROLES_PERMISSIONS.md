# Organisation, Roles, and Permissions

## 1. Purpose

Define TARSR's organisational structure, role occupancy rules, domain membership model, and authority boundaries used throughout the operations platform.

## 2. Organisational hierarchy

The agreed hierarchy is:

1. Managing Director
2. Executive Director
3. Senior leadership tier:
   - Director of Operations
   - Project Director
   - HR Manager
4. Domain Leads
5. Senior Engineers
6. Junior Engineers
7. Interns

The three senior leadership roles have the same general permission level. Their titles describe organisational responsibilities; they do not create exclusive access restrictions in the platform.

## 3. Role occupancy rules

| Designation | Active holders allowed |
|---|---:|
| Managing Director | Exactly one |
| Executive Director | Exactly one |
| Director of Operations | Exactly one |
| Project Director | Exactly one |
| HR Manager | Exactly one |
| Domain Lead | One per domain |
| Senior Engineer | Multiple |
| Junior Engineer | Multiple |
| Intern | Multiple |

Each higher leadership designation has one active holder at a time. Each domain has one active Domain Lead at a time. Multiple members may hold the three execution designations within the same domain.

A member may hold only one active organisational designation at a time. A member may, however, belong to multiple domains while retaining that single designation.

## 4. Role history and vacancies

- A role change must end the previous active role assignment and create a new assignment.
- The previous holder's historical actions remain attributed to that person.
- A role becoming vacant must not delete the role or its history.
- A replacement can be assigned to the vacant role by an authorised higher authority.
- The platform should show current holder and historical holders separately.
- The platform must prevent two active holders from being assigned to a single-occupant designation or the same Domain Lead position.

## 5. Domain membership

A member may belong to more than one domain.

Examples of domains include:
- Design and Aero
- Structures and Analysis
- Automation and ML
- Propulsion
- Avionics and Communications
- Recovery Systems
- Payload Systems
- Business and Operations

Domain membership should be maintained centrally in the member profile. The platform must not maintain disconnected duplicate member lists for each module.

When a member is added to or removed from a domain:
- Domain rosters update.
- Domain-scoped task eligibility and visibility update according to permissions.
- Domain analytics update.
- Historical contributions remain intact.
- Existing task and attendance history is not deleted.

**Open decision:** Whether every member has a primary domain in addition to other memberships has not been confirmed. Do not assume a primary domain is mandatory.

## 6. Permission principles

1. Permissions are inherited from the member's active role.
2. Domain Leads have domain-scoped authority where the action concerns their own domain.
3. The Managing Director and Executive Director have identical top-level permissions.
4. Director of Operations, Project Director, and HR Manager have the same general permissions.
5. The HR Manager has an additional consolidated team-analytics facility.
6. The Project Director does not have exclusive access to documents; senior leadership access to documents is shared.
7. Members can create tasks and initiate their own night sessions, subject to the task and night-session rules.
8. A user cannot assign a task to someone above their organisational level.
9. The platform must check both role level and relevant domain/team scope.

## 7. Permission overview

### 7.1 Managing Director and Executive Director

Both roles have identical organisational authority:
- Access and manage all modules.
- Access all member and domain records.
- Manage roles and organisational structure.
- Access all tasks, projects, attendance, events, finance, and documentation.
- Manage procurement and finance workflows.
- Access team-wide analytics.
- Manage platform-level organisational settings and permissions.
- Override operational decisions where appropriate.

### 7.2 Director of Operations, Project Director, and HR Manager

These roles have the same general permissions:
- Access all team modules and records.
- Manage and process procurement workflows.
- Access financial records, bills, payment proofs, and expenditure reports.
- Access all team documentation.
- Manage tasks, projects, events, and attendance.
- View team-wide analytics.
- Perform the operational actions allowed to their shared senior-leadership tier.

Additional HR Manager facility:
- A consolidated analytical database of the complete team.
- Member academic year and department.
- Domain memberships and designations.
- Attendance history and presence statistics.
- Task assignment, completion, and verification history.
- Individual contribution and productivity records.
- Night sessions and reports.
- Event participation.
- Member activity and performance history.

This is an additional HR-oriented analytical view, not a restriction on other senior leaders accessing underlying records they are otherwise permitted to view.

### 7.3 Domain Leads

Within their respective domain, Domain Leads can:
- View the domain's member list.
- Assign tasks to eligible members in their team.
- Monitor task progress.
- Verify task completion.
- Review night-session reports associated with their domain.
- Manually add attendance within their permitted domain scope.
- View domain attendance, productivity, task, and contribution analytics.
- Manage domain operational activities.

A Domain Lead must not automatically receive authority over another domain merely because a member belongs to both domains.

### 7.4 Senior Engineers, Junior Engineers, and Interns

These are multi-occupant roles. Members can:
- View and work on assigned tasks.
- Update task progress.
- Submit work for verification.
- Create and initiate tasks.
- Start their own night sessions.
- Submit mandatory night-session reports.
- Participate in events.
- Submit purchase requests.
- View information made available to their role and domain membership.

Their ability to assign tasks is governed by the hierarchy and team-scope rules below.

## 8. Task assignment authority

The agreed general rule is:

**A person may assign a task to someone at their own organisational level or below, but not to someone above their level.**

Illustrative assignment boundaries:

| Assigning role | Eligible recipient levels |
|---|---|
| Managing Director | All levels |
| Executive Director | All levels |
| Director of Operations | Domain Leads and below |
| Project Director | Domain Leads and below |
| HR Manager | Domain Leads and below |
| Domain Lead | Their domain's Senior Engineers, Junior Engineers, and Interns |
| Senior Engineer | Eligible Senior Engineers, Junior Engineers, and Interns within permitted team scope |
| Junior Engineer | Eligible Junior Engineers and Interns within permitted team scope |
| Intern | Interns within permitted team scope |

The precise meaning of “same level” for members who have multiple domain memberships should be enforced consistently. A member's single active designation determines their organisational level; domain membership determines the scope in which they can act.

**Open decision:** Whether a Senior Engineer can assign work to another Senior Engineer, and whether a Junior Engineer can assign work to another Junior Engineer, should be confirmed if the table above is to be treated as final. The general rule says same level or below, so the table reflects that interpretation.

## 9. Task responsibility is not the same as role authority

A task can be created by one person, checked by another, and executed by one or more other members.

The task's primary checker is a task-level responsibility. It does not have to be the same person who created the task or the person who holds the highest organisational designation.

## 10. Attendance permissions already discussed

- A Domain Lead can manually add attendance for members of their own domain.
- HR Manager or Director of Operations can manually add attendance for first-year students.
- GPS is not required for manual attendance.
- Attendance correction is a separate workflow from creating a manual attendance record.

Some additional attendance permissions for senior leadership and cross-domain cases remain to be finalised.

## 11. Procurement permissions

- Members can submit purchase requests.
- Senior leadership roles can manage procurement groups and process consolidated purchase lists.
- Director of Operations, Project Director, HR Manager, Managing Director, and Executive Director have the same procurement permissions.
- The person who actually pays can submit the payment record and proof, even if they did not request the item.
- Payment submission and purchase approval are distinct actions.

## 12. Access control and audit

Every privileged action should record:
- Actor.
- Active role at the time.
- Relevant domain or project scope.
- Action performed.
- Target record.
- Timestamp.
- Previous and new values where applicable.

Role changes must not rewrite the role or authority under which a historical action occurred.
