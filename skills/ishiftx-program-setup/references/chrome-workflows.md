# Chrome setup and verification

Use these procedures with the current browser tool documentation. UI labels below are landmarks observed in the reviewed version, not fixed selectors. Discover the current controls from visible state.

## Start and resume

1. Select the user's requested Chrome profile/tab. Verify `https://www.ishiftx.com` or the environment the user explicitly selected. Do not confuse a prototype, similarly named connector, or localhost preview with production.
2. Inspect the app account, organization, and effective role. If more than one organization fits, resolve the target before a write. Let the user handle authentication when necessary.
3. Inspect existing programs, journeys, cohorts, and scheduled posts. Record URLs and distinguishing dates/edition. A matching name alone is insufficient for reuse. Check plan/capacity restrictions as relevant; do not change billing to unblock setup.
4. On resume, read the setup log, reopen its URLs, and reconcile drift. Check unknown operation results before retrying. Reuse verified completed records.
5. If recording was requested, start or arrange it before writes. If controls fail, ask the user to start capture. Confirmation establishes it started, not where a video was saved. Keep recordings and screenshots with the private program handover.

Use current browser APIs only. Prefer accessible labels and observed locators; do not persist tab IDs or coordinates in the skill. File reading and CSV conversion may use local tools, but web mutations go through Chrome. Do not extract cookies or bypass the UI with HTTP calls.

## Journey, cohorts, and program

1. Create or select a journey with the required admission steps and result policy. The reviewed builder may start with Manual Result and organize steps by group; inspect the final order. Configure associated prompts/forms, reviewer rules, and thresholds only if required. Save and reopen.
2. Create only necessary cohorts. Use descriptions for audience and assignment rules, separating operational limits from enforced ones. For shared sessions plus separate tracks, consider a shared cohort and track cohorts only if this fits the program.
3. In Programs, use New Program / Start blank or a suitable existing record. Check dependencies before changing shared templates. Set name, description, intake dates, completion window, journey, and attached cohort where applicable. Do not assume saving is a draft operation; inspect whether it makes the application available.
4. Build application sections and questions. Match text, options, order, required flags, and purpose from the mapping. Verify separate reference/assessment forms when present. Do not conflate an application preview with another form displayed while loading.
5. Save, reopen, and inspect the complete program. Check dates, journey, attached cohort, question order, choices, and required/optional states. Preview the applicant-facing form. Record the actual application URL from the UI; never manufacture a join link from an ID.

If a relationship fails to persist, compare its value before save and after reopening. After one corrected retry, stop repeating that operation, log the failure, and continue independent work. Preserve already created records. Keep any manual enrollment workaround visible in the handover.

## Calendar, materials, and communications

For each event, inspect cohort, title, date, start/end, timezone, location/link, audience, capacity, and registration/check-in settings. Displayed times may use the browser timezone; confirm their relationship to the program timezone. Native date inputs may normalize text after blur. Verify the saved display rather than assuming the typed value was accepted. Navigate to the correct calendar month before concluding an event is missing.

Create ordinary events for classes or sessions unless the brief needs matchmaking. Set remote/button check-in and QR expiration to match the operating plan. Do not record attendance while configuring future sessions.

Upload only supplied materials intended for the selected audience. Reopen the uploaded item or its access link. A missing presenter file is a deferred item, not a reason to invent content.

For feed posts, prepare the exact audience and message before publishing or scheduling. Publishing may notify members; inspect Notify all/selected recipients and the schedule. Configuration authorization alone does not authorize messaging participants. When the user has explicitly authorized communication, proceed without requesting the same permission again.

Scheduled posts should appear in the Scheduled panel with the intended release time. Inspect published posts in the correct cohort. Do not promise edit or reply functionality unless observed; the reviewed UI established deletion and new posts, not ordinary post editing/replies. Deleting and recreating a post is not a silent substitute for editing because it can affect history and notifications.

If feedback uses a feed fallback, explain who can see responses and how staff will tabulate them. Where replies are unavailable, direct participants to create a new labeled post. Resolve the change before replacing private feedback with cohort-visible responses.

## Staff invitations and spreadsheet intake

1. Inspect the roster, intended route, and authorized recipients. Distinguish staff invites, applicant invites, and direct enrollment. Verify roles exist and match responsibilities.
2. Inspect the import dialog/template. If it accepts only email CSV, create a separate one-column CSV from the supplied Excel/CSV file. Trim whitespace and flag invalid/duplicate addresses; do not guess replacements or merge plus-address aliases. Preserve the original, report unused columns, and do not claim a full profile/application import.
3. When a batch applies the same role/access settings to everyone, separate heterogeneous groups first. Review recipient count, role, cohort if applicable, invitation expiry, access duration, and email side effects before submitting. Follow active tool requirements for granting new access. A document alone does not authorize sending invitations.
4. After sending, inspect per-recipient results. Distinguish invited/sent, delivery failed, pending duplicate, existing member, invalid, and unknown outcomes. A pending invite does not establish membership or acceptance. Save a private receipt if available.
5. If sending or downloading times out, inspect history/results or the downloaded file before repeating. Do not resend the entire batch after a partial result. Retry only identified failures within scope after checking no successful send occurred; leave unknown outcomes for reconciliation.

Historical applications, answers, scores, and consent are not populated by an invitation CSV. If the brief requires migrating them and the inspected UI lacks an import, report that gap rather than fabricating submissions.

## Applicant to participant

Apply the configured journey and the user's selection instructions. Do not select people merely because the document describes a scoring rule; evaluation/decisions must be in the requested scope.

For a manual route, the reviewed landmarks are Applicant Tracking → applicant → Manual Result → Mark as Passed → Send Outcome. These are consequential actions: sending the outcome can email the applicant and trigger state changes. Inspect the decision, recipient, UI behavior, and authorization before execution. Then verify application result, effective role, and cohort memberships separately.

If automatic cohort enrollment is verified, confirm it on an authorized test or real approved person. Otherwise add appropriate membership explicitly when authorized. For shared/track access, use Add Member in each needed cohort; do not Move a person out of a cohort they still need. Follow rejection/waitlist rules without treating either as acceptance.

## Participant access and attendance

Use a coherent participant path with one account. Distinguish:

- **Application/join link or QR:** opens the saved program application; it is not attendance proof.
- **Event registration:** registers/reserves the person for a session; it is not check-in.
- **Button check-in:** available when settings, membership, registration, and timing permit it.
- **Attendance QR:** event-specific check-in whose validity depends on settings. Reviewed options include 15 minutes or until event end; inspect live behavior. Printed images do not refresh.

Generate attendance QR codes close enough to use that they remain valid. Keep a direct link/button or staff-assisted route when the product and operating policy support it. Do not weaken an in-person attendance requirement for convenience. Staff Manage attendance / Register & check in may support an event-day fallback; verify prerequisites and use it only for actual attendance.

## Completion checks and reporting

Reopen saved records and every relationship or field critical to the brief. Inspect all session dates/audiences and scheduled communication times. Account for every requirement as verified, deferred, blocked, or not requested.

Participant tests need an authorized test account and permission for any application/email/attendance they create. Check form access, decision, cohort visibility, session registration, and check-in as applicable. Without prerequisites, document “configuration verified; participant path untested” and give exact next steps.

For exports, inspect actual columns and filters before asserting a reporting requirement is met. “Currently checked in” is a snapshot, not complete attendance history; scheduled duration is not measured participation. Keep exports private. Finish the log with blockers, ownership, and next actions; do not mark the program ready while critical dependencies remain.
