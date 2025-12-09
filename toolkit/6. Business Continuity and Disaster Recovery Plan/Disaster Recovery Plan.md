# Disaster Recovery Plan

*Example Academy · ISO/IEC 27001:2022 ISMS toolkit · illustrative data for a fictional school.*

**Restoring IT services and data after a major failure**

| Document control |  |
| --- | --- |
| Document owner | Head of IT |
| Approved by | Headteacher |
| Version | 1.0 |
| Classification | Internal |
| Review | Once a year |
| Related standards | ISO/IEC 27001:2022 A.5.30, A.8.13, A.8.14; ISO 22301:2019 |
| Word version | [Disaster Recovery Plan.docx](Disaster%20Recovery%20Plan.docx) |

## 1. Purpose

This plan sets out how the Head of IT restores Example Academy's IT systems and data after a major failure, such as ransomware, server loss, hardware failure or a cloud outage. It supports the Business Continuity Plan and controls A.5.30, A.8.13 and A.8.14.

## 2. Recovery objectives

| System | Tier | RTO | RPO | Backup method | Restore from |
| --- | --- | --- | --- | --- | --- |
| Student information system (cloud) | 1 | 4 hours | 24 hours | Provider backups plus nightly export | Provider, or export |
| Exam office files | 1 | 4 hours | 24 hours | Nightly to NAS plus encrypted cloud copy | Off-site cloud copy |
| Finance system | 1 | 1 day | 24 hours | Nightly encrypted cloud copy | Off-site cloud copy |
| Email and cloud storage | 1 | 4 hours | Provider | Provider retention plus third-party backup | Provider or backup |
| Shared staff drive | 2 | 2 days | 24 hours | Nightly to NAS plus cloud copy | NAS or cloud copy |
| Network (router, switch, Wi-Fi) | 1 | 4 hours | n/a | Saved configurations | Spare device plus saved config |
| Lab PCs | 3 | 5 days | n/a | Standard image | Re-image |
| School website | 2 | 2 days | 7 days | Host backups plus weekly export | Host or export |

**RTO** is the target time to restore the system. **RPO** is the maximum amount of data, measured in time, that may be lost.

## 3. Recovery team

| Role | Responsibility |
| --- | --- |
| Head of IT (recovery lead) | Runs the recovery, decides restore order, records actions |
| IT assistant or contractor | Carries out restores and rebuilds under the lead's direction |
| Data owners | Confirm restored data is complete and correct |
| Continuity lead | Receives updates and links with the Business Continuity Plan |

## 4. Recovery procedure

1. **Assess:** confirm what has failed, the likely cause and whether the backups are safe.
2. **Contain:** for a cyber attack, isolate affected devices and follow the incident plan before restoring; keep evidence (A.5.28).
3. **Decide:** choose the restore point that predates the problem and agree the order with the continuity lead.
4. **Restore tier 1 systems first:** exam office files, SIS export, finance, network.
5. **Verify:** data owners check samples (a mark sheet, an entry list, a recent receipt) and confirm in writing.
6. **Restore tier 2 and 3 systems.**
7. **Secure:** reset passwords if accounts may be compromised; patch the cause.
8. **Return to normal:** confirm with the continuity lead; record times against RTO and RPO.
9. **Review:** hold a post-incident review within two weeks and log corrective actions.

## 5. Ransomware-specific steps

- Do not pay a ransom without board approval and legal advice.
- Assume connected backups are compromised until checked; use the offline or immutable copy.
- Rebuild affected machines from clean images rather than cleaning them.
- Report to POTRAZ within 24 hours of becoming aware that personal data may have been accessed (Form DP3), and tell affected people within 72 hours where the risk is high.

## 6. Spares and resources

| Item | Where kept | Checked |
| --- | --- | --- |
| Spare switch and access point | Admin block store, away from the server room | Each term |
| Router configuration backup | Encrypted cloud storage and printed summary | After each change |
| Standard PC image | NAS and USB drive in safe | Each term |
| Recovery key register | Sealed envelope with headteacher | Yearly |
| Printed copy of this plan | Headteacher's office and Head of IT's home | Yearly |

## 7. Testing

Termly restore tests (A.8.13) prove data can be recovered. A full recovery exercise for one tier 1 system runs once a year. Results go to the management review.
