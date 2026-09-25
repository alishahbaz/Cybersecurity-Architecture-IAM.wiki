# 7. Audit and User Behavior Analytics

**Audit** is the fourth “A” in the Four As of IAM.

It asks:

> Did administration, authentication, and authorization work correctly?

Audit is not just a compliance checkbox.

It is how the organization detects:
- mistakes
- policy violations
- abuse
- compromised accounts
- misconfigured access
- suspicious activity

---

## Logging activity

For audit to work, the organization must log activity.

Examples of logged events:
- user login
- login failure
- password change
- account creation
- account deletion
- access to a sensitive file
- database query
- permission change
- privileged account use
- API call
- configuration change

The more meaningful the logs, the better the audit process.

```mermaid
flowchart TB
  U[User / Entity Activity] --> L[Collect logs]
  L --> Store[Centralized log store]
  Store --> UBA[UBA / UEBA]
  UBA --> Pattern[Detect suspicious patterns]
  Pattern --> Alert[Alert / Investigation]
```

---

## Why individual events may not be enough

A single action may look normal.

For example:
- creating an account can be normal
- copying data can be normal
- deleting an account can be normal

But the same actions can be suspicious when they happen in a short sequence.

Example:

```mermaid
flowchart LR
  A[Create new account] --> B[Copy / dump database]
  B --> C[Delete account]
  C --> UBA[UBA detects rapid suspicious sequence]
  UBA --> Alert[Security alert]
```

Individually:
- create account: maybe normal
- copy database: maybe normal
- delete account: maybe normal

Together, in rapid succession:
- very suspicious

---

## User Behavior Analytics

**User Behavior Analytics**, or **UBA**, helps detect unusual patterns.

A related term is **User and Entity Behavior Analytics**, or **UEBA**, which extends the idea to entities such as:
- devices
- service accounts
- applications
- network endpoints
- cloud workloads

UBA/UEBA can use:
- policies
- rules
- thresholds
- statistical baselines
- machine learning
- correlation across systems

It helps answer questions like:
- Is this user acting outside their normal pattern?
- Is this account accessing data it never accessed before?
- Is this device connecting from an unusual location?
- Is this service account making unusual API calls?
- Is this privileged user performing actions at an unusual time?

---

## What audit should check

Audit should verify that the other three As are working correctly.

| Area | Audit question |
|---|---|
| **Administration** | Were accounts created, changed, and removed correctly? |
| **Authentication** | Did users authenticate properly? Were there suspicious login patterns? |
| **Authorization** | Were users allowed or denied the correct actions? |
| **Overall** | Is access still appropriate? Are there orphaned accounts or excessive privileges? |

---

## Key takeaway

Audit is the feedback loop of IAM.

Without audit, the organization may:
- not notice compromised accounts
- not detect privilege abuse
- not find orphaned access
- not prove compliance
- not respond effectively to incidents

Good audit combines:
- logging
- centralized monitoring
- policy checks
- user behavior analytics
- regular access reviews
- incident response

---

[Previous: Privileged Access Management](/wiki/6-Privileged-Access-Management) | [Next: Federation, Enterprise IAM, and CIAM](/wiki/8-Federation-Enterprise-and-CIAM)
