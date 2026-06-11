# Microsoft Identity & Access Security Labs

![Microsoft Entra](https://img.shields.io/badge/Microsoft%20Entra-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Identity Security](https://img.shields.io/badge/Identity%20Security-00B294?style=for-the-badge&logo=microsoftdefender&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed%20✅-brightgreen?style=for-the-badge)

---

Hey there! I'm Ijay, and this repo documents my hands-on journey through the **Microsoft AI Skills Navigator** — specifically the *Build Your Identity Security Skillset* learning path.

I put this together because I believe the best way to show what you know is to show what you *did*. So instead of just listing certifications, I wanted to document the actual labs I worked through — what I configured, what I learned, and honestly, some of the things that surprised me along the way.

This covers **Microsoft Entra Identity Protection**, **Conditional Access**, **Microsoft Defender for Identity**, and a deep-dive into how AI agents are changing the way we manage identity risk. All labs were done hands-on in a live Microsoft Entra environment.

---

## What I Worked Through

| Module | Status |
|--------|--------|
| Manage Microsoft Entra Identity Protection | ✅ Done |
| Plan, Implement & Administer Conditional Access | ✅ Done |
| Introduction to Microsoft Entra Agent ID | ✅ Done |
| Interactive Case Study: Modernizing Access Control & Threat Resilience | ✅ Done |

---

## Module 1 — Manage Microsoft Entra Identity Protection

**10 units completed**

This was where things got real for me. Identity Protection is Microsoft Entra's engine for detecting and responding to compromised accounts — and it's more powerful than I expected.

### What I actually did in the labs

**Lab: Enable Sign-in Risk Policy**
I navigated to *Identity > Protection > Identity Protection* in the Entra admin center and configured both User Risk and Sign-in Risk policies from scratch.

For the **User Risk policy**, I set the risk threshold to *High* and configured it to require a password change — which is actually Microsoft's recommended approach (allow access but force remediation, rather than just blocking the user outright). That nuance stuck with me.

For the **Sign-in Risk policy**, I set the threshold to *High* and enforced MFA. The idea is that if a sign-in looks suspicious, don't block it immediately — challenge it first and let a legitimate user prove themselves.

**Lab: Configure MFA Registration Policy**
Set up the policy so that users get prompted to register for MFA at their next sign-in. Scoped it to all users and turned enforcement on.

### What clicked for me

The thing that really landed was the difference between **user risk** and **sign-in risk**. User risk is about the identity itself — has this account been compromised? Sign-in risk is about a specific authentication attempt — does *this particular login* look sketchy? They're separate signals that can each trigger different responses. Once I saw that, the whole policy design made way more sense.

I also learned about **Microsoft Defender for Identity** — it watches on-premises AD traffic via sensors on your domain controllers, then sends that data up to the cloud for analysis. It's basically a bridge between your old-school AD environment and modern cloud security.

And the **Identity Risk Management Agent** blew my mind a bit — it's an AI agent that proactively investigates risky users, writes up findings, and recommends whether to dismiss the risk or reset the password. It even lets admins ask it questions in a chat interface. That's a genuine shift in how security operations work.

---

## Module 2 — Plan, Implement & Administer Conditional Access

**12 units completed**

Conditional Access is Microsoft's "if this, then that" for access control. Sounds simple. It is not simple. But this module made it make sense.

### What I actually did in the labs

**Lab: Implement Conditional Access Policies**
Built policies from scratch — scoping them to specific users, groups, and cloud apps. Learned about **grant controls** (require MFA, require compliant device, require hybrid Azure AD join) and **session controls** (sign-in frequency, persistent browser session).

One thing I didn't expect: **report-only mode**. You can deploy a Conditional Access policy without it actually enforcing anything, and it'll tell you what *would have* happened. That's how you test policy changes safely before rolling them out. Really smart design.

I also used the **What If tool** to simulate sign-ins and check which policies would apply. That tool saved me from what would have been some genuinely confusing troubleshooting.

**Lab: Configure Authentication Session Controls**
Configured sign-in frequency and persistent browser sessions. Dug into **Continuous Access Evaluation (CAE)** — this one is cool. Instead of waiting for an access token to expire naturally (which can take up to an hour), CAE lets Entra push near-real-time revocations. So if an account gets compromised and you disable it, access is cut off within seconds, not an hour later.

### What I took away

Security defaults are a great starting point — they give you baseline MFA and block legacy auth for free. But once you move to Conditional Access, you get real control: who, what app, what conditions, what response. The **Conditional Access Optimization Agent** was interesting too — it analyzes your existing policy set and flags gaps or overly permissive configs using AI. It's like having a second pair of eyes on your policy design.

---

## Module 3 — Introduction to Microsoft Entra Agent ID

This one's forward-looking. As AI agents become part of how organizations work, they need identities too — and those identities need to be governed just like human ones.

This module covered how AI agents are registered in Microsoft Entra, how they authenticate, and how you apply least-privilege principles to non-human workloads. It also covers how Agent ID plugs into Identity Protection and Conditional Access — the same frameworks we use for people, now applied to AI.

It's early days for this, but I think understanding it now puts me ahead of the curve.

---

## Module 4 — Interactive Case Study: Modernizing Access Control & Threat Resilience

**4 units completed**

This was the capstone — a realistic scenario where a fictional organization had fragmented identity systems, legacy auth everywhere, and a growing threat surface. My job was to analyze the situation and design a solution using Microsoft technologies and Zero Trust principles.

### What I had to work through

- Identify what was actually broken in the existing architecture (spoiler: a lot)
- Map specific Microsoft Entra capabilities to the organization's business needs
- Design a phased rollout that wouldn't break operations while improving security
- Think through how attackers would move through the environment and design controls to stop them

### The big lesson

Zero Trust isn't a product you buy — it's a design philosophy. *Never trust, always verify.* And it has to be phased in carefully, not flipped on overnight. The case study really hammered home that good security architecture requires understanding the business, not just the technology.

---

## Skills I've Built

- Configuring User Risk and Sign-in Risk policies in Microsoft Entra ID Protection
- Designing and deploying Conditional Access policies from scratch
- Using report-only mode and the What If tool for safe policy testing
- Setting up MFA registration policies
- Monitoring and investigating risky users
- Understanding Continuous Access Evaluation (CAE)
- Working with Microsoft Defender for Identity's architecture
- Applying Zero Trust principles to real-world access control scenarios
- Understanding AI-driven security tools (Identity Risk Management Agent, CA Optimization Agent)
- Governing AI agent identities with Microsoft Entra Agent ID

---

## Tools Used

| Tool | What I used it for |
|------|--------------------|
| Microsoft Entra admin center | Everything — the main portal for all lab work |
| Microsoft Entra ID Protection | User/sign-in risk policies, risky user investigation |
| Microsoft Entra Conditional Access | Policy creation, testing, session controls |
| Microsoft Defender for Identity | Understanding on-prem identity threat detection |
| Microsoft Defender for Cloud Apps | App session control integration |
| Identity Risk Management Agent | AI-driven risky user triage and remediation |
| CA Optimization Agent | Policy gap analysis |
| Microsoft Entra Agent ID | AI agent identity governance |

---

## Where This Is Going

This learning path feeds directly into the **SC-300: Microsoft Identity and Access Administrator** certification, which is next on my list. But more than the cert, I wanted to actually *understand* this stuff — and building this repo is part of that process.

If you've got questions, feedback, or just want to connect — feel free to reach out.

---

*Completed via Microsoft AI Skills Navigator — Build Your Identity Security Skillset*
*Notes and documentation by IjayDxplora*
