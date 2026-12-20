# Task Management and Project Management

## 1. Purpose

Task management is the core accountability workflow. Members should be able to initiate useful work, leaders should be able to assign and coordinate work, and completion should be checked by an identified responsible person.

Project management groups related tasks and deliverables into larger engineering or organisational efforts.

## 2. Task creation

Any member can create and start a task when they identify useful work. Leads do not have to originate every task.

A task may also be created by a lead or senior authority and assigned through the organisational hierarchy.

Suggested task fields:
- Title.
- Description.
- Domain.
- Related project, if any.
- Priority.
- Deadline.
- Creator.
- Primary responsible/checking person.
- Executor or executors.
- Contributors.
- Attachments.
- Subtasks, if needed.
- Estimated effort, if useful.
- Current status.
- Progress updates.

## 3. Responsibility model

Each task should make three responsibilities clear:

1. **Task creator / assigning authority:** Who created or issued the task.
2. **Primary task checker / responsible person:** Who is accountable for monitoring and checking the task's outcome.
3. **Task executor(s):** Who actually performs the work.

These may be different people.

### Hierarchical assignment example

An Executive Director creates a task for a domain:
- The Domain Lead is designated as the primary task checker.
- The Domain Lead assigns the execution work to an engineer or intern.
- The engineer performs the task.
- The Domain Lead checks the submitted result.

### Direct assignment example

A senior authority assigns a task directly to one member:
- The member is the sole executor.
- A designated checker is recorded.
- The checker verifies the result.

If only one person is assigned as executor, the task is treated as a single-person task. The platform must not require artificial extra assignees.

## 4. Task assignment hierarchy

A person may assign a task to a member at their own organisational level or below, not above their level.

The active designation determines organisational level. Domain membership determines the scope in which the person can assign or manage work.

A Domain Lead assigns work within their own domain team. Senior leadership can assign work to Domain Leads and members below them according to their role permissions.

The platform should prevent an unauthorised assignment rather than merely displaying a warning.

## 5. Task lifecycle

A proposed standard lifecycle:

1. **Created** — task record exists.
2. **Assigned** — executor and checker are identified.
3. **In progress** — execution has started.
4. **Progress updated** — work updates, notes, or attachments are added.
5. **Completion submitted** — executor says the work is complete and requests checking.
6. **Verified** — checker accepts the completed work.
7. **Changes requested / rejected** — checker explains what remains incomplete.
8. **Reopened** — previously completed work needs further action, where permitted.

The exact status names can be refined, but the distinction between completion submission and verification must remain.

## 6. Verification

- A member cannot verify their own task completion.
- The designated primary checker verifies the task.
- For domain work, the relevant Domain Lead is normally the checker when the task is assigned through that domain.
- A checker can accept the work or request further changes.
- Verification should retain reviewer, timestamp, decision, and comments.

**Open decision:** For a task that genuinely spans multiple domains, decide whether one primary checker is sufficient or whether each involved Domain Lead must verify their own portion.

## 7. Multiple contributors

A task may have multiple executors or contributors.

The platform should distinguish:
- Primary executor or task owner.
- Other assigned executors.
- Actual contributors.
- Person submitting completion.
- Primary checker.

Contribution records should not assume every assigned person contributed equally. Members should be able to record their own progress or contribution, subject to the task's workflow.

## 8. Task progress and work records

Members should be able to:
- Start work.
- Add progress updates.
- Record what has been done.
- Add blockers or questions.
- Attach relevant files.
- Submit completion.

Work logs may be associated with attendance sessions or night sessions, but work logs and attendance duration are different records.

Members can switch between tasks during a regular attendance period without checking out and checking in again.

Tasks are optional during ordinary attendance when members are doing general team work. Night sessions require task association.

## 9. Task notifications

Relevant users should be notified when:
- A task is assigned.
- A task's checker or executor changes.
- Progress is updated, where notification is enabled.
- Completion is submitted for verification.
- A checker requests changes.
- A task is verified.
- A deadline or blocker needs attention.

Notifications should be operational updates, not alarm/countdown features.

## 10. Project management

Project management is identified as a desired module, but its detailed lifecycle has not yet been finalised.

A project may represent a rocket, payload, engine, subsystem, competition entry, research effort, or internal organisational initiative.

Potential project fields:
- Project name.
- Description and objective.
- Project category.
- Project Lead or responsible person.
- Participating domains.
- Team members.
- Start date and target completion date.
- Milestones.
- Deliverables.
- Linked tasks.
- Status.
- Project documents.
- Risks and issues.
- Progress history.

## 11. Project and task relationship

- A task can be linked to a project.
- A project can contain many tasks.
- Tasks can be grouped under milestones or deliverables.
- Project progress should be derived from meaningful milestone and task information, not simply from time spent.
- A task may exist without being linked to a formal project.

## 12. Project dashboards

Potential project views:
- Overall status.
- Milestones and deadlines.
- Completed and pending tasks.
- Tasks awaiting verification.
- Domain participation.
- Assigned members.
- Blockers and issues.
- Linked technical documents.
- Project activity history.

Project creation authority, project approval, project leadership assignment, and exact lifecycle are **Open decisions**.
