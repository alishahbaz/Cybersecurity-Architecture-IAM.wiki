# 4. Authentication and Single Sign-On

**Authentication** answers the question:

> **Who are you?**

It is the process of verifying the identity of a user, device, or system.

---

## The three classic authentication factors

Authentication is usually based on one or more of these factors:

| Factor | Example | Notes |
|---|---|---|
| **Something you know** | Password, PIN, security answer | Common, but can be shared, guessed, phished, or forgotten |
| **Something you have** | Mobile phone, security token, smart card | The user must possess the device |
| **Something you are** | Fingerprint, face, other biometric | Based on a physical characteristic |

```mermaid
flowchart TB
  A[Authentication: Who are you?] --> K["Something you know<br/>Password, PIN, answer"]
  A --> H["Something you have<br/>Phone, token, device"]
  A --> B["Something you are<br/>Fingerprint, face, biometric"]
  K --> MFA[Multi-Factor Authentication]
  H --> MFA
  B --> MFA
  MFA --> Future[Passwordless / low-friction authentication]
```

---

## Something you know

Examples:
- password
- PIN
- passcode
- security question answer

The problem with knowledge-based authentication is that knowledge can be shared.

If a password leaves one person’s mind and enters another person’s mind, it is no longer a strong proof of identity.

Other issues:
- users reuse passwords
- users forget passwords
- passwords can be phished
- passwords can be stolen in data breaches

---

## Something you have

Examples:
- mobile phone
- push notification device
- one-time password app
- hardware token
- smart card

A common example today is the mobile phone.

The system sends something like:
- an SMS code
- a push notification
- a one-time password

The user proves possession by responding from the device.

This is stronger than a password alone because an attacker would need to compromise the device as well.

---

## Something you are

Examples:
- fingerprint
- face recognition
- voice print
- other biometric characteristics

Biometrics can be convenient, but they are not perfect.

Some biometrics, such as voice prints, are becoming less reliable due to advances in synthetic media and deepfakes.

---

## Multi-factor authentication

The best authentication systems do not rely on only one factor.

They use **multi-factor authentication**, or **MFA**.

Examples:
- something you have + something you are
  - push notification to phone + face recognition
- something you know + something you have
  - password + one-time code
- something you know + something you have + something you are
  - password + phone code + fingerprint

MFA improves security because an attacker must compromise multiple factors.

---

## Passwordless authentication

A growing trend is **passwordless authentication**.

The goal is to reduce dependence on something the user knows, because passwords are:
- forgotten
- reused
- phished
- stolen
- expensive to reset

Passwordless does not mean no security.

It usually means:
- use stronger factors
- reduce reliance on passwords
- improve user experience
- lower helpdesk reset costs

For example:
- user receives a push notification
- user approves it on their phone
- user unlocks the device with face recognition
- access is granted without typing a password

---

## Single sign-on, or SSO

**Single sign-on** allows a user to authenticate once and then access multiple systems.

Without SSO:

- user has separate credentials for system A
- user has separate credentials for system B
- user has separate credentials for system C
- user must remember multiple passwords

With SSO:

- user authenticates once
- the identity provider proves the user’s identity
- the identity provider grants access to other systems

```mermaid
flowchart LR
  U[User] -->|Authenticate once| IdP[Identity Provider / SSO]
  IdP -->|Trust / credential / token| S1[System 1]
  IdP --> S2[System 2]
  IdP --> S3[System 3]
```

---

## Does SSO reduce security?

A common objection is:

> If someone compromises one login, they can access many systems.

The answer is:

> That is why you use multi-factor authentication.

SSO combined with MFA often improves security because:
- the user has fewer passwords to manage
- the user is less likely to reuse the same weak password everywhere
- the initial login is protected by stronger authentication
- access can be tied to identity, role, and risk

In many cases, SSO makes security better and users happier at the same time.

---

## Key takeaway

Authentication proves identity.

The strongest modern approach is:
- multi-factor authentication
- reduced reliance on passwords
- single sign-on for convenient and consistent access
- risk-aware authentication where appropriate

---

[Previous: Administration / Identity Governance](wiki/3-Administration-Identity-Governance) | [Next: Authorization and Risk-Based Access](wiki/5-Authorization-and-Risk-Based-Access)