# 3. Administration / Identity Governance

**Administration** is the first “A” in the Four As of IAM.

It is where access rights are:
- created
- updated
- deleted
- changed
- reviewed

Common names for this capability include:
- identity management
- identity governance
- identity governance and administration
- provisioning and de-provisioning

All of these terms overlap, but they all relate to managing identities and access rights.

---

## Why administration matters

A good administration process should answer:

> When a person changes job, role, or status, what should their access be?

Examples:
- a new employee is hired
- an employee changes department
- an employee needs access to an additional system
- an employee leaves the organization

Without a good administration process, access rights become inconsistent, duplicated, and hard to remove.

---

## Role management

A strong IAM architecture maps **business roles** to **IT roles**.

For example:

| Business role | IT role / access |
|---|---|
| Teller | Access to banking transaction system |
| Branch manager | Access to branch reporting system |
| Sales rep | Access to CRM |
| Finance analyst | Access to finance system |

In a perfect world, every access decision could be mapped to a role.

In the real world, many organizations can map a large portion of access to roles, while the rest is handled as one-off requests.

A realistic goal is:

> Most access is role-based; some access is handled through controlled one-off requests.

---

## Use case 1: New employee

When a new employee is hired, the process might look like this:

1. The employee is added to the HR system.
2. The HR system sends information to the identity management or identity governance system.
3. The system uses role management to determine which IT roles the person needs.
4. The system identifies which accounts and access rights are required.
5. An approval workflow is triggered.
6. Once approved, connectors or APIs provision the accounts in the relevant systems.

```mermaid
flowchart LR
  HR[HR / Business Source] --> IM[Identity Management / Governance]
  IM --> Roles[Role Management]
  Roles --> Req[Account / Entitlement Request]
  Req --> Appr[Approval Workflow]
  Appr --> Conn[Connector / API]
  Conn --> Dir[Directory / Target System]
  Dir --> U[User Access]
```

### Example sequence

```mermaid
sequenceDiagram
  participant HR as HR System
  participant IM as Identity Governance
  participant RM as Role Management
  participant AP as Approval
  participant DS as Directory / Target App
  participant User

  HR->>IM: Employee is hired
  IM->>RM: Send business role / department / location
  RM-->>IM: Return required IT roles and accounts
  IM->>AP: Start approval workflow
  AP-->>IM: Approved
  IM->>DS: Provision account and permissions
  DS-->>User: Access becomes available
```

For low-risk access, approval can be simple.

For example:
- all active employees are entitled to an email account
- the system checks whether the person is still an active employee
- if yes, the email account is approved and provisioned

For higher-risk access, approval may be more complex.

---

## Use case 2: Existing employee requests more access

Sometimes an employee already has access but needs access to another system.

Instead of manually creating the account, the user can submit a request through a self-service interface or web form.

The request then follows the same administration process:
- identify the user
- identify the requested access
- map it to a role or a one-off account
- send it through the appropriate approval workflow
- provision access if approved
- deny or explain the request if not approved

```mermaid
flowchart LR
  U[Existing User] --> Web[Self-Service / GUI Request]
  Web --> IM[Identity Governance]
  IM --> RoleOrAcc[Role Match or One-Off Account]
  RoleOrAcc --> Approval[Approval Workflow]
  Approval --> Provision[Provision Access]
  Provision --> U
```

The important point is:

> The same infrastructure can be reused for new hires, role changes, and access requests.

---

## Use case 3: Employee leaves the organization

This is one of the most important use cases.

If an employee leaves, the organization needs to remove access quickly and completely.

The process should be:
1. HR marks the employee as no longer active.
2. The identity governance system receives the change.
3. The system identifies all accounts and access rights created for that user.
4. The system de-provisions or disables those accounts.

```mermaid
sequenceDiagram
  participant HR as HR System
  participant IM as Identity Governance
  participant A as App 1
  participant B as App 2

  HR->>IM: Employee left
  IM->>A: Revoke access
  IM->>B: Revoke access
  A-->>IM: Confirmed
  B-->>IM: Confirmed
```

### Why de-provisioning matters

Creating access is important.

But from a security standpoint, removing access is often even more important.

If access is not removed, the organization may have:
- orphaned accounts
- forgotten privileged access
- former employees who can still log in
- former contractors with SaaS access
- ex-employees who can still access customer data

A good identity governance system acts as a single source of truth for what access was created and where.

That makes de-provisioning much faster and more reliable.

---

## Key takeaway

Administration is not just about creating accounts.

It is about managing the full lifecycle of access:
- create
- update
- approve
- grant
- review
- remove

The most important security outcome is often **efficient de-provisioning**.

---

[Previous: IAM Foundations](wiki/2-IAM-Foundations) | [Next: Authentication and SSO](wiki/4-Authentication-and-Single-Sign-On)
