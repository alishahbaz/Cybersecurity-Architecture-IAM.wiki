# 5. Authorization and Risk-Based Access

**Authorization** answers the question:

> **What are you allowed to do?**

Authentication proves who you are.

Authorization decides whether you may perform a specific action.

---

## Simple authorization vs adaptive authorization

Simple authorization is often binary:
- you are allowed
- you are not allowed

Modern authorization is more nuanced.

It may ask:
- Where are you accessing from?
- What device are you using?
- What type of action are you requesting?
- How much data or value is involved?
- Is this unusual for your normal behavior?
- Is this high-risk action happening at an unusual time?

This is often called:
- risk-based authorization
- adaptive access
- context-aware access

```mermaid
flowchart TB
  R[Access Request] --> C[Collect context]
  C --> L[Location]
  C --> T[Request type]
  C --> A[Amount / sensitivity]
  C --> F[Frequency / behavior]
  L --> D[Decision: Allow / Deny / Challenge / Restrict]
  T --> D
  A --> D
  F --> D
```

---

## Common authorization signals

| Signal | Example |
|---|---|
| **Location** | Allow access from corporate network; challenge access from unknown country |
| **Request type** | Viewing a bank balance is lower risk than transferring funds |
| **Amount or sensitivity** | Small transaction may be allowed; large transaction may require extra approval |
| **Frequency** | One transaction per month may be normal; 30 transactions in one day may be unusual |
| **Time** | Normal business hours may be low risk; unusual hours may increase risk |
| **Device** | Managed corporate device may be trusted; unknown device may require step-up authentication |
| **User history** | A user’s normal pattern can help detect anomalous behavior |

---

## Example: banking access

A bank may use risk-based authorization for different actions.

| Action | Risk level | Possible authorization decision |
|---|---|---|
| View account balance | Low | Allow |
| View transaction history | Low | Allow |
| Transfer small amount | Medium | Allow, but monitor |
| Transfer large amount | High | Require MFA or manager approval |
| Change payment beneficiary | High | Require additional verification |
| 30 transactions in one day | High if unusual | Challenge or temporarily block |

This is more flexible than a simple “yes” or “no.”

The system can decide:
- allow
- deny
- require another factor
- limit the amount
- require approval
- flag the activity for audit

---

## Authorization is not just user access

Authorization can apply to:
- users
- service accounts
- applications
- APIs
- workloads
- devices

A system may authenticate successfully but still be denied access because:
- the action is too risky
- the location is not allowed
- the request is outside policy
- the account is expired
- the user does not have the required role

---

## Key takeaway

Authentication answers:

> Who are you?

Authorization answers:

> What are you allowed to do right now, in this context, under these conditions?

Modern authorization is often **risk-based** and **adaptive**.

---

[Previous: Authentication and SSO](/wiki/4-Authentication-and-Single-Sign-On) | [Next: Privileged Access Management](/wiki/6-Privileged-Access-Management)
