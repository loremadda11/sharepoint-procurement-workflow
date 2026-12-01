# Implementation journey

[Back to README](../README.md)

## 1. Translate the manual process into a role model

The document hierarchy and roles were separated from the approval sequence so that access to a file would not automatically confer approval authority.

## 2. Establish the permission boundary

The initial pilot created a request folder and three standard subfolders, with explicit grants to individual users. The restricted Contract folder was tested separately: a technical contributor could work in general folders but could not access contract material.

Direct assignments were useful for proving the model but would be difficult to maintain for every request. The design moved to reusable project groups and central role configuration.

## 3. Automate project and group administration

A dedicated flow validates configuration and provisions the project and its groups. It calculates desired membership, removes obsolete members and adds missing members, with verification after synchronization. A second iteration extended the design beyond the initial empty-project assumption.

Successful provisioning and membership checks were observed in exported run histories. A final effective-access revocation check on existing content is still required: a group member list alone is not proof of revoked document access.

## 4. Automate request folders and notifications

A separate flow reacts to request creation, provisions the folder hierarchy, separates the Contract scope and verifies expected permissions. Keeping this separate from group administration makes failures easier to isolate.

A third flow reads the project configuration on new-file creation and resolves recipients dynamically. A pilot notification was successfully sent to an assigned buyer.

## 5. Initial approval design: detect metadata transitions

The first interface used editable Boolean fields. A modification-triggered flow attempted to validate a requested approval by comparing current and previous SharePoint item versions and checking the recorded editor.

**Observed blocker:** two pilot runs stopped because the flow required two available item versions, but the inspected item exposed only one. Versioning was enabled at library level. Enabling versioning alone did not establish that the specific operation produced the version sequence needed by this design.

The exact reason for the missing version history was not established. The design was changed rather than treating an unverified hypothesis as a fix.

## 6. Redesign approval as an explicit command

A selected-file test flow was built to check whether the initiating identity was available to the workflow. The test returned the caller's email. The redesigned approval flow used that mechanism instead of inferring intent from changes to a Boolean field.

The new pilot checks the selected document, restricted register, role configuration, group membership and current state. The protected register is the authority for which approval phase has been reached. Controlled connection operations update status and notify the next role.

The earlier modification-triggered approval flow was left disabled.

## 7. Troubleshoot SharePoint column formatting

| Symptom | Intervention | Outcome |
| --- | --- | --- |
| An exported flow identifier was rejected by the linking script | Supplied only the GUID to satisfy the script's original GUID-only input validation | Script progressed to field update |
| PowerShell rejected the formatter value (`PSObject` to `String` conversion) | Used a typed JSON string and direct CSOM `CustomFormatter` update with backup and readback | Both column formatters were confirmed stored |
| Approval columns appeared blank | Simplified rendering conditions and exposed the item ID for diagnosis | Indicators appeared |
| Indicator displayed but did not launch the flow | Used a visible Approve button, simplified the pilot document condition and used the full exported flow identifier | Flow launched successfully |

The final UI fix changed multiple variables. It established a working configuration but did not isolate a single root cause for the earlier rendering failure.

The visible button was preferred over an ambiguous clickable checkbox. Approved indicators remain display state, not the authorization mechanism.

## 8. Validate the negative authorization path

An account that was not assigned to the permitted approval roles started the selected-file flow. The run deliberately terminated at the caller authorization check.

The exported run history confirmed that Buyer and PM approval writes, status updates and downstream email actions were skipped. This is evidence that reaching the workflow interface does not automatically grant approval authority.

## 9. Next iteration

The next step is the positive test with separately authorized Buyer and PM accounts, including actual notification delivery and register records. Remaining work includes revised-document handling, partial-failure recovery, broader flow scope, effective-access revocation, migration of legacy direct grants and production readiness.

## Engineering lessons

- Distinguish access to a document from authority to approve it.
- Centralize role assignments and reuse groups instead of duplicating per-user grants throughout a hierarchy.
- Prefer explicit workflow intent to inference from editable metadata when the underlying history is not dependable.
- A stored JSON formatter is not proof that its UI is rendered correctly; test it in the document library.
- Test denied actions as well as successful actions, and inspect downstream side effects.
- Keep pilot safeguards in place until authorization, recovery and lifecycle tests pass.
