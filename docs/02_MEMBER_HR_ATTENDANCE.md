# Member Management, HR, and Attendance

## 1. Member accounts

Every TARSR member has an individual account. The member profile is the central record for identity, organisational placement, and operational history.

Suggested profile fields:
- Full name.
- Contact details.
- College and department.
- Academic year.
- Joining date.
- Active designation.
- Domain memberships.
- Account status.
- Reporting or supervising lead relationships, where applicable.
- Profile photograph, if the team chooses to use one.

The final list of mandatory personal fields and privacy rules remains to be confirmed.

## 2. Member categories and designations

The platform should distinguish:
- Academic year or student category.
- Organisational designation.
- Domain membership.

These are separate concepts. For example, a third-year student may be a Senior Engineer in two domains. Academic year must not be inferred from designation.

## 3. Member lifecycle

A member record should support:
- New member creation.
- Account activation.
- Domain assignment and removal.
- Designation assignment and transfer.
- Temporary unavailability or leave.
- Account deactivation or offboarding.

Historical tasks, attendance, reports, and contributions must remain available after a member leaves or changes role.

## 4. Domain memberships

Members can belong to multiple domains. Membership is maintained centrally in the member profile.

The platform must:
- Display the member in every active domain roster.
- Update domain rosters when memberships change.
- Apply domain-scoped access based on active memberships and roles.
- Preserve historical work in a domain after membership ends.
- Avoid deleting task, attendance, or project records when a member is removed from a domain.

## 5. Regular attendance

Regular attendance is separate from night operations.

An authorised user or Domain Lead can create a regular attendance session. A session may contain:
- Session name.
- Date.
- Start and end time.
- Location.
- Geofence radius.
- Eligible members, domains, or member categories.
- Description or purpose.

The exact set of roles allowed to create sessions is still to be confirmed.

## 6. Check-in and check-out

For a regular geofenced session:
- A member checks in through the app.
- The platform verifies the member's location at check-in against the session geofence.
- The check-in timestamp and verification information are recorded.
- The member checks out when leaving.
- The checkout timestamp is recorded.

GPS is required only for the applicable regular geofenced check-in flow. There is no continuous or background GPS tracking.

GPS is not required for:
- Checkout.
- Night sessions.
- Manual attendance creation.
- Attendance correction.

## 7. Multiple attendance intervals

A member may leave and return during one operational session.

The system should support multiple check-in/check-out intervals within the same session and calculate total attendance duration from the recorded intervals.

A member must not have two simultaneously active attendance records.

Example:
- Check in at 6:00 PM.
- Check out at 7:00 PM.
- Check in again at 7:30 PM.
- Check out at 9:00 PM.

Total recorded presence is 2 hours 30 minutes.

## 8. Eligibility and academic-year policy

The discussed default is:
- First-year students generally begin regular attendance from 6:00 PM.
- Second-, third-, and fourth-year students have more flexible working-time eligibility.

The platform should allow the team to configure eligibility rules rather than hard-code a single permanent schedule.

## 9. Manual attendance

Manual attendance is separate from GPS check-in.

Agreed permissions:
- A Domain Lead can manually add attendance for members of their own domain.
- HR Manager or Director of Operations can manually add attendance for first-year students.
- Manual attendance does not require GPS.

A manual attendance entry should record:
- Member.
- Date and attendance interval or time.
- Person who added it.
- Creation timestamp.
- Reason or explanation.
- Relevant session, if applicable.

Cross-domain manual attendance and permissions for other senior roles need confirmation.

## 10. Attendance correction requests

Members should be able to request correction when:
- A check-in or checkout was missed.
- A recorded time is incorrect.
- An attendance record is associated with the wrong session.

A correction request should include:
- Existing record, if one exists.
- Requested corrected time or value.
- Reason.
- Supporting explanation or attachment, if needed.

An authorised reviewer can approve or reject the request. The system must preserve:
- Original value.
- Requested value.
- Reviewer.
- Decision.
- Decision timestamp.
- Reason for the decision.

Creating a missing manual attendance record and correcting an existing record should remain distinguishable.

## 11. Absence and availability

Members should be able to declare:
- Planned leave.
- Session-specific unavailability.
- Emergency absence.
- Official external team work.

The appropriate lead or HR role can review the declaration where required. Availability information should be visible to people assigning work so that tasks can be planned sensibly.

An absence must not erase or change task history.

The exact approval rules and leave categories remain to be refined.

## 12. Attendance analytics

Useful views include:
- Member attendance history.
- Attendance frequency.
- Total recorded presence.
- Session-wise attendance.
- Domain attendance overview.
- Team-wide attendance trends.
- Manual attendance and correction history.

Attendance duration should not be used as the sole measure of productivity or member value.
