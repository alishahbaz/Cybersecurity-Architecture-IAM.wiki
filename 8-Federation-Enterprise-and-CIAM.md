# 8. Federation, Enterprise IAM, and CIAM

An organization’s identity domain rarely stops at its own boundary.

Users may need to access:
- cloud providers
- SaaS applications
- business partner systems
- customer portals
- mobile apps
- third-party services

To support this, IAM needs **federation**.

---

## What is identity federation?

Identity federation allows one organization to trust identity information from another organization.

A common model is:

- **Identity Provider, IdP**
  - the system that proves who the user is
- **Service Provider, SP**
  - the system that grants access to an application or service

Example:
- your company is the Identity Provider
- a SaaS application is the Service Provider
- the user logs into your company system
- the SaaS application trusts your company’s identity decision

```mermaid
flowchart LR
  subgraph HomeOrg ["Home Identity Domain"]
    U[User] --> IdP[Identity Provider]
  end

  subgraph OtherOrg ["Service Provider Domain"]
    SP["Service Provider<br/>Cloud / SaaS / Partner"]
  end

  IdP -->|Standard federation protocol| SP
  SP --> Access[Grant access based on identity and policy]
```

Federation uses industry-standard protocols. Common examples include SAML and OpenID Connect, though the exact protocol depends on the ecosystem.

---

## Enterprise IAM and workforce identity

**Enterprise IAM** is the broader IAM architecture for an organization.

It often focuses on the internal workforce:
- employees
- contractors
- consultants
- privileged users
- service accounts
- internal applications

A related term is **workforce identity management**.

This focuses on identity for people who work for or with the organization.

Key concerns:
- role-based access
- joining, moving, and leaving users
- privileged access
- application access
- compliance
- audit
- integration with HR systems

---

## Consumer IAM, or CIAM

**Consumer Identity and Access Management**, or **CIAM**, is IAM for external customers.

It is similar to enterprise IAM in some ways, but different in others.

| Concern | Enterprise / workforce IAM | CIAM |
|---|---|---|
| Primary users | Employees, contractors, privileged users | Customers, consumers, external users |
| Main goal | Security, control, compliance | Frictionless experience, privacy, trust |
| Proofing | May be more rigorous for sensitive roles | Often lighter for low-risk consumer accounts |
| Approval workflows | Common for access changes | Usually minimal or none |
| User experience | Important, but secondary to control | Extremely important |
| Privacy | Important | Often a major focus |
| Scale | Often internal scale | Can be very large public scale |

For CIAM, the goal is often:

> Make it easy for customers to create an account and access services, while protecting privacy and high-risk actions.

Examples:
- allow easy registration for a shopping account
- require stronger authentication before changing a payment method
- use risk-based checks before account recovery
- protect personally identifiable information
- support consent and privacy requirements

---

## The same foundation applies

Even though enterprise IAM and CIAM have different priorities, they share the same core IAM architecture:

- identity store
- synchronization
- administration
- authentication
- authorization
- audit
- federation where needed

The difference is how the controls are weighted.

---

## Key takeaway

IAM is not only for internal employees.

It also supports:
- enterprise identity
- workforce identity
- customer identity
- partner identity
- cloud and SaaS access
- cross-organization trust

Federation allows identity to cross security domains in a controlled, standards-based way.

---

[Previous: Audit and User Behavior Analytics](/wiki/7-Audit-and-User-Behavior-Analytics) | [Next: Reference Architecture](/wiki/9-Reference-Architecture)
