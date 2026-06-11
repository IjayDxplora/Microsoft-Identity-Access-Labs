# Microsoft Identity & Access Security Labs

![Microsoft Entra](https://img.shields.io/badge/Microsoft%20Entra-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Identity Security](https://img.shields.io/badge/Identity%20Security-00B294?style=for-the-badge&logo=microsoftdefender&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed%20✅-brightgreen?style=for-the-badge)

This repo documents my hands-on work through the **Microsoft AI Skills Navigator** *Build Your Identity Security Skillset* learning path. I put it together because I think the best way to show what you know is to show what you actually did — not just list it. So this is a record of what I configured, what I ran into, and what actually landed for me.

All labs were completed in a live Microsoft Entra environment using a Global Administrator account.

## What I Worked Through

| Module | Status |
|--------|--------|
| Manage Microsoft Entra Identity Protection | ✅ Complete |
| Plan, Implement & Administer Conditional Access | ✅ Complete |
| Introduction to Microsoft Entra Agent ID | ✅ Complete |
| Interactive Case Study: Modernizing Access Control & Threat Resilience | ✅ Complete |

## Module 1 — Manage Microsoft Entra Identity Protection

**10 units completed**

This module is where things got real for me. Identity Protection is Microsoft Entra's engine for detecting and responding to compromised accounts and it is more capable than I expected going in.

**Lab: Enable Sign-in Risk Policy**

I navigated to Identity > Protection > Identity Protection in the Entra admin center and configured User Risk and Sign-in Risk policies from scratch. For the User Risk policy, I set the threshold to High and configured it to require a password change. That is actually Microsoft's recommended approach — allow access but force remediation rather than outright blocking the user. That nuance stuck with me. For the Sign-in Risk policy, I set the threshold to High and enforced MFA. The logic being: if a sign-in looks suspicious, challenge it rather than kill it.

**Lab: Configure MFA Registration Policy**

Set up the policy so users are prompted to register for MFA at their next sign-in. Scoped to all users, enforcement on.

**What clicked for me**

The distinction between user risk and sign-in risk is something I kept reading past until doing the lab made it concrete. User risk is about the identity itself — has this account been compromised? Sign-in risk is about a specific authentication attempt — does this particular login look like it belongs to the account owner? They are separate signals that trigger separate responses. Once I saw that in practice, the whole policy design made sense.

Microsoft Defender for Identity also deserves a mention here. It monitors on-premises AD traffic via sensors installed on domain controllers and AD FS servers, then sends that telemetry to the cloud for analysis. It bridges your legacy AD environment into the modern security stack in a way that is genuinely useful.

The Identity Risk Management Agent was the most interesting discovery in this module. It is an AI agent that proactively investigates risky users, writes up findings, and recommends whether to dismiss the risk or force a password reset. Admins can also interrogate it in a chat interface. That is not a demo feature — that is a real shift in how security operations work at scale.

## Module 2 — Plan, Implement & Administer Conditional Access

**12 units completed**

Conditional Access is Microsoft's policy engine for access control. It sounds straightforward. It is not. But working through this module made it genuinely make sense.

**Lab: Implement Conditional Access Policies**

Built policies from scratch, scoping them to specific users, groups, and cloud apps. Worked through grant controls — require MFA, require compliant device, require hybrid Azure AD join — and session controls. The most useful thing I learned was report-only mode. You can deploy a Conditional Access policy without it enforcing anything, and it will show you what would have happened. That is how you validate policy changes safely before they touch real users. I also used the What If tool to simulate sign-ins and test which policies would fire. That tool alone would have saved me hours of confusion on a real deployment.

**Lab: Configure Authentication Session Controls**

Configured sign-in frequency and persistent browser session controls. The thing that stood out was Continuous Access Evaluation. Instead of waiting up to an hour for an access token to naturally expire, CAE enables near real-time revocation. Disable a compromised account and access is cut within seconds, not on the next token refresh cycle. That matters operationally.

**What I took away**

Security defaults are a solid baseline for tenants without a P1 or P2 license, but they are a blunt instrument. Conditional Access gives you real control over who, what, when, and under what conditions access is granted or challenged. The Conditional Access Optimization Agent was interesting here too — it analyses your existing policy set and flags gaps or overly permissive configurations. It is the kind of review that normally requires a senior engineer to sit down with the policy matrix for a few hours.

## Module 3 — Introduction to Microsoft Entra Agent ID

AI agents need identities too and those identities need to be governed. This module covers how agents are registered in Microsoft Entra, how they authenticate, and how you apply least-privilege principles to non-human workloads. It also connects Agent ID back into Identity Protection and Conditional Access — the same frameworks we use for people, now extended to AI. This area is early but understanding it now is the right move.

## Module 4 — Interactive Case Study: Modernizing Access Control & Threat Resilience

**4 units completed**

A scenario-based capstone where a fictional organisation had fragmented identity systems, legacy authentication, and a growing attack surface. My task was to analyse the situation and design a solution using Microsoft Entra capabilities and Zero Trust principles.

I had to identify what was actually broken in the existing architecture, map specific Entra capabilities to the organisation's business requirements, design a phased rollout that would not break operations, and think through how an attacker would move through the environment and where controls would stop them.

The main thing the case study drilled home is that Zero Trust is not a product. It is a design philosophy — never trust, always verify — and it has to be rolled out carefully, with stakeholder alignment, not flipped on overnight. The combination of Identity Protection risk policies layered on top of Conditional Access is where that philosophy becomes operational. One catches compromised identities. The other controls what they can access even before a full investigation is complete.

## Skills Built

Configuring User Risk and Sign-in Risk policies in Microsoft Entra ID Protection. Designing and deploying Conditional Access policies from scratch. Using report-only mode and the What If tool for safe policy testing. Configuring MFA registration policies. Monitoring and investigating risky users. Understanding Continuous Access Evaluation. Working with Microsoft Defender for Identity's sensor architecture. Applying Zero Trust principles to real-world access control design. Working with AI-driven security tools including the Identity Risk Management Agent and Conditional Access Optimization Agent. Governing AI agent identities through Microsoft Entra Agent ID.

## Tools Used

| Tool | What I used it for |
|------|--------------------|
| Microsoft Entra admin center | Primary portal for all lab work |
| Microsoft Entra ID Protection | User and sign-in risk policy configuration, risky user investigation |
| Microsoft Entra Conditional Access | Policy creation, report-only testing, session controls |
| Microsoft Defender for Identity | On-premises identity threat detection architecture |
| Microsoft Defender for Cloud Apps | App session control integration |
| Identity Risk Management Agent | AI-driven risky user triage and remediation recommendations |
| CA Optimization Agent | Policy gap analysis and coverage review |
| Microsoft Entra Agent ID | AI agent identity registration and governance |

## Where This Is Going

This learning path feeds directly into the SC-300: Microsoft Identity and Access Administrator certification, which is next on my list. More than the credential though, I wanted to actually understand this stack — and building this documentation is part of how I do that.

*Completed via Microsoft AI Skills Navigator — Build Your Identity Security Skillset*
*Documentation by IjayDxplora · June 2026*
