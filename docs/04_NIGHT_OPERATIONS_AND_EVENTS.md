# Night Operations and Event Management

## Part A — Individual Night Operations

### 1. Purpose

Night operations record individual work performed outside the regular attendance workflow. They are not a shared group attendance session created by a leader.

### 2. Starting a night session

Any eligible member can start their own night session.

A night session:
- Belongs to one member.
- Does not require GPS.
- Does not require an alarm or countdown.
- Is independent of regular attendance.
- Must have task association.

### 3. Mandatory task association

A member must have at least one task associated with a night session. A member should not be able to start or record a night session as unallocated general time.

A member can work on multiple tasks in one night session.

Example:
- Start a night session at 9:15 PM.
- Work on Task A.
- Switch to Task B.
- Switch to Task C.
- End the session after midnight.

The system should preserve this as one continuous night session even when it crosses a calendar date boundary.

### 4. Task entries within a session

A night session should support multiple task entries or work segments.

For each segment, the platform may record:
- Task.
- Start and end time or sequence.
- Work description.
- Progress or outcome.
- Optional attachment.

Members should be able to switch tasks without ending the night session.

### 5. End-of-session report

Every completed night session requires a mandatory short written report, ideally a concise paragraph.

The report should summarise:
- Work performed.
- Tasks addressed.
- Results or outcomes.
- Pending issues.
- Next steps, where relevant.

Attachments may be supported but should not replace the mandatory written report.

### 6. Verification

The relevant Domain Lead must verify the night report/session.

The reviewer can:
- Verify the report.
- Request clarification.
- Reject the report or ask for more work.

The system should record reviewer, decision, timestamp, and comments.

The verification concerns the reported work and outcomes. It should not silently change the recorded session times.

If a session covers multiple domains, the exact multi-lead review rule remains an **Open decision**.

### 7. Night-session records and analytics

Retain:
- Member.
- Start and end timestamps.
- Task entries.
- Associated domains and projects.
- Written report.
- Attachments.
- Verification status and history.

Analytics may show night-session frequency, task distribution, reports awaiting verification, and verified contributions. Night hours should not be treated as a standalone productivity score.

---

## Part B — Event Management

### 8. Purpose

The event module organises launches, testing, competitions, meetings, workshops, field visits, and other TARSR activities.

### 9. Event creation

An authorised member or team lead can create an event. The creator and the event's designated Point of Contact (POC) may be different people.

Suggested event information:
- Event name.
- Description.
- Category.
- Date.
- Start and end time.
- Location.
- Creator.
- POC.
- Instructions or preparation notes.
- Optional capacity.
- Registration state.

### 10. Event responses

Members can respond:
- Interested.
- Not interested.
- No response.

No response is distinct from Not interested.

The event view should show counts for all three states. Interested means the member has expressed interest; it does not automatically prove actual attendance.

### 11. Event lifecycle

A proposed lifecycle:

1. Draft.
2. Published / registration open.
3. Locked.
4. Started.
5. Completed.
6. Cancelled, if necessary.

The creator or an authorised administrator can lock registration and start the event according to their decision.

### 12. Manual locking

Event registration must not automatically lock one hour before the event.

The creator or authorised administrator decides when to lock the event. The platform should record who locked it and when.

Locking should prevent further registration-response changes according to the event's configured rules. The event's operational information can still be updated by authorised users if necessary.

### 13. Event start and completion

After the event is locked, the creator or authorised person can start it.

At completion, the platform may support an event report containing:
- Summary.
- Actual participants.
- Outcomes.
- Issues or observations.
- Photos and documents.

The event's interested list is not the same as an attendance register. Actual attendance should be recorded separately if the team needs it.

### 14. Event notifications

Notify relevant members about:
- Event publication.
- Registration status.
- Event updates.
- Registration locking.
- Event starting or cancellation.

Notifications are not alarms or automatic countdowns.
