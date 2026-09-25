# 9. Reference Architecture

This page brings the IAM domain together into a high-level reference architecture.

A good enterprise IAM architecture includes:

1. a foundation for storing and synchronizing identity data
2. administration and identity governance
3. authentication and single sign-on
4. authorization and risk-based access
5. privileged access management
6. audit and user behavior analytics
7. federation for external identity domains

---

## High-level IAM architecture

```mermaid
flowchart TB
  subgraph Foundation ["Foundation: Store and Sync"]
    Dir[Directories]
    Sync[Sync / Virtual / Meta Directory]
  end

  subgraph Admin ["Administration / Identity Governance"]
    IM[Identity Management]
    RM[Role Management]
    AW[Approval Workflow]
    Prov[Provision and De-provision]
  end

  subgraph Access ["Access Management"]
    Auth[Authentication / MFA]
    SSO[Single Sign-On]
    Authz[Authorization / Risk-Based Access]
    PAM[PAM]
  end

  subgraph Audit ["Audit / Monitoring"]
    Logs[Logging]
    UBA[UBA / UEBA]
    Reports[Audit Reports]
  end

  subgraph Extend ["Federation / External Identity"]
    Fed[Identity Federation]
  end

  Dir --> Sync
  Sync --> IM
  IM --> RM
  RM --> AW
  AW --> Prov
  Prov --> Auth
  Auth --> SSO
  Auth --> Authz
  Authz --> PAM
  Auth --> Logs
  Authz --> Logs
  PAM --> Logs
  Logs --> UBA
  UBA --> Reports
  SSO --> Fed
  Auth --> Fed
```

---

## Component summary

| Layer | Components | Purpose |
|---|---|---|
| **Foundation** | Directories, LDAP/AD, virtual directory, meta directory | Store and synchronize identity data |
| **Administration** | Identity management, role management, approval workflows, provisioning | Manage the lifecycle of identities and access |
| **Access Management** | Authentication, MFA, SSO, authorization, risk-based access | Prove identity and control what the identity can do |
| **Privileged Access** | PAM, credential vaulting, session recording, credential rotation | Control highly privileged access |
| **Audit** | Logging, UBA/UEBA, reporting, access reviews | Detect mistakes, abuse, and anomalies |
| **Federation** | Identity providers, service providers, standard protocols | Extend trusted identity across domains |

---

## End-to-end example

### 1. Employee joins

- HR records the new employee.
- Identity governance receives the event.
- Role management maps the employee’s business role to IT roles.
- Required accounts are identified.
- Approval workflow runs.
- Accounts are provisioned in directories and applications.

### 2. Employee logs in

- The employee authenticates to the identity provider.
- MFA may be required.
- SSO allows access to multiple applications.
- Authorization policies decide what actions are allowed.

### 3. Employee performs an action

- The system evaluates risk.
- Low-risk actions may be allowed.
- High-risk actions may require step-up authentication or approval.

### 4. Privileged user performs administrative work

- The privileged user logs into PAM.
- The user authenticates with MFA.
- The user checks out a privileged account.
- The session is recorded.
- The credential is rotated after use.

### 5. Audit detects suspicious activity

- Logs are collected from applications, directories, PAM, and authentication systems.
- UBA/UEBA analyzes behavior.
- A suspicious pattern triggers an alert.
- Security investigates and responds.

### 6. Employee leaves

- HR marks the employee as inactive.
- Identity governance de-provisions accounts.
- Access is removed across systems.
- Audit confirms that access was removed.

---

## Main principles

A strong IAM architecture should:

- identify users and systems as early as possible
- store identity data in a manageable way
- synchronize identity where a single store is not practical
- use roles to reduce manual access decisions
- provision and de-provision access efficiently
- protect authentication with multi-factor methods
- use single sign-on to improve usability and reduce password sprawl
- authorize access based on role, policy, and risk
- treat privileged access as a special, high-risk category
- audit activity and detect anomalies
- extend identity across organizations using federation

---

## Key takeaway

IAM is the backbone of modern security architecture.

It connects:
- people
- systems
- applications
- clouds
- partners
- customers

When identity is well managed, security decisions become more consistent, more automated, and easier to audit.

The next domain in the series is **endpoint security**.

---

[Previous: Federation, Enterprise IAM, and CIAM](/wiki/8-Federation-Enterprise-and-CIAM) | [Back to Home](/wiki/README)
