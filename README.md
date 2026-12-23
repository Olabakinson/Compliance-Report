# PayGo: GDPR Applicability, ROPA, DPIA Screening & SOC 2 Control Readiness

This project documents a comprehensive **Governance, Risk, and Compliance (GRC)** readiness assessment evaluating **PayGo**'s extraterritorial **EU GDPR** compliance and **SOC 2 Type II** control posture ahead of its **Q4 2027** partnership with **NordBank Payments**. Based on `PayGo GDPR SOC2 Assessment Report_2.docx`, the analysis covers **Report Sections 3.1, 4.3, 5.1, 7.3, and 7.4**, addressing **GDPR Articles 3, 27, 30, and 35** alongside **AICPA SOC 2 Security and Availability Trust Services Criteria**. All findings strictly apply a case-brief evidence standard that distinguishes verified operational facts from undocumented controls explicitly flagged as **Evidence gap**.

## Table of Contents
- [Project Overview](#project-overview)
- [Network Topology](#network-topology)
- [Tools and Technologies](#tools-and-technologies)
- [Configuration Steps](#configuration-steps)
- [Results and Findings](#results-and-findings)
- [Author](#author)

## Project Overview
**PayGo** is a fintech headquartered in **Lagos, Nigeria** (~220 staff, with zero offices or personnel in the European Union) operating the **PayGo Remit** application in English and German with euro (**EUR**) pricing for approximately **85,000 EU customers** across **Ireland**, **Germany**, and the **Netherlands** sending remittances to **Nigeria** and **Ghana**. To enable instant euro payouts through **NordBank Payments** (an Irish bank) by **Q4 2027**, PayGo must present verifiable **GDPR compliance evidence** and complete a **SOC 2 Type II** report within **12 months**. The objective of this project is to establish **GDPR** territorial applicability and **Article 27** representative duties, build an audit-ready **Record of Processing Activities (`ROPA-001`)** and **DPIA screening** for **Customer Onboarding & KYC**, assess three high-priority **SOC 2** control domains (**Access & MFA**, **Change Management**, and **Backup & Availability**), and deliver a prioritized pre-audit remediation roadmap.

## Network Topology
Because this assessment reviews a cloud-hosted SaaS fintech architecture rather than a physical router lab, internal IP addressing schemes, VPC CIDR blocks, and hardware device lists are not disclosed in the source brief (**Evidence gap**). The documented cross-border cloud, SaaS, and data-flow topology comprises the following nodes and boundaries:

- **EU Customer Access Layer (Ireland, Germany, Netherlands):** Approximately **85,000 EU retail customers** connecting through the **PayGo Remit** app to submit KYC documents, initiate transfers, and raise support tickets.
- **Core Cloud Environment (EEA — AWS Ireland):** Hosts the `PayCore` money transfer platform storing bank details and transaction records. **Multi-Factor Authentication (MFA)** is currently enforced only on the **AWS console**, and daily automated backups run without restoration testing. The recommended target architecture adds **AWS Ireland Multi-AZ** high availability and encrypted cross-region backup replication in **AWS Frankfurt** to preserve **EEA data residency**.
- **Corporate Operations Hub (Lagos, Nigeria — Non-Adequate Jurisdiction):** Roughly **220 staff** remotely accessing corporate email (**no MFA**), KYC onboarding records, and third-party SaaS platforms, creating an undocumented **EU-to-Nigeria** restricted transfer boundary.
- **US-Based Third-Party Processors:** **IDCheck Pro (US)** processes government-issued ID photos and customer selfies for automated biometric facial recognition (**DPA signed**, with no **Chapter V** transfer mechanism documented); **HelpDesk 360 (US)** stores customer support tickets and call recordings (**no MFA**, with **3 former employees** retaining active accounts as of May 2026).
- **Marketing, Analytics & Fraud Services:** **MailBlast** manages outbound marketing emails, **TrackWise** performs in-app behavioral tracking, and an automated **Fraud Monitoring** engine scores activity and freezes accounts.
- **Target Banking Partner Rail (Ireland):** Planned **NordBank Payments** instant euro payout integration requiring **99.9% contractual availability**, **GDPR** alignment, and **SOC 2 Type II** assurance by **Q4 2027**.

## Tools and Technologies
- **Cloud Infrastructure & Backup Services:** **AWS (Ireland)** (`PayCore`, **AWS IAM**, **AWS Backup**, **Amazon RDS** snapshots), recommended **AWS Frankfurt** cross-region EEA replication
- **Third-Party SaaS & Operational Platforms:** **IDCheck Pro (US)** (biometric KYC verification), **HelpDesk 360 (US)** (support tickets and call recordings), **MailBlast** (email marketing), **TrackWise** (in-app tracking), corporate email
- **Identity & Access Management (Recommended Controls):** Centralized **SSO / Identity Provider (IdP)** (**Okta** or **Microsoft Entra ID**) with automated **SCIM** deprovisioning and 100% **MFA** enforcement
- **DevOps & Change Control:** Source code repository (**GitHub** / **GitLab**, protected `main` branch, Pull Requests), automated **CI/CD** testing gates, and change ticket tracking (**Jira**)
- **Privacy & Regulatory Standards:** **EU GDPR (Regulation (EU) 2016/679)** (**Articles 3, 4, 5, 6, 7, 9, 22, 27, 30, 32, 33, 35, 36, 37**, and **Chapter V Articles 44–49**), **EDPB Guidelines 3/2018**, **WP29 / EDPB DPIA Criteria** (`WP 248 rev.01`), **EU-US Data Privacy Framework (DPF)**, and **EU Standard Contractual Clauses (SCCs)**
- **Assurance & Audit Frameworks:** **AICPA SOC 2 Trust Services Criteria** covering **Security** (`CC6.1`, `CC6.2`, `CC6.3`, `CC6.6`, `CC7.2`, `CC7.4`, `CC7.5`, `CC8.1`, `CC9.1`) and **Availability** (`A1.1`, `A1.2`, `A1.3`)
- **Project Documentation:** `PayGo GDPR SOC2 Assessment Report_2.docx` and `ROPA-001`

## Configuration Steps
1. **Establish Scope & Evidence-Gap Baseline:** Documented PayGo's entity profile, five core processing activities, and **NordBank Payments** go-live milestones (**Q4 2027**), flagging every undocumented safeguard or operational detail as **Evidence gap**.
2. **Evaluate GDPR Territorial Scope & Roles (Report Sec. 3.1):** Assessed PayGo against **GDPR Article 3(1)**, **Article 3(2)(a)**, and **Article 3(2)(b)**, assigned **Data Controller** (**PayGo**) and **Data Processor** (**IDCheck Pro**) roles under **Article 4(7)–(8)**, and confirmed mandatory written appointment of an **Article 27(1) EU Representative** (recommending **Ireland** for **NordBank Payments** and **Irish DPC** alignment).
3. **Compile `ROPA-001` for Customer Onboarding & KYC (Report Sec. 4.3):** Documented all **Article 30(1)** fields (establishing that the **Article 30(5)** `<250` staff exemption does not apply), analyzed **Article 6(1)/(3)** EU/Member State AML lawful basis requirements and **Article 9(2)(a)/(g)** biometric conditions, captured the 5-year post-closure retention rule, and documented **Chapter V** international transfer gaps for **US** and **Nigeria** access.
4. **Execute DPIA Screening (Report Sec. 5.1):** Evaluated Onboarding & KYC against **GDPR Article 35(3)(b)** and
