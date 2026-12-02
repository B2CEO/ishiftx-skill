# Map requirements to the existing product

Baseline reviewed 2026-11-30 from a production setup and the available product implementation. Labels and behavior can change. Source-code capability is a lead to inspect, not proof that it is deployed or available to this organization. Verify the current UI and permissions before promising behavior.

| Requirement | Candidate iSHIFTx object | Check before configuring |
|---|---|---|
| Organization/account access | Organization and Users | Correct tenant, account, role, plan limits |
| Program intake and dates | Program | Opening/closing dates, completion window, journey, attached cohort |
| Admissions workflow | Journey | Required steps, order, result mode, other programs using the journey |
| Questions and consent | Application form sections/fields | Field choices, required flags, branching support, preview |
| References, essays, uploads, interviews, assessment | Journey steps and associated configuration | Availability and dependencies, reviewer assignment, scheduling/scoring |
| Participant group or track | Cohort | Membership rules, shared access, audience; capacity enforcement |
| Workshop or class session | Ordinary Calendar event | Cohort, date/timezone, registration, capacity, check-in settings |
| Assigned meetings, reviewer feedback | Matchmaking features where available | Meeting/reviewer requirements; not interchangeable with an ordinary event |
| Announcements and discussion | Cohort news feed | Visibility, moderation, publishing schedule, notifications |
| Program resources | Materials and/or feed attachments | Audience, file/link access, upload success |
| Spreadsheet intake | Users/invitation import where available | Imported fields and email side effects |
| Reporting | Applicant, member, event or assessment exports | Actual columns, filters, time semantics, missing data |

## Admissions versus delivery

The reviewed journey builder groups admission steps as Intake, Interview, Assessment, and Communication. Candidate steps include Application Form, Reference Form, Written Essay, File Upload, Scheduled Interview, Scored Assessment, Custom Assessment, Manual Result, and Automatic Pass. Inspect the live builder; do not add every available step.

Manual Result and Automatic Pass express different decision policies. Automatic Pass completes acceptance after preceding steps; do not treat it as an arbitrary eligibility-rules engine. Renaming a step changes its label, not its behavior. Classes or coaching milestones belong in delivery planning unless a corresponding participant-journey feature is verified.

## Identity and access distinctions

- Organization role, application status, cohort membership, event registration, and attendance are separate states.
- Use one person/account across cohorts. Add a second membership when shared access is required; a move can remove the source membership.
- Do not add staff as participants merely to grant administrative access. Inspect how organization-wide staff and scoped reviewers/coaches are represented.
- Use the exact role labels and permissions offered by the current UI. Do not silently substitute Reviewer, Coach, Program Manager, or Admin for one another.
- A sent invitation is not an accepted invitation. Invitation-link expiry and duration of granted access are distinct.

## Known limitations to recheck

- **Import:** the reviewed Users flow accepts an email-only, one-column CSV, with an optional Email header. It is an invitation flow, not a full application-answer importer. Multi-column CSV can be rejected. Conversion does not import omitted fields into the app. The reviewed UI allows up to 200 pasted addresses or a larger CSV; inspect current limits.
- **Conditional fields:** branching was not available in the inspected application editor. An optional follow-up with explicit instructions can be proposed, but it is not conditional validation. Do not preselect consent or invent consent language.
- **Capacity:** ordinary events have capacity settings. The inspected cohort creator only offered name and description. A capacity written in a description is an operating rule, not enforced capacity.
- **Feedback:** ordinary Calendar events did not offer a standalone session-survey builder in the inspected workflow. Matchmaking feedback depends on its own meeting/reviewer setup. Feed prompts are cohort-visible and usually need manual tabulation; they do not provide private surveys or automated live polls. Do not use a feed fallback for confidential feedback.
- **Exports:** the reviewed applicant CSV contains identity, application status, and step statuses, not every answer. Registered roster and Currently checked in are different event exports; a current snapshot can omit people who checked out. Scheduled minutes do not prove attendance duration.
- **Observed save issue, 2026-11-30:** in one production session, Attached Cohort reverted to No cohort after successful save toasts. This is not a universal product rule. Reopen/reload to test persistence. If reproduced, log the affected program and a manual-enrollment fallback within the authorized scope; do not claim automatic enrollment works.

For unsupported requirements, record the gap, consequence, proposed workaround, and remaining owner action. Do not silently replace the requested product or create external surveys, automation, sites, or integrations.
