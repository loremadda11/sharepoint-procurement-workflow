# Secure Procurement Document Workflow

**SharePoint Online · Power Automate · PnP PowerShell · RBAC**

An anonymized engineering case study on centralizing project-specific document access, automating procurement request folders and enforcing a two-stage contract approval workflow using Microsoft 365.

**Status: pilot implementation. Positive end-to-end approval validation and production rollout pending.**

This documentation-first repository reconstructs the technical approach and pilot results. It contains no original organizational exports, records, screenshots or credentials, and is not a deployable copy of a real environment.

## Problem

A procurement document workspace needed to support multiple projects and roles while maintaining clear boundaries around confidential contracts. The challenge was to automate repetitive folder and access administration, notify the right people and prevent an editable approval checkbox from becoming an authorization mechanism.

## Solution

A restricted configuration list defines project roles. Project-scoped groups control document access. Separate cloud flows provision folders, reconcile permissions, send notifications and process approvals. A protected register is the authoritative workflow state; library columns display the result rather than authorize transitions.

```mermaid
flowchart TD
    A[Administrator manages project roles] --> B[Restricted configuration list]
    B --> C[Project and group synchronization]
    C --> D[Project-scoped access]
    D --> E[New procurement request]
    E --> F[Folder provisioning and access checks]
    F --> G[General request documents]
    F --> H[Restricted contract documents]
    G --> I[New-file notification to assigned buyers]
    H --> I
    H --> J[Approve command]
    J --> K[Verify caller, role and membership]
    B --> K
    K --> L[Protected approval register]
    L --> M[Buyer approval and PM notification]
    M --> N[PM approval and contracts team notification]
```

## Access model

| Role | General documents | Contract documents | Approval authority |
| --- | --- | --- | --- |
| Technical contributor | Edit within project | No access | None |
| Buyer | Edit within project | Edit within project | First stage |
| Project manager (PM) | Edit within project | Edit within project | Second stage, after Buyer |
| Contracts team | Edit within project | Edit within project | Receives final confirmation |
| Administrator | Manage workspace | Manage workspace | No automatic business approval authority |

## My role

I designed and built this solution end to end as the organization's IT/CDE Manager:

- translated the manual procurement process into a role-based access model and folder hierarchy;
- built the four Power Automate flows (project/group sync, request provisioning, buyer notification, approval);
- configured and troubleshot the workspace with PnP PowerShell, SharePoint REST/CSOM and JSON column formatting;
- redesigned the approval mechanism after the first version proved unreliable, and ran the pilot validation.

## Engineering work

- Mapped business roles into an access model and reusable folder hierarchy.
- Designed a central configuration list and iterated from direct grants to reusable project groups.
- Automated folder provisioning, group membership reconciliation and role-based notifications.
- Used PnP PowerShell, SharePoint REST/CSOM and JSON column formatting to configure and troubleshoot the workspace.
- Replaced a version-history-dependent approval design with an explicit selected-file flow and caller-role validation.
- Introduced a restricted approval register and tested a fail-closed authorization path.

## Pilot results

| Outcome | Evidence / status |
| --- | --- |
| Project/group provisioning and synchronization | Successful pilot execution logs reviewed |
| Standard request folders and restricted contract access | Functional pilot checks reported |
| Dynamic Buyer email notification | Successful test reported |
| Explicit Approve command launches the flow | Observed during pilot testing |
| Unassigned caller cannot approve | Log confirms intentional rejection; approval writes and emails skipped |
| Authorized Buyer then PM approvals | Implemented; positive end-to-end test pending |
| Effective revocation on existing documents | Final access verification pending |
| Production-wide rollout | Pending |

No production-wide adoption, time savings or other unmeasured outcomes are claimed.

## Repository guide

| File | Purpose |
| --- | --- |
| [Architecture](docs/architecture.md) | Components, permission model, approval sequence and trust boundaries |
| [Implementation journey](docs/implementation-journey.md) | Development process, failed approaches and troubleshooting |
| [Validation and rollout](docs/validation.md) | Evidence, test matrix and production-readiness checklist |
| [Synthetic configuration](examples/project-config.json) | Fictional project roles; not an import schema |
| [Illustrative approval logic](examples/approval-policy.md) | Newly written pseudocode explaining the design |

## Technology

SharePoint Online, Microsoft Power Automate, Microsoft 365 Outlook connector, PowerShell 7, PnP.PowerShell, SharePoint REST and CSOM, JSON column formatting, role-based access control (RBAC), access control lists (ACLs).

## Scope and confidentiality

This is a documentation-first portfolio reconstruction, not an export or a runnable production application. Examples are written from scratch. Real deployment requires platform access, environment-specific configuration, licensing, security review and further testing.
