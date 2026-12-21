# Identity Risk Assessment Plan: WatchGuard

![Version](https://img.shields.io/badge/version-2.0-1F385F)
![Status](https://img.shields.io/badge/status-complete-1240e0)
![Framework](https://img.shields.io/badge/framework-NIST%20SP%20800--30-1F385F)

A NIST SP 800-30 Rev. 1 risk assessment plan focused on identity and access. Version 2.0 narrows the original WatchGuard plan to the risks that come from how identities are created, granted access, authenticated, reviewed, and removed, and maps each risk area to NIST SP 800-53 AC, IA, and AU controls.

**[View this project on my portfolio website](https://shaneebanks.com/#projects)**

> **Fictional scenario.** Winterfell Cyber Solutions, WatchGuard, and all people and data in this plan are fictional and created for portfolio purposes.

---

## Read the documents

| Document | Pages | Description |
|---|---|---|
| [Identity Risk Assessment Plan (v2.0)](Identity_Risk_Assessment_Plan_v2.0.pdf) | 5 | Scope, evidence sources, risk model, roles, and monitoring schedule |
| [Identity Risk Register](WatchGuard_Identity_Risk_Register.xlsx) | Excel | The completed register: 7 identity risks rated, mapped to controls, and tied to POA&M items |

---

## Scenario

| Item | Detail |
|---|---|
| Organization | Winterfell Cyber Solutions (fictional) |
| System | WatchGuard |
| Security categorization | Moderate (C: Moderate, I: Moderate, A: Moderate) |
| Method | NIST SP 800-30 Rev. 1 |
| Focus | Identity and access risk |

## Identity components in scope

- Authentication service: Microsoft Entra ID, single sign-on, and MFA
- Access control and role assignments: application and database roles, security groups, and entitlements
- Privileged administrator accounts and their activation process
- Service accounts that connect applications to the database
- Identity lifecycle: joiner, mover, and leaver processes, including contractors and guests
- Identity and audit logs: sign-in logs, audit logs, and privileged activity records

## Assessment approach

| Step | What happens |
|---|---|
| 1. Prepare | Confirm scope, identity components, evidence sources, the risk model, and the people to interview |
| 2. Conduct | Identify identity threats and conditions, rate likelihood and impact, and record each risk in the identity risk register |
| 3. Communicate | Deliver the risk register to the System Owner and Authorizing Official, and carry findings into the SAR and POA&M |
| 4. Maintain | Track each risk through identity key risk indicators and update ratings as controls change |

## Identity risk areas

| ID | Identity risk area | Mapped NIST SP 800-53 controls |
|---|---|---|
| IR-01 | Excessive access privileges: users keep permissions from past roles | AC-2, AC-6, AC-6(7) |
| IR-02 | Leaver accounts stay enabled after termination | AC-2, AC-2(3), AC-2(4), IA-4 |
| IR-03 | Standing administrator rights with no approval or time limit | AC-6(5), IA-2(1) |
| IR-04 | MFA not enforced on every sign-in path | IA-2, IA-2(1) |
| IR-05 | Separation of duties conflict: users can approve their own access | AC-5 |
| IR-06 | Service account passwords never rotate or expire | IA-5 |
| IR-07 | Privileged activity logs are collected but not reviewed | AU-6 |

## Evidence sources

| Evidence | What it shows |
|---|---|
| User and group access exports | Who holds which roles and entitlements, and access kept from past roles |
| HR termination and transfer records | Whether leavers and movers lost access on time, including contractors |
| Privileged role assignments | Standing versus time-bound administrator access |
| Conditional Access and MFA settings | Sign-in paths where MFA is not enforced |
| Access review history | Reviews that closed without decisions or removals |
| Service account inventory | Password age, rotation, and where credentials are stored |
| Sign-in and audit logs | Whether privileged activity is reviewed, and by whom |

## Continuous monitoring

| Activity | Frequency | Risk tracked |
|---|---|---|
| Orphaned and leaver account report | Weekly | IR-02 |
| Privileged activity log review | Monthly | IR-03, IR-07 |
| Conditional Access and MFA coverage check | Monthly | IR-04 |
| User access reviews with auto-removal on no decision | Quarterly | IR-01, IR-05 |
| Service account credential rotation check | Quarterly | IR-06 |

## Related project

The [IAM Risk and Control Case Study](https://github.com/Sebanks1/IAM-IGA-RMF-Case-Study) carries these identity risks through the full RMF lifecycle, including control testing, findings, the POA&M, and the ATO.

## Version history

| Version | Date | Summary |
|---|---|---|
| 2.0 | December 2026 | Refocused on identity and access risk to align with the IAM Risk and Control Case Study. Scope narrowed to identity components, evidence sources changed to identity data, and risk areas mapped to AC, IA, and AU controls |
| 1.0 | October 2025 | Original NIST SP 800-30 risk assessment plan for the full WatchGuard system, with vulnerability scanning as the main evidence source ([view version 1.0](https://github.com/Sebanks1/NIST-Risk-Assessment-and-Risk-Management-Project)) |

## Author

**Shane Ebanks**, IAM Lead, DraeDreams LLC

[LinkedIn](https://www.linkedin.com/in/shaneebanks)
