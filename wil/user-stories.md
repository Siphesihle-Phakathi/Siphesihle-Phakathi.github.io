---
layout: default
title: User Stories and Tasks
permalink: /wil/user-stories/
section: wil
description: User stories with acceptance criteria and task breakdowns from my WIL placement.
---

# User Stories and Tasks

A user story is a short description of a need, written from the user's point of view: *As a [user], I want [goal] so that [benefit].* Each story below has acceptance criteria (how we know it is done) and is broken down into tasks small enough for one on-site day. Stories are estimated in story points (1, 2, 3, 5, 8) and checked against **INVEST**: Independent, Negotiable, Valuable, Estimable, Small and Testable.
{: .lead}

## Epics

| Epic | Theme | Stories |
|---|---|---|
| E1 | User support and troubleshooting | US-01, US-02, US-03, US-14 |
| E2 | Network and connectivity | US-04, US-05, US-06, US-18 |
| E3 | IT admin and documentation | US-07, US-08, US-09, US-15, US-16, US-17, US-19 |
| E4 | Project administration | US-10, US-11, US-12, US-13 |

## E1: User support and troubleshooting

### US-01: IT request log {#us-01}

As a **Leamc staff member**, I want **my IT problems logged and followed up** so that **nothing is forgotten and I know what is happening with my request**.

**Story points:** 5 · **Priority:** Must · **Sprint:** 1 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ Every request is recorded with the date, the staff member's role, the issue, a priority (P1–P3), the status and a fix note.
- ✅ Open requests are reviewed at the stand-up on every on-site day.
- ✅ A request is only closed when the user confirms it works and a fix note is written.

| Task | Estimate |
|---|---|
| 01.1 Design the request log template with the IT technician | 2 h |
| 01.2 Agree P1–P3 priority levels with the IT technician | 0.5 h |
| 01.3 Log new requests on each on-site day | 1 h |
| 01.4 Close requests with fix notes | 1 h |

### US-02: Email and Microsoft 365 sign-in support {#us-02}

As a **staff member**, I want **help when I cannot sign in to my email or Microsoft 365 account** so that **I can get back to work quickly**.

**Story points:** 3 · **Priority:** Must · **Sprint:** 2 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ The device's network connection is checked first.
- ✅ Password and MFA resets are done by or approved by the IT technician (administrator rights).
- ✅ The user tests sign-in and send/receive before the request is closed.
- ✅ The cause and fix are recorded in the request log.

| Task | Estimate |
|---|---|
| 02.1 Confirm the error message and check the device is online | 0.5 h |
| 02.2 Escalate account resets to the IT technician | 0.5 h |
| 02.3 Test sign-in and Outlook send/receive with the user | 0.5 h |
| 02.4 Record the cause and fix | 0.5 h |

### US-03: Software fault troubleshooting {#us-03}

As a **staff member**, I want **software problems (an app not opening, update errors, a slow computer) looked at the same day** so that **my work is not interrupted**.

**Story points:** 3 · **Priority:** Should · **Sprint:** 4 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ The steps tried are recorded in the request log.
- ✅ The fault is fixed or escalated to the IT technician on the same on-site day.
- ✅ The user confirms the software works before the request is closed.

| Task | Estimate |
|---|---|
| 03.1 Reproduce the fault and note the error | 1 h |
| 03.2 Try standard checks: restart, pending updates, background apps | 1 h |
| 03.3 Escalate when administrator rights are needed | 0.5 h |
| 03.4 Record the outcome | 0.5 h |

### US-14: Monthly IT request summary {#us-14}

As the **IT technician**, I want **a monthly summary of IT requests** so that **we can spot recurring problems and fix the root causes**.

**Story points:** 3 · **Priority:** Could · **Sprint:** 5 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ Requests are grouped by type and priority.
- ✅ The top recurring issues are listed with suggested actions.
- ✅ The summary is discussed with the IT technician.

| Task | Estimate |
|---|---|
| 14.1 Count and group the log entries | 1 h |
| 14.2 Write the summary and suggestions | 1.5 h |
| 14.3 Discuss with the IT technician | 0.5 h |

## E2: Network and connectivity

### US-04: Wi-Fi coverage and speed check {#us-04}

As a **staff member**, I want **a stable Wi-Fi connection where I work** so that **calls and file uploads do not drop**.

**Story points:** 5 · **Priority:** Should · **Sprint:** 3 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ Signal and speed are measured in every work area at a quiet time and a busy time.
- ✅ Weak spots are recorded in a results table.
- ✅ Suggestions go to the IT technician, who decides on any change.

| Task | Estimate |
|---|---|
| 04.1 List the work areas to test | 0.5 h |
| 04.2 Measure signal and speed at a quiet time | 2 h |
| 04.3 Repeat at a busy time | 2 h |
| 04.4 Check router and access point status with the IT technician | 1 h |
| 04.5 Write up findings and suggestions | 2 h |

### US-05: Connectivity troubleshooting checklist {#us-05}

As the **IT technician**, I want **connectivity faults checked in the same order every time** so that **the cause (cable, port, IP settings, DNS) is found quickly and recorded**.

**Story points:** 5 · **Priority:** Must · **Sprint:** 2 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ The checklist works bottom-up through the OSI layers: physical, IP settings, gateway, DNS, application.
- ✅ It includes a check for IP address conflicts.
- ✅ It is approved by the IT technician and used on connectivity requests.

| Task | Estimate |
|---|---|
| 05.1 Draft the checklist: cable and port lights, ipconfig, ping gateway, nslookup | 2 h |
| 05.2 Test it on live requests with the IT technician | 2 h |
| 05.3 Add the IP conflict and DHCP lease check | 1 h |
| 05.4 Get the IT technician's approval | 0.5 h |

### US-06: Network diagram and device list {#us-06}

As the **IT technician**, I want **an up-to-date network diagram and device list** so that **anyone supporting the office can understand the network quickly**.

**Story points:** 5 · **Priority:** Should · **Sprint:** 4 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ Shows the internet link, router, switches, access points and printers, with their locations.
- ✅ Reviewed and corrected by the IT technician.
- ✅ Stored only in the company IT folder (never published).

| Task | Estimate |
|---|---|
| 06.1 List network devices and their locations | 2 h |
| 06.2 Trace unlabelled cable runs with the IT technician | 2 h |
| 06.3 Draw the diagram | 3 h |
| 06.4 Review and correct it with the IT technician | 1 h |

### US-18: Network cable labelling plan {#us-18}

As the **IT technician**, I want **network cables labelled** so that **tracing faults is faster**.

**Story points:** 3 · **Priority:** Should · **Sprint:** – · **Status:** <span class="badge todo">To do</span>

**Acceptance criteria**

- ⬜ A labelling scheme is approved by the IT technician.
- ⬜ Labels are applied together with the IT technician.

| Task | Estimate |
|---|---|
| 18.1 Propose a labelling scheme | 1 h |
| 18.2 Get approval | 0.5 h |
| 18.3 Label with the IT technician | 3 h |

## E3: IT admin and documentation

### US-07: IT asset register {#us-07}

As the **IT technician**, I want **an IT asset register** so that **we know what equipment we have, where it is and who uses it**.

**Story points:** 5 · **Priority:** Must · **Sprint:** 3 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ Each device has its type, make and model, serial number, assigned role, location and condition.
- ✅ Old or faulty devices are flagged for the IT technician.

| Task | Estimate |
|---|---|
| 07.1 Create the register template | 1 h |
| 07.2 Record devices at agreed times so staff are not disturbed | 5 h |
| 07.3 Check serial numbers | 1 h |
| 07.4 Flag old or faulty items | 1 h |

### US-08: Weekly backup checks {#us-08}

As **management**, I want **backups checked and recorded every week** so that **company files can be recovered if something goes wrong**.

**Story points:** 3 · **Priority:** Must · **Sprint:** 4 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ Backup status is checked and logged every week.
- ✅ Failures are reported to the IT technician the same day.
- ✅ One test restore is done with the IT technician.

| Task | Estimate |
|---|---|
| 08.1 Learn the backup routine from the IT technician | 1 h |
| 08.2 Create the backup check log | 1 h |
| 08.3 Weekly check and log | 0.5 h |
| 08.4 Test restore of a sample file with the IT technician | 1 h |

### US-09: Self-help how-to guides {#us-09}

As a **staff member**, I want **short how-to guides for common IT tasks** so that **I can solve simple problems myself**.

**Story points:** 5 · **Priority:** Should · **Sprint:** 5 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ One page per guide, in plain language with screenshots.
- ✅ No passwords or network details in the guides.
- ✅ Reviewed by the IT technician and saved in the shared folder.

| Task | Estimate |
|---|---|
| 09.1 Choose topics from the most common requests in the log | 1 h |
| 09.2 Write the guides | 5 h |
| 09.3 IT technician review | 1 h |
| 09.4 Update and save them to the shared folder | 1 h |

### US-15: Hand-over pack {#us-15}

As my **supervisor**, I want **a hand-over pack before my placement ends** so that **the work continues without me**.

**Story points:** 5 · **Priority:** Must · **Sprint:** 6 → 7 · **Status:** <span class="badge progress">In progress</span>

**Acceptance criteria**

- ⬜ Lists open requests, recurring issues, where each document is kept and the routines (backup check, board, status report).
- ⬜ Reviewed with my mentor and supervisor.

| Task | Estimate |
|---|---|
| 15.1 Outline the pack | 1 h |
| 15.2 Collect the status of open items | 1 h |
| 15.3 Write the pack | 3 h |
| 15.4 Review with mentor and supervisor | 1 h |

### US-16: Documentation review {#us-16}

As the **IT technician**, I want **all IT documents reviewed and updated** so that **they match the current setup**.

**Story points:** 2 · **Priority:** Should · **Sprint:** 6 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ The checklist, register, diagram and guides are checked.
- ✅ Changes are recorded.

| Task | Estimate |
|---|---|
| 16.1 Review each document against the current setup | 2 h |
| 16.2 Update and record the changes | 1 h |

### US-17: Staff IT induction checklist {#us-17}

As a **new staff member**, I want **an IT induction checklist** so that **I am set up and know how to get help from my first day**.

**Story points:** 3 · **Priority:** Could · **Sprint:** 6 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ Covers sign-in, Wi-Fi, shared folders and how to report an IT problem.
- ✅ Approved by my supervisor.

| Task | Estimate |
|---|---|
| 17.1 Draft the checklist | 1.5 h |
| 17.2 Review with my supervisor | 0.5 h |

### US-19: Staff feedback on the how-to guides {#us-19}

As a **staff member**, I want **to suggest improvements to the how-to guides** so that **they stay useful**.

**Story points:** 2 · **Priority:** Could · **Sprint:** – · **Status:** <span class="badge todo">To do</span>

**Acceptance criteria**

- ⬜ Each guide is tested by at least one staff member.
- ⬜ The feedback is added to the guides.

| Task | Estimate |
|---|---|
| 19.1 Ask staff to test each guide | 1 h |
| 19.2 Update the guides | 1 h |

## E4: Project administration

### US-10: Team Kanban board {#us-10}

As my **supervisor**, I want **the team's tasks on a Kanban board** so that **I can see what is to do, in progress, blocked and done**.

**Story points:** 3 · **Priority:** Must · **Sprint:** 1 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ The board has Backlog, To Do, In Progress, Blocked and Done columns.
- ✅ Every card has an owner and a due date.
- ✅ The board is updated at the end of every on-site day, with a WIP limit of 3 for my cards.

| Task | Estimate |
|---|---|
| 10.1 Set up the board and columns | 1 h |
| 10.2 Add current tasks with owners and due dates | 2 h |
| 10.3 Agree the update routine with my supervisor | 0.5 h |

### US-11: Meeting minutes and action items {#us-11}

As my **supervisor**, I want **minutes with clear action items after meetings** so that **decisions are followed up**.

**Story points:** 2 · **Priority:** Must · **Sprint:** 1 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ A minutes template with decisions, actions, owners and due dates is used.
- ✅ Minutes are shared within 24 hours.
- ✅ Open actions are checked at the next meeting and tracked on the board.

| Task | Estimate |
|---|---|
| 11.1 Create the minutes template | 1 h |
| 11.2 Take minutes at progress meetings | 1 h |
| 11.3 Share within 24 hours and add actions to the board | 0.5 h |

### US-12: Weekly status report {#us-12}

As **management**, I want **a one-page weekly status report** so that **I can see progress, risks and the decisions needed without a meeting**.

**Story points:** 3 · **Priority:** Should · **Sprint:** 2 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ It has the sections Done, Next, Risks and issues, and Decisions needed.
- ✅ It is sent on my last on-site day each week.
- ✅ It uses data from the board and the request log.

| Task | Estimate |
|---|---|
| 12.1 Design the report template | 1 h |
| 12.2 Collect updates from the board and the log | 0.5 h |
| 12.3 Write and send the report | 1 h |

### US-13: Schedule of deadlines {#us-13}

As my **supervisor**, I want **an up-to-date schedule of deadlines** so that **work is delivered on time**.

**Story points:** 3 · **Priority:** Should · **Sprint:** 5 · **Status:** <span class="badge done">Done</span>

**Acceptance criteria**

- ✅ All dated tasks from the board appear on one timeline.
- ✅ The schedule is updated weekly.
- ✅ Overdue items are highlighted in the status report.

| Task | Estimate |
|---|---|
| 13.1 Collect deadlines from the board | 1 h |
| 13.2 Build the timeline in a spreadsheet | 2 h |
| 13.3 Update it weekly | 0.5 h |

---

## Reflection: User Stories and Tasks (STAR) {#reflection}

> **Situation:** IT and admin needs at Leamc usually reached us as short spoken requests, like "the Wi-Fi is slow" or "can you sort out the minutes?". That made the work hard to plan and hard to check.
>
> **Task:** Turn these needs into user stories with clear acceptance criteria, and break each story into tasks small enough for one of my part-time days on site.
>
> **Action:** I used the format *As a… I want… so that…* to keep the user's goal in front of me, not just the technical fix. I wrote acceptance criteria for every story and split the work into tasks of a few hours each. I estimated the stories with story points and checked them against INVEST. Where a story was too vague, I refined it. For example, the Wi-Fi story only became testable once its criteria said what to measure, where and when.
>
> **Result:** Clear acceptance criteria meant the IT technician and I agreed on what "done" looked like before we started, which avoided rework. Small tasks fitted my 2–3 days a week, so I could finish something every day I was on site. I learned that a good user story focuses on the value for the user, and that splitting work well is a skill I can use in any IT job.
{: .star}
