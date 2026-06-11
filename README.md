# 🛡️ Microsoft Identity & Access Security Labs

![Microsoft Entra](https://img.shields.io/badge/Microsoft%20Entra-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Security](https://img.shields.io/badge/Identity%20Security-00B294?style=for-the-badge&logo=microsoftdefender&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed%20✅-brightgreen?style=for-the-badge)

> **Portfolio documentation** of hands-on labs completed through the **Microsoft AI Skills Navigator** — *Build Your Identity Security Skillset* learning path. This repository showcases practical experience with Microsoft Entra ID, Identity Protection, Conditional Access, and Zero Trust security principles.
>
> ---
>
> ## 📋 Table of Contents
>
> - [About This Repository](#about-this-repository)
> - - [Skills Demonstrated](#skills-demonstrated)
>   - - [Learning Path Overview](#learning-path-overview)
>     - - [Module 1: Manage Microsoft Entra Identity Protection](#module-1-manage-microsoft-entra-identity-protection)
>       - - [Module 2: Plan, Implement, and Administer Conditional Access](#module-2-plan-implement-and-administer-conditional-access)
>         - - [Module 3: Introduction to Microsoft Entra Agent ID](#module-3-introduction-to-microsoft-entra-agent-id)
>           - - [Module 4: Interactive Case Study — Modernizing User Access Control](#module-4-interactive-case-study--modernizing-user-access-control-and-threat-resilience)
>             - - [Key Takeaways](#key-takeaways)
>               - - [Tools & Technologies](#tools--technologies)
>                
>                 - ---
>
> ## 📖 About This Repository
>
> This repository documents my completion of the **Build Your Identity Security Skillset** course on the Microsoft AI Skills Navigator platform. Each module contains hands-on exercises performed in a live Microsoft Entra environment, covering identity protection, risk-based policies, Conditional Access, and AI-powered security agents.
>
> All labs were completed using the **Microsoft Entra admin center** with a Global Administrator account in a dedicated lab tenant.
>
> ---
>
> ## 🧠 Skills Demonstrated
>
> - Configuring and enforcing **User Risk** and **Sign-in Risk** policies
> - - Setting up **Microsoft Entra Multifactor Authentication (MFA)** registration policies
>   - - Monitoring, investigating, and remediating **risky users**
>     - - Planning and deploying **Conditional Access** policies
>       - - Implementing **security defaults** and evaluating when to move beyond them
>         - - Managing **application controls** and **session management**
>           - - Continuous Access Evaluation (CAE)
>             - - Understanding **Microsoft Defender for Identity** architecture
>               - - Working with the **Identity Risk Management Agent** (AI-driven remediation)
>                 - - Applying **Zero Trust** principles to modernize identity infrastructure
>                  
>                   - ---
>
> ## 🗺️ Learning Path Overview
>
> | # | Module | Status |
> |---|--------|--------|
> | 1 | Manage Microsoft Entra Identity Protection | ✅ Complete |
> | 2 | Plan, Implement, and Administer Conditional Access | ✅ Complete |
> | 3 | Introduction to Microsoft Entra Agent ID | ✅ Complete |
> | 4 | Interactive Case Study: Modernizing User Access Control and Threat Resilience | ✅ Complete |
>
> ---
>
> ## Module 1: Manage Microsoft Entra Identity Protection
>
> **Units completed: 10/10** ✅
>
> This module covers the core capabilities of Microsoft Entra ID Protection — a security service that detects, investigates, and helps remediate identity-based risks.
>
> ### Units
>
> | Unit | Topic | Status |
> |------|-------|--------|
> | 1 | Introduction | ✅ |
> | 2 | Review Identity Protection Basics | ✅ |
> | 3 | Implement and Manage User Risk Policy | ✅ |
> | 4 | Exercise: Enable Sign-in Risk Policy | ✅ |
> | 5 | Exercise: Configure MFA Registration Policy | ✅ |
> | 6 | Monitor, Investigate, and Remediate Elevated Risky Users | ✅ |
> | 7 | Implement Security for Workload Identities | ✅ |
> | 8 | Explore Microsoft Defender for Identity | ✅ |
> | 9 | Explore the Identity Risk Management Agent | ✅ |
> | 10 | Summary and Resources | ✅ |
>
> ### Key Lab: Enable Sign-in Risk Policy
>
> In this hands-on exercise I configured both **User Risk** and **Sign-in Risk** policies in Microsoft Entra ID Protection:
>
> - Navigated to **Identity > Protection > Identity Protection** in the Entra admin center
> - - Configured the **User Risk policy** — set risk threshold to *High*, enforced *Require password change*
>   - - Configured the **Sign-in Risk policy** — set threshold to *High*, enforced *Require MFA*
>     - - Understood Microsoft's best practice recommendation: allow access with required remediation rather than blocking outright
>      
>       - ### Key Lab: Configure MFA Registration Policy
>      
>       - - Set up the **MFA registration policy** to prompt users to register for MFA at next sign-in
>         - - Scoped the policy to *All users* and set enforcement to *On*
>          
>           - ### Key Concepts Learned
>          
>           - - **Risk detections** are generated based on signals like unfamiliar sign-in location, anonymous IP, leaked credentials
>             - - **User risk** represents the probability a given identity or account is compromised
>               - - **Sign-in risk** represents the probability a given authentication request is not from the identity owner
>                 - - **Microsoft Defender for Identity** monitors on-premises AD traffic via sensors installed on domain controllers and AD FS servers, and sends data to the cloud service for analysis
>                   - - The **Identity Risk Management Agent** uses AI to proactively investigate risky users, generate findings, recommend remediation actions (dismiss risk or reset password), and answer admin questions via chat
>                    
>                     - ---
>
> ## Module 2: Plan, Implement, and Administer Conditional Access
>
> **Units completed: 12/12** ✅
>
> This module covers the full lifecycle of Conditional Access policies — from planning through testing and troubleshooting.
>
> ### Units
>
> | Unit | Topic | Status |
> |------|-------|--------|
> | 1 | Introduction | ✅ |
> | 2 | Plan Security Defaults | ✅ |
> | 3 | Exercise: Work with Security Defaults | ✅ |
> | 4 | Plan Conditional Access Policies | ✅ |
> | 5 | Implement Conditional Access Policy Controls and Assignments | ✅ |
> | 6 | Exercise: Implement Conditional Access Policies Roles and Assignments | ✅ |
> | 7 | Test and Troubleshoot Conditional Access Policies | ✅ |
> | 8 | Implement Application Controls | ✅ |
> | 9 | Implement Session Management and Continuous Access Evaluation | ✅ |
> | 10 | Exercise: Configure Authentication Session Controls | ✅ |
> | 11 | Microsoft Entra Conditional Access Optimization Agent | ✅ |
> | 12 | Summary and Resources | ✅ |
>
> ### Key Lab: Implement Conditional Access Policies
>
> - Created Conditional Access policies scoped to specific users, groups, and applications
> - - Configured **grant controls** (MFA, compliant device, hybrid Azure AD join) and **session controls**
>   - - Used **report-only mode** to test policy impact before enforcement
>     - - Troubleshot conflicting policies using the **What If** tool
>      
>       - ### Key Lab: Configure Authentication Session Controls
>      
>       - - Configured **sign-in frequency** to limit how long users stay authenticated
>         - - Set **persistent browser session** controls
>           - - Understood how **Continuous Access Evaluation (CAE)** enables near real-time revocation of access tokens
>            
>             - ### Key Concepts Learned
>            
>             - - **Security defaults** provide baseline protection for free-tier tenants but are replaced by Conditional Access in P1/P2 tenants
>               - - Conditional Access policies follow an **allow-list model** — if no policy matches, access is allowed
>                 - - **Application controls** use Microsoft Defender for Cloud Apps (MCAS) integration for session-level control
>                   - - The **Conditional Access Optimization Agent** uses AI to analyze the current policy set and suggest improvements to reduce risk gaps and overly permissive configurations
>                    
>                     - ---
>
> ## Module 3: Introduction to Microsoft Entra Agent ID
>
> **Status: ✅ Complete**
>
> This module introduces the concept of **Agent ID** in Microsoft Entra — how AI agents are registered, authenticated, and governed within the identity platform, extending identity principles to non-human workloads.
>
> ### Key Concepts Learned
>
> - How AI agents are represented as identities within Microsoft Entra
> - - Governance and lifecycle management of agent identities
>   - - Applying least-privilege access principles to AI agents
>     - - How Agent ID integrates with existing Entra ID Protection and Conditional Access frameworks
>      
>       - ---
>
> ## Module 4: Interactive Case Study — Modernizing User Access Control and Threat Resilience
>
> **Units completed: 4/4** ✅
>
> A real-world scenario-based case study that required analyzing business requirements and designing a secure identity architecture using Microsoft technologies and Zero Trust principles.
>
> ### Units
>
> | Unit | Topic | Status |
> |------|-------|--------|
> | 1 | Introduction | ✅ |
> | 2 | Interactive Case Study | ✅ |
> | 3 | Interactive Case Study Highlights | ✅ |
> | 4 | Summary | ✅ |
>
> ### Scenario Summary
>
> The case study presented a fictional organization struggling with **fragmented identity systems**, legacy authentication, and increasing threat exposure. I was tasked with:
>
> - Identifying operational and security challenges in the existing architecture
> - - Applying **Zero Trust principles** to design a modern access control solution
>   - - Mapping Microsoft Entra capabilities (Identity Protection, Conditional Access, MFA, Defender for Identity) to specific business requirements
>     - - Conducting architectural reasoning to assess threats and design a resilient, least-privilege identity posture
>      
>       - ### Key Takeaways from the Case Study
>      
>       - - Zero Trust requires *never trust, always verify* — no implicit trust based on network location
>         - - Phased rollout of Conditional Access using report-only mode reduces operational risk
>           - - Combining **Identity Protection risk policies** with **Conditional Access** creates layered, adaptive security
>             - - AI agents (Identity Risk Management Agent, CA Optimization Agent) reduce analyst fatigue by automating triage and recommending targeted remediations
>              
>               - ---
>
> ## 💡 Key Takeaways
>
> Completing this learning path gave me practical, hands-on experience with enterprise-grade identity security. The most important things I took away:
>
> 1. **Identity is the new perimeter** — protecting identities with risk-based policies is as important as network security
> 2. 2. **Layered defenses work** — combining Security Defaults → Conditional Access → Identity Protection → Defender for Identity creates defense in depth
>    3. 3. **AI-augmented security** is real and actionable today — tools like the Identity Risk Management Agent and CA Optimization Agent demonstrate how AI reduces response time and analyst workload
>       4. 4. **Zero Trust is a journey** — the case study reinforced that modernizing identity infrastructure requires phased, measured rollout with stakeholder alignment
>         
>          5. ---
>         
>          6. ## 🛠️ Tools & Technologies
>         
>          7. | Tool | Purpose |
> |------|---------|
> | Microsoft Entra admin center | Primary admin portal for all lab exercises |
> | Microsoft Entra ID Protection | Risk-based user and sign-in policy management |
> | Microsoft Entra Conditional Access | Policy-based access control |
> | Microsoft Defender for Identity | On-premises identity threat detection |
> | Microsoft Defender for Cloud Apps | Application session control integration |
> | Identity Risk Management Agent | AI-driven risky user investigation |
> | CA Optimization Agent | AI-driven Conditional Access policy review |
> | Microsoft Entra Agent ID | AI agent identity governance |
>
> ---
>
> ## 📜 Certification Path
>
> This learning path supports preparation for the **[SC-300: Microsoft Identity and Access Administrator](https://learn.microsoft.com/en-us/certifications/exams/sc-300/)** certification exam.
>
> ---
>
> *Completed via Microsoft AI Skills Navigator — Build Your Identity Security Skillset*
> *© Documentation and notes by IjayDxplora — for portfolio purposes only.*
