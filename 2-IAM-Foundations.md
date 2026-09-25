# 2. IAM Foundations: Directories and Sync

Before discussing authentication, authorization, and audit, we need the foundation:

> **A place to store identity information, and a way to synchronize it.**

This is the “plumbing” of IAM.

---

## Start with user groups

When designing an IAM architecture, a good first question is:

> **What kinds of users do you have?**

A simple example might include:

| Top-level group | Example subgroups |
|---|---|
| Employees | Administrative staff, manufacturing, sales |
| Suppliers | Supplier users |
| Customers | Commercial customers, retail customers |

These groups are useful later when defining **roles**.

For example:
- employees may need email
- employees may need access to HR
- sales staff may need access to CRM
- finance staff may need access to the finance system

```mermaid
flowchart TB
  subgraph Users [User Groups]
    E[Employees]
    S[Suppliers]
    C[Customers]
  end

  subgraph Apps [Applications / Systems]
    HR[HR System]
    Mail[Email]
    CRM[CRM System]
    Fin[Finance System]
  end

  subgraph DirLayer [Directory Layer]
    AppDir[Application Directories]
    EntDir[Enterprise Directory]
  end

  E --> AppDir
  S --> AppDir
  C --> AppDir
  AppDir --> HR
  AppDir --> Mail
  AppDir --> CRM
  AppDir --> Fin

  Sync[Virtual Directory / Meta Directory]
  Sync -. "find, merge, or cache identity data" .-> AppDir
  Sync -. "provide integrated identity view" .-> EntDir
```

---

## Users have IDs and access rights

Each user needs:
- an identity
- accounts
- access rights

Identity information includes:
- name
- account
- department
- role
- contact information
- system-specific attributes

Anywhere that stores this information can be considered a **directory**.

---

## What is a directory?

A simple definition:

> A **directory** is wherever identity and user information is stored.

A directory usually includes:

| Component | Purpose |
|---|---|
| **Data store / database** | Stores the actual identity and account records |
| **Schema** | Defines how the information is organized and structured |
| **Protocol** | Provides a standard way to send requests and retrieve data |

A common protocol is **LDAP**, the Lightweight Directory Access Protocol.

People often say “LDAP directory.” More precisely, that means:

> a directory system that uses LDAP as the protocol for accessing identity data.

Microsoft’s **Active Directory** is one common example of a directory system that can be accessed through LDAP-like protocols.

---

## Perfect world vs real world

### Perfect world

In an ideal world:
- all user identity information is stored in one central **enterprise directory**
- every application uses that one directory
- access decisions are simple because identity data is centralized

### Real world

In reality:
- many applications have their own identity stores
- different systems expect different data formats
- organizations usually have multiple directories
- some applications are required to use specific identity stores

So the next best thing is:

> If you cannot store everything in one place, synchronize the identity data.

---

## Two common synchronization approaches

| Approach | How it works | Useful when |
|---|---|---|
| **Virtual directory** | Acts like an index. When a request comes in, it looks up the real data elsewhere and may cache it for performance | You want a unified view without copying all data into one place |
| **Meta directory** | Pre-fetches relevant identity data and stores it in an enterprise or central directory | You want commonly needed identity data already available in a central location |

### Virtual directory

A virtual directory does not necessarily own all the data.

Instead, it knows:
- where the data lives
- how to retrieve it
- how to merge or present it

It can act as an integrated view across multiple directories.

### Meta directory

A meta directory copies or pre-fetches relevant identity data into a central location.

It may not copy everything. It may only copy the parts needed for:
- authentication
- authorization
- administration
- reporting

---

## Key takeaway

The foundation of IAM requires:

1. a place to **store** identity information
2. a way to **synchronize** that information across systems

Without this foundation, authentication, authorization, and audit become much harder.

---

[Previous: Introduction](/wiki/1-Introduction) | [Next: Administration / Identity Governance](/wiki/3-Administration-Identity-Governance)
