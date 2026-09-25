# 1. Introduction to IAM

In the broader cybersecurity architecture series, the first videos covered fundamental concepts. The next several videos cover the major domains of cybersecurity architecture.

This page covers the **Identity and Access Management (IAM)** domain.

---

## Why IAM matters

A common phrase in modern security is:

> **Identity is the new perimeter.**

This means that protecting the network edge is no longer enough.

Users, devices, and workloads can be anywhere:
- inside the office
- remote
- on mobile devices
- in the cloud
- in SaaS applications
- in partner networks

Because of that, security systems need to answer a very basic question early:

> **Who or what is trying to access the system?**

Once the system knows the identity, it can make better security decisions.

---

## The Four As

IAM is often explained using the **Four As**.

| A | Purpose |
|---|---|
| **Administration** | Define, create, manage, and remove access rights |
| **Authentication** | Determine who the user or system is |
| **Authorization** | Determine whether the user is allowed to perform a specific action |
| **Audit** | Review logs and evidence to verify that the other three As worked correctly |

```mermaid
flowchart TB
  N["Network-only perimeter"] --> Risk["Not enough for cloud, remote, mobile, and API access"]
  Risk --> I["Identity & Access Management"]
  I --> Q["Answer early: who is this user or system?"]
  Q --> P["Control access based on identity, role, risk, and policy"]
```

---

## The big picture

IAM does not just mean passwords.

It includes:
- storing user information
- synchronizing identity data across systems
- creating and removing accounts
- assigning roles and permissions
- proving who the user is
- deciding what the user may do
- monitoring privileged users
- auditing activity
- extending trust across organizations

The next page explains the foundation layer of IAM.

---

[Previous: Home](wiki/README) | [Next: IAM Foundations](wiki/2-IAM-Foundations)