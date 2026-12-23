<div align="center">

# Hi, I'm Lokesh 👋

### Backend Engineer · Node.js · TypeScript · PostgreSQL

Building backend systems that hold up through retries, duplicates and crashes.

📍 Mumbai, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Lokesh_Dhingra-0A66C2?style=flat)](https://www.linkedin.com/in/lokesh-dhingra/)
[![Building WorkSphere](https://img.shields.io/badge/Building-WorkSphere-3178C6?style=flat&logo=typescript&logoColor=white)](https://github.com/dhingralokesh20/SaasPlatform/tree/dev)

[About](#about-me) · [WorkSphere](#what-im-building) · [Failure scenarios](#what-happens-when) · [Tech](#tech-i-work-with) · [Connect](#lets-connect)

</div>

---

## About me

I'm a backend-focused software engineer with **3+ years of experience** building services with **Node.js, TypeScript and PostgreSQL**.

I like the parts of backend engineering where the happy path isn't the interesting part: **concurrency, failure recovery, idempotency and consistency**.

### At work

My professional code lives in private repositories, so here's the short version:

**ACL Digital** · Full Stack Developer, mostly backend
- Own a third-party integration that connects an internal workflow to an external case-management platform
- Handle production incidents: find the root cause, write the RCA, fix it and backfill affected data
- Migrated high-volume user data for a live platform

**Argusoft** · previously
- Led a five-member auth team on a multi-tenant collaboration platform, and co-designed the service's architecture
- Designed and built the registration, onboarding and OTP password-reset flows
- Designed Kafka-based saga workflows across services, with compensation when a step fails

---

## What I'm building

### 🚀 [WorkSphere](https://github.com/dhingralokesh20/SaasPlatform/tree/dev)

> A multi-tenant SaaS platform I'm building outside work to explore backend and distributed-system problems beyond CRUD.

It's split into **Identity**, **Workspace** and **Notification** services. This is how an event, such as an OTP request, gets from an API call to an inbox:

```mermaid
sequenceDiagram
    participant I as Identity
    participant P as PostgreSQL
    participant W as Outbox worker
    participant K as Kafka
    participant N as Notification
    I->>P: Save state + event (one transaction)
    W->>P: Claim pending events
    W->>K: Publish
    alt Published
        W->>P: Mark completed
        K->>N: Deliver event
        N->>N: Dedupe by event ID, queue email
        N->>N: Decrypt, render, send
    else Kafka unavailable
        W->>P: Schedule retry with backoff
    end
```

| Part | Status |
| --- | --- |
| Identity → Notification flow | ✅ Working end to end |
| Workspace service | 🚧 In active development |

---

## What happens when…

Pick a failure and guess the answer before you open it. 👇

<details>
<summary><b>📨 …Kafka is down right after a user's change is saved?</b></summary>

<br>

The event isn't lost. It was saved in the **same PostgreSQL transaction** as the change, so the outbox worker can retry it: up to 5 times, with exponential backoff starting at 5 seconds.

🔎 [Read the outbox service](https://github.com/dhingralokesh20/SaasPlatform/blob/dev/apps/identity-service/src/services/outboxEvent.service.ts)

</details>

<details>
<summary><b>💥 …a worker crashes halfway through publishing?</b></summary>

<br>

Its claim goes stale after 30 minutes and the event is scheduled for retry. A **claim token** stops the old worker from completing it if it was only slow.

The catch: Kafka may already have the message, so it can be published twice. Which leads to… 👇

🔎 [Read the claim and recovery queries](https://github.com/dhingralokesh20/SaasPlatform/blob/dev/apps/identity-service/src/repositories/outboxEvent.repository.ts)

</details>

<details>
<summary><b>🔁 …the same event arrives twice?</b></summary>

<br>

Only one email is queued. A **unique constraint on the event ID** settles it, even if both deliveries race past the first check.

🔎 [Read the email repository](https://github.com/dhingralokesh20/SaasPlatform/blob/dev/apps/notification-service/src/email/repositories/email.repository.ts)

</details>

<details>
<summary><b>🔐 …someone reuses an old refresh token?</b></summary>

<br>

The session is revoked and the request is rejected. Rotation holds a **database row lock**, so two refreshes can't both succeed with the same token.

🔎 [Read the auth service](https://github.com/dhingralokesh20/SaasPlatform/blob/dev/apps/identity-service/src/services/auth.service.ts)

</details>

<details>
<summary><b>🔒 …someone reads an OTP event as it passes through Kafka?</b></summary>

<br>

They see ciphertext. The OTP is encrypted with **AES-256-GCM** before it enters the outbox and decrypted only when the email is rendered.

🔎 [Read the encryption utility](https://github.com/dhingralokesh20/SaasPlatform/blob/dev/apps/identity-service/src/utils/otp-encryption.util.ts)

</details>

---

## Tech I work with

| Area | Technologies |
| --- | --- |
| **Backend** | Node.js · TypeScript · Express · NestJS |
| **Data** | PostgreSQL · Redis · Sequelize |
| **Messaging** | Kafka · BullMQ |
| **Frontend** | React · Angular |
| **Tooling** | Docker · Vitest |

---

## Let's connect

I write about backend engineering, what I'm building and lessons from production problems on **[LinkedIn](https://www.linkedin.com/in/lokesh-dhingra/)**. If you'd have handled one of those failures differently, I'd like to hear how.

<div align="center">
<br>

**Build it. Break it. Understand why it broke. Make it harder to break next time.**

</div>
