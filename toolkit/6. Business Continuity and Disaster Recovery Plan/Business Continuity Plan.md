# Business Continuity Plan

*Example Academy · ISO/IEC 27001:2022 ISMS toolkit · illustrative data for a fictional school.*

**Keeping teaching, exams and administration running through disruption**

| Document control |  |
| --- | --- |
| Document owner | Deputy head |
| Approved by | Headteacher |
| Version | 1.0 |
| Classification | Internal |
| Review | Once a year |
| Related standards | ISO/IEC 27001:2022 A.5.29, A.5.30; ISO 22301:2019 |
| Word version | [Business Continuity Plan.docx](Business%20Continuity%20Plan.docx) |

## 1. Purpose and scope

This plan sets out how Example Academy keeps its most important activities running, or restores them quickly, after a disruption such as a long power cut, loss of internet, a cyber attack or loss of a building. It supports ISO/IEC 27001:2022 controls A.5.29 and A.5.30 and follows the approach of ISO 22301:2019 at a level suited to a school.

## 2. Critical activities and recovery targets

The business impact analysis below lists each critical activity, the longest it can stop before harm becomes serious (maximum tolerable period of disruption, MTPD), and the target time to resume it (recovery time objective, RTO).

| Activity | Depends on | MTPD | RTO | Owner |
| --- | --- | --- | --- | --- |
| Exam administration (entries, conduct, results) | Exam office PC, exam board portal, secure store, internet | 1 day in exam season | 4 hours | Exams officer |
| Teaching and learning | Classrooms, learning platform, staff laptops | 3 days | 1 day | Deputy head |
| Safeguarding and attendance | SIS, registers, phones | Same day | 2 hours (paper fallback) | Deputy head |
| Communication with parents | Email, SMS service, website | 1 day | 4 hours | Office |
| Fees and payroll | Finance system, bank access | 5 days (2 days at month end) | 1 day | Bursar |
| Reporting (marks and reports) | SIS, shared drives | 5 days outside deadlines | 2 days | Heads of department |

## 3. Scenarios

| Scenario | First actions | Fallback |
| --- | --- | --- |
| Power cut longer than 2 hours | Check UPS status; start generator or inverter; protect server shutdown | Paper registers; mobile hotspot for exam office |
| Internet outage | Confirm with provider; switch to backup link | Mobile data router; work offline and sync later |
| Ransomware or major cyber incident | Isolate affected devices; call incident lead; follow incident plan | Restore from off-site backup (see Disaster Recovery Plan) |
| Loss of the server room | Move critical work to cloud services; order replacement | Restore from off-site backup to replacement hardware |
| Building unavailable | Move classes and exams to alternative rooms agreed in advance | Remote learning; exam board special arrangements |
| Key person unavailable | Use documented procedures and the named deputy | Peer school or contractor support |

## 4. Roles

| Role | Responsibility |
| --- | --- |
| Continuity lead (deputy head) | Declares a disruption, leads the response, decides when normal work resumes |
| Headteacher | Approves major decisions, communicates with the board and parents |
| Head of IT | Restores IT services; leads the Disaster Recovery Plan |
| Exams officer | Protects exam materials; contacts the exam board |
| Bursar | Manages suppliers, insurance and emergency spending |
| Office | Runs communication to staff and parents |

## 5. Activation

1. Anyone who sees a disruption reports it to the continuity lead.
2. The continuity lead assesses it against the recovery targets.
3. If a critical activity will miss its RTO, the lead activates this plan and informs the headteacher.
4. The team meets (in person or by phone) within 30 minutes and assigns actions.
5. Security rules stay in force; approved workarounds are used (A.5.29).
6. The lead logs decisions and times throughout.

## 6. Communication

| Audience | Who informs | How | When |
| --- | --- | --- | --- |
| Staff | Office | Phone tree, WhatsApp group, email | Within 1 hour |
| Parents | Headteacher | SMS and website | Within 4 hours if learners are affected |
| Exam board | Exams officer | Exam board contact route | At once if exams are affected |
| Board | Headteacher | Phone | Same day for major disruption |
| Insurer and authorities | Bursar | As in the contact list | As required |

## 7. Security during disruption

- No school data sent to personal email or personal cloud accounts; use the approved mobile hotspot instead.
- Exam materials stay in the secure store; if the store is unsafe, follow the exam board's instructions.
- Paper records used as fallback are collected, locked away and entered into systems afterwards.

## 8. Testing and maintenance

- A tabletop exercise once a year, before the main exam series.
- A technical continuity test once a year (see A.5.30 example).
- Contact lists checked each term; the plan reviewed yearly and after every activation.

## 9. Contact list

| Role or organisation | Name | Phone | Email |
| --- | --- | --- | --- |
| Continuity lead |  |  |  |
| Head of IT |  |  |  |
| Exams officer |  |  |  |
| Internet provider support |  |  |  |
| Power and generator service |  |  |  |
| Exam board contact |  |  |  |
| Insurer |  |  |  |
