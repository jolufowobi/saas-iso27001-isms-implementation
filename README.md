# 🔐 ISO/IEC 27001:2022 ISMS Implementation | SaaS Company

An information security management system (ISMS) built from zero for a fast-growing SaaS company: scope, context, gap assessments, risk method, asset and risk registers, Statement of Applicability, 16 policies and a first internal audit. The company started at security maturity Level 1 (Initial) and needed to be ready for ISO/IEC 27001:2022 certification within 12 months.

> **Note:** This project is based on a real client engagement delivered through Amdari. The organisation, people and identifying details have been changed to protect client confidentiality, so names, dates and approval records are illustrative.

---

## 📂 See the Work

### 1. Planning and context

| # | Document | What it is |
|---|---|---|
| 1 | [ISMS Project Charter](documents/1-planning/01-ISMS-Project-Charter.docx) | Purpose, objectives, 12-month plan, governance, stakeholder register and RACI matrix |
| 2 | [ISMS Scope Statement](documents/1-planning/02-ISMS-Scope-Statement.docx) | What the ISMS covers and what it leaves out, and why |
| 3 | [Context of the Organization](documents/1-planning/03-Context-of-the-Organization.docx) | Internal and external issues, interested parties and legal requirements (Clause 4) |
| 4 | [Clause 4–10 Gap Assessment](documents/1-planning/04-Clause-4-10-Gap-Assessment.xlsx) | 30 mandatory requirements scored against current practice |

### 2. Risk and controls

| # | Document | What it is |
|---|---|---|
| 5 | [Risk Management Policy](documents/2-risk/05-Risk-Management-Policy.docx) | 5 × 5 method, impact scales, risk appetite and acceptance authority |
| 6 | [Asset Register](documents/2-risk/06-Asset-Register.xlsx) | 36 information assets with owners, classification and CIA ratings |
| 7 | [Risk Register](documents/2-risk/07-Risk-Register.xlsx) | 31 risks scored before and after treatment, with heat map and appetite check |
| 8 | [Statement of Applicability](documents/2-risk/08-Statement-of-Applicability.xlsx) | All 93 Annex A controls, with the reason each one is included or excluded |
| 9 | [Annex A Gap Assessment Tracker](documents/2-risk/09-Annex-A-Gap-Assessment-Tracker.xlsx) | Control status, evidence log and remaining roadmap |

### 3. Policies

| Policy | Policy |
|---|---|
| [POL-001 Information Security](documents/3-policies/POL-001-Information-Security-Policy.docx) | [POL-010 Supplier Security](documents/3-policies/POL-010-Supplier-Security-Policy.docx) |
| [POL-002 Risk Management](documents/2-risk/05-Risk-Management-Policy.docx) | [POL-011 Asset Management](documents/3-policies/POL-011-Asset-Management-Policy.docx) |
| [POL-003 Access Control](documents/3-policies/POL-003-Access-Control-Policy.docx) | [POL-012 Information Classification and Handling](documents/3-policies/POL-012-Information-Classification-and-Handling-Policy.docx) |
| [POL-004 Acceptable Use](documents/3-policies/POL-004-Acceptable-Use-Policy.docx) | [POL-013 Remote Working and Endpoint Security](documents/3-policies/POL-013-Remote-Working-and-Endpoint-Security-Policy.docx) |
| [POL-005 Password and Authentication](documents/3-policies/POL-005-Password-and-Authentication-Policy.docx) | [POL-014 Logging and Monitoring](documents/3-policies/POL-014-Logging-and-Monitoring-Policy.docx) |
| [POL-006 Change Management](documents/3-policies/POL-006-Change-Management-Policy.docx) | [POL-015 Vulnerability Management](documents/3-policies/POL-015-Vulnerability-Management-Policy.docx) |
| [POL-007 Secure Development](documents/3-policies/POL-007-Secure-Development-Policy.docx) | [POL-016 Human Resources Security](documents/3-policies/POL-016-Human-Resources-Security-Policy.docx) |
| [POL-008 Incident Management](documents/3-policies/POL-008-Incident-Management-Policy.docx) | |
| [POL-009 Backup and Recovery](documents/3-policies/POL-009-Backup-and-Recovery-Policy.docx) | |

### 4. Internal audit

| # | Document | What it is |
|---|---|---|
| 10 | [Internal Audit Report](documents/4-audit/10-Internal-Audit-Report.docx) | Audit programme and plan, checklists, evidence sampled, 15 findings and conclusion |
| 11 | [Corrective Action Register](documents/4-audit/11-Corrective-Action-Register.xlsx) | Root cause, action, owner and verification for each finding |

*GitHub downloads these files instead of showing them. Open them in Word and Excel.*

---

## 🎯 The Scenario

The client is a remote-first SaaS company in Nigeria with 75 staff. Its workflow automation platform runs entirely on AWS and serves small and medium-sized businesses across Africa and Europe.

It had just signed three enterprise customers, and their due diligence asked the questions the company couldn't answer: Are you ISO 27001 certified? How do you protect our data? Do you have an incident response process? Do you manage vulnerabilities?

The honest answer was no. There was no ISMS, no policies, no risk process and no incident plan. On top of that:

| Weakness | Why it mattered |
|---|---|
| No MFA, shared AWS and admin passwords | One stolen password could open production, with no way to tell who did what |
| Developers had direct admin access to production | Unreviewed changes could break the platform or expose customer data |
| No change management or secure development | Insecure code could ship straight to customers |
| Untested backups | Nobody knew whether data could actually be restored |
| Incidents handled informally | An API key leaked to GitHub and a laptop was stolen, with no investigation either time |

The CEO wanted speed, and the CFO wanted proof that security spending paid off. So every control had to earn its place through risk.

---

## 🧭 How I Approached It

The programme follows Plan-Do-Check-Act over a 12-month plan. My work covers Phases 1 to 5.

| Phase | Timing | What I did | Output |
|---|---|---|---|
| 1. Initiation and planning | Month 1 | Set up governance, stakeholders, roles and scope | Charter, Scope Statement |
| 2. Context and Clause 4–10 review | Months 2–3 | Mapped context and legal duties, assessed the mandatory clauses, built the asset register and risk method | Context, Clause Gap Assessment, Asset Register, Risk Policy |
| 3. Annex A, risk and design | Months 4–5 | Assessed all 93 controls, rated risks, chose controls and wrote the policy suite | Risk Register, SoA, Annex A Tracker, 16 policies |
| 4. Control implementation | Months 6–8 | Tracked implementation and evidence, and re-rated each risk on what was actually in place | Updated Tracker and Risk Register |
| 5. Internal audit | Months 9–10 | Planned and reported the first internal audit, then logged corrective actions | Audit Report, Corrective Action Register |

Phases 6 and 7 (management review and certification) come next.

---

## 📊 Results

### Where it started

The Clause 4–10 assessment found **0 of 30 mandatory requirements fully met** (12 partly met, 18 not met), for **20% overall conformance**. Clauses 9 and 10, the "check" and "improve" parts of the standard, were at 0%.

### What changed

| Measure | Before | After Phase 4 |
|---|---|---|
| Annex A controls implemented | 8.9% | 73.3% |
| Critical risks | 4 | 0 |
| High risks | 18 | 2 |
| Risks outside appetite | 28 of 31 | 10 of 31 |
| Average risk score | 13.2 | 6.5 |

### Top Risks at the Start

| ID | Risk | Score | Key treatment |
|---|---|---|---|
| R-01 | Account takeover through stolen or guessed passwords, with no MFA on AWS root and admin accounts | 20 Critical | Enforce MFA, lock away root credentials, give every person their own account |
| R-04 | Unauthorized or mistaken production changes, because every developer had admin access | 20 Critical | Limit access to named engineers, deploy only through the pipeline, log break-glass access |
| R-06 | Secrets exposed in code, which had already happened once | 20 Critical | Secret scanning with push protection, a managed secrets store, scheduled key rotation |
| R-11 | Exploitation of known vulnerabilities, with no patching process | 20 Critical | Scan code, AWS and laptops, set fix times by severity, track fixes to closure |

The two risks still rated High after Phase 4 are data protection compliance (R-14) and AWS misconfiguration (R-17). The internal audit confirmed both.

### Statement of Applicability

90 of the 93 Annex A controls are included. Three are excluded, each with a reason and a trigger for review:

- **7.6 Working in secure areas:** there are no server rooms. The platform runs in AWS facilities covered by AWS's own certifications.
- **7.12 Cabling security:** the company owns no cabling that carries information.
- **8.30 Outsourced development:** all development is done in-house.

---

## 🔍 What the Internal Audit Found

**15 findings:** 1 major nonconformity, 9 minor nonconformities, 3 observations and 2 opportunities for improvement.

| Finding | Type | What the audit saw |
|---|---|---|
| NC-01 Data protection obligations not met | Major | No data protection lead, no records of processing, and no data processing terms with customers or sub-processors (NDPA 2023 and GDPR) |
| NC-02 No AWS secure configuration baseline | Minor | 2 of 12 sampled security groups allowed SSH from any internet address |
| NC-03 Access review not signed off | Minor | One system's review wasn't signed by its owner, and 2 leaver accounts were still active |
| NC-04 Emergency changes not reviewed on time | Minor | 23 of 25 sampled changes were approved, but the 2 emergency changes went 9 and 12 days without review (the rule is 2 business days) |

**Verified as working:** MFA on every sampled account, no shared accounts, all 75 laptops encrypted, a tested incident response plan, completed supplier assessments and 100% awareness training.

**Conclusion:** the ISMS is largely effective, but it isn't ready for the Stage 1 certification audit until NC-01 is closed. All 10 corrective actions have an owner and a root cause, and one is already closed and verified.

---

## 🌍 Frameworks and Regulations

| Reference | What it is | How I used it |
|---|---|---|
| ISO/IEC 27001:2022 | International standard for an information security management system | Clauses 4–10, Annex A, SoA and audit criteria |
| ISO/IEC 27002:2022 | Guidance on how to apply each Annex A control | What good looks like for each control |
| ISO/IEC 27005:2022 and ISO 31000:2018 | Guidance on information security risk and on risk management generally | Risk method, scales and treatment options |
| ISO 19011:2018 | Guidelines for auditing management systems | Internal audit programme, plan and approach |
| Nigeria Data Protection Act (NDPA) 2023 | Nigeria's data protection law | Legal register, privacy risks and audit criteria |
| EU GDPR | EU data protection law, which applies to European customers' personal data | Legal register, privacy risks and audit criteria |
| PCI DSS | Payment card security standard | Kept out of scope, because the payment provider handles card data |

---

## 💡 Key Learning

- **Let risk pick the controls.** The CFO's question was "why should we pay for this?" Scoring each risk against appetite gave a straight answer for every control.
- **The quick wins are basic.** MFA, removing shared accounts and restricting production access cleared most of the Critical risks.
- **Test controls that look done.** The audit still found leaver accounts left active and an open SSH port, in controls that existed on paper.
- **Legal duties need an owner.** Data protection was the one major finding, because nobody was named to own it.
- **Record incidents, even after the fact.** Recording the API key leak and laptop theft retrospectively turned two lost lessons into evidence.

---

## 🛠️ Tools

- Microsoft Excel (formulas, conditional formatting, data validation, heat map and dashboards)
- Microsoft Word
- GitHub and Markdown
