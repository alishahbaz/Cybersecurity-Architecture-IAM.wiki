# 6. Privileged Access Management

**Privileged Access Management**, or **PAM**, is a special case of access management.

It focuses on users or accounts with very high levels of access.

Other names you may see:
- Privileged Account Management
- Privileged User Management
- Privileged Identity Management
- PIM
- POM
- PAM

For simplicity, this wiki uses **PAM**.

---

## Who are privileged users?

Privileged users are people or systems that can make major changes to critical infrastructure.

Examples:
- system administrator
- database administrator
- network administrator
- root user
- service account with high privileges
- application service account
- cloud administrator
- backup administrator

These users often have:
- root-level access
- administrative control over servers
- ability to change security settings
- ability to access sensitive data
- ability to create or disable other users

They can keep the environment secure.

But they can also cause major damage if compromised or misused.

---

## The shared privileged password problem

A common bad practice is to create shared privileged accounts.

Example:

- three administrators need access to many servers
- all servers use the same `root` account
- all servers use the same shared password

```mermaid
flowchart TB
  Admin1[Admin 1] --> Shared["Shared root password"]
  Admin2[Admin 2] --> Shared
  Admin3[Admin 3] --> Shared
  Shared --> Server1[Server 1]
  Shared --> Server2[Server 2]
  Shared --> Server3[Server 3]
```

This creates several problems:

| Problem | Why it matters |
|---|---|
| **No individual accountability** | If three people know the same password, you cannot tell who performed an action |
| **No rotation** | The password often stays the same for a long time |
| **Poor offboarding** | If one administrator leaves, the shared secret is still known |
| **High blast radius** | If the shared password is compromised, the attacker can move across many systems |
| **No session visibility** | It is hard to know what privileged actions occurred |

---

## How PAM works

A PAM system prevents users from directly logging into privileged systems with shared credentials.

Instead:

1. The privileged user logs into the PAM system.
2. The user authenticates, usually with MFA.
3. The user checks out or requests a privileged account.
4. The PAM system grants access to a specific system.
5. The user performs the required work.
6. The user checks the account back in.
7. The PAM system rotates the credential.
8. The session is recorded and audited.

```mermaid
sequenceDiagram
  participant P as Privileged User
  participant PAM as PAM System
  participant S as Privileged Server / DB
  participant Log as Session Log

  P->>PAM: MFA login as themselves
  P->>PAM: Request / check out privileged account
  PAM-->>P: Grant temporary credential or broker session
  P->>S: Perform privileged work
  P->>PAM: Check in / end session
  PAM->>S: Rotate credential
  PAM->>Log: Store session recording and audit trail
```

---

## Good PAM practice

With PAM:

| Before | After |
|---|---|
| Shared privileged account | Privileged account is controlled by PAM |
| Shared password | Users authenticate as themselves |
| Static password | Password is rotated after use |
| No session visibility | Session can be recorded |
| Hard to attribute actions | Each checkout can be tied to a user |
| Long-lived privileged access | Access is time-bound or request-based |

---

## Session recording

Many PAM systems include session recording.

This can record:
- commands entered
- screen activity
- timestamps
- system accessed
- privileged account used
- user who checked out the account

This gives the organization:
- deterrence
- accountability
- forensic evidence
- audit capability

Privileged users know they are being monitored. That reduces the chance of misuse.

---

## Key takeaway

Privileged access is too important for shared passwords and set-and-forget credentials.

A good PAM system provides:
- individual accountability
- MFA
- just-in-time access
- credential rotation
- session recording
- strong audit evidence

---

[Previous: Authorization and Risk-Based Access](/wiki/5-Authorization-and-Risk-Based-Access) | [Next: Audit and User Behavior Analytics](/wiki/7-Audit-and-User-Behavior-Analytics)
