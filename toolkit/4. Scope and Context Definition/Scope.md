# ISMS Scope and Context

*Example Academy · ISO/IEC 27001:2022 ISMS toolkit · illustrative data for a fictional school.*

**Scope statement, context, interested parties and boundaries**

| Document control |  |
| --- | --- |
| Document owner | Head of IT |
| Approved by | Headteacher |
| Version | 1.0 |
| Classification | Internal |
| Review | Once a year |
| Related standards | ISO/IEC 27001:2022 clauses 4.1 to 4.4 |
| Word version | [Scope.docx](Scope.docx) |

## 1. Purpose

This document defines the boundaries of Example Academy's information security management system (ISMS) and the context it operates in, as required by ISO/IEC 27001:2022 clauses 4.1 to 4.3.

## 2. About the organisation

Example Academy is a fictional private secondary school with about 600 learners and 60 staff. It is a registered exam centre and relies on a small IT team of one or two people and several cloud services.

## 3. Scope statement

> The ISMS of Example Academy covers the management and protection of information used for teaching, assessment, examination administration, finance, human resources and school administration, at the main campus, on school-managed devices, and in the cloud services the school uses.

## 4. Boundaries

| Type | In scope | Out of scope |
| --- | --- | --- |
| Locations | Main campus, server room, exam store, offices, labs | Staff and learners' homes, except school devices used there |
| Information | Learner records, marks, exam entries and results, finance, HR, safeguarding records | Information held only by the exam board or ministry |
| Technology | School-owned devices, network, server, cloud email and storage, SIS, finance and payroll services, in-house apps, website | Personal devices, except when connected to school networks or school email |
| People | Staff, contractors, invigilators, volunteers, learners as users | Parents, except as recipients of information |
| Processes | Teaching support, assessment, exam administration, enrolment, finance, HR, IT operations |  |

## 5. Internal and external issues (4.1)

| Issue | Type | Effect on the ISMS |
| --- | --- | --- |
| Small IT team | Internal | Controls must be simple, automated and not rely on one person |
| Limited budget | Internal | Free and built-in tools preferred; spending prioritised by risk |
| Reliance on cloud services | Internal | Supplier and cloud controls carry much of the risk |
| Learners and visitors on site daily | Internal | Physical, network and acceptable use separation needed |
| Exam centre obligations | External | Strict confidentiality and evidence for exam materials |
| Data protection law: Cyber and Data Protection Act [Chapter 12:07] and SI 155 of 2024 | External | Data controller licence, certified DPO, rights requests and breach notice within 24 hours |
| Power and internet outages | External | Backup power and continuity planning are essential |
| Phishing and ransomware aimed at schools | External | Awareness, MFA, backup and monitoring are priorities |

## 6. Interested parties and requirements (4.2)

| Interested party | Requirements | Addressed by the ISMS? |
| --- | --- | --- |
| Learners | Accurate, private and available records | Yes |
| Parents and guardians | Protection of their children's data; genuine communications | Yes |
| Staff | Clear rules, working systems, protection of their own data | Yes |
| Board and owners | Managed risk, protected reputation, value for money | Yes |
| Exam boards | Secure handling of papers, entries and results | Yes |
| Data protection regulator (POTRAZ) | Licensed data controller, certified DPO, breach notice within 24 hours | Yes |
| Education ministry | Accurate returns, compliance with regulations | Yes |
| Suppliers | Clear requirements, cooperation in incidents | Yes |
| Insurer | Reasonable security measures as a condition of cover | Yes |

## 7. Interfaces and dependencies

- Exam board portals, used under the exam board's rules.
- Cloud providers for email, storage, SIS and payroll, managed through supplier controls (A.5.19 to A.5.23).
- Internet service provider, managed through network service controls (A.8.21).
- Shared facilities such as the school hall during exams, managed through secure area controls.

## 8. Exclusions

No Annex A controls are excluded. Development controls (A.8.4, A.8.25 to A.8.31, A.8.33) apply while the school builds its own apps. Any future exclusion is justified in the Statement of Applicability.

## 9. Approval

| Name | Role | Signature | Date |
| --- | --- | --- | --- |
|  | Headteacher |  |  |
