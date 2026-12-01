# Architecture and security model

[Back to README](../README.md)

## Requirements

- Isolate access by project and restrict contracts to authorized roles.
- Manage role assignments centrally, without duplicating user grants for each request.
- Automatically provision a consistent request folder structure.
- Notify assigned buyers when a document is uploaded.
- Require Buyer approval before Project Manager approval; notify the contracts team after the second stage.
- Reject unassigned or wrong-stage callers, even if they can open a document.

## Logical hierarchy

Illustrative folder names, not an export of a real site:

```text
Documents/
  PROJECT-DEMO/
    REQUEST-DEMO/
      Tender materials/
      Contract attachments/
      Contract/
```

Each project has its own groups. General request folders are accessible to the relevant technical and contract-authorized groups. Contract is a separate permission scope; the technical group must not receive access there. Administrator access is preserved. Direct and inherited grants must also be audited.

## Components

| Component | Responsibility |
| --- | --- |
| Configuration list | Project identity, assigned buyers, PM, contracts team, technical contributors, activation status |
| SharePoint groups | Reusable document access within the project |
| Library metadata | Buyer and PM approval indicators shown in the UI |
| Restricted approval register | Workflow-owned approval records, separated by document and phase |
| Flow connections | Controlled SharePoint operations and email delivery |

The contract-access group is deliberately broader than the business role allowed to approve. Membership alone is not sufficient for approval.

## Four automations

| Automation | Trigger | Intended behavior |
| --- | --- | --- |
| Project and access management | Configuration item created or modified | Validate roles, provision groups, reconcile membership and verify ACLs |
| Request provisioning | New request folder | Create three folders, establish permission scopes and verify contract isolation |
| Buyer notification | New document | Resolve the project and authorized recipients, then notify assigned buyers |
| Contract approval | Explicit selected-file command | Verify caller and state, record authorized transition, update indicators and notify next role |

Pilot filters and target restrictions remain in place until the wider rollout is validated.

## Approval sequence

```mermaid
sequenceDiagram
    actor Buyer
    actor PM
    participant UI as SharePoint library
    participant Flow as Selected-file flow
    participant Config as Roles and groups
    participant Register as Protected register
    participant Mail as Email connector
    Buyer->>UI: Approve
    UI->>Flow: Start for selected document
    Flow->>Config: Validate caller and Buyer role
    Flow->>Register: Check state and record Buyer approval
    Flow->>UI: Update Buyer indicator
    Flow->>Mail: Notify PM
    PM->>UI: Approve
    UI->>Flow: Start for selected document
    Flow->>Config: Validate caller and PM role
    Flow->>Register: Check Buyer approval and record PM approval
    Flow->>UI: Update PM indicator
    Flow->>Mail: Notify contracts team
```

This is the intended sequence, not a claim that both positive paths have passed live tests.

## Trust boundaries

- The selected-file trigger is used to obtain the initiating identity. The pilot confirmed the initiating email for a test caller; separate run-only user tests remain necessary.
- Flow connection identity and initiating user identity are different concepts. The latter is checked against the current role configuration and group membership.
- An editable field or hidden button is not a security boundary. The register is restricted and the flow checks consistency between its records and visible indicators.
- The pilot rechecks the target and configuration before approval. Full content-revision invalidation across subsequent edits is not yet implemented.
- Privileged flow connections require a production review of ownership, least privilege, run-only sharing and continuity.
- A single flow determines the permitted phase from protected state and authorization rules; the UI is only a way to invoke it.

## Intended UI

| State | Buyer column | PM column |
| --- | --- | --- |
| Awaiting Buyer | Approve button | Locked |
| Awaiting PM | Approved indicator | Approve button |
| Complete | Approved indicator | Approved indicator |

The launch of the Approve button was verified. Rendering after positive approvals remains part of the end-to-end test.

Unexpected scope, inconsistent state, ambiguous roles and unauthorized callers should stop processing before approval or notification. A deliberately rejected request may appear as a failed flow run; inspect its action history to distinguish expected denial from a connector failure.
