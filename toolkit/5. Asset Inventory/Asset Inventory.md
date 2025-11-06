# Asset Inventory

*Example Academy · ISO/IEC 27001:2022 ISMS toolkit · illustrative data for a fictional school.*

Excel version, with formulas, drop-down lists and summary sheets: [Asset Inventory.xlsx](Asset%20Inventory.xlsx). Values below are the workbook's calculated results.

## How to use

- **Purpose:** Lists the information and other associated assets in the ISMS scope, each with an owner and classification (A.5.9, A.5.12).
- **Sheets:** Hardware · Software and Services · Information Assets · Summary.
- **Ratings:** Confidentiality (C), integrity (I) and availability (A) from 1 (low) to 3 (high). Criticality is the highest of the three and calculates itself.
- **Columns to edit:** All shaded columns. Add new assets at the bottom of each sheet; keep IDs unique.
- **Example data:** Assets are illustrative for a fictional school.

## Hardware

| Asset ID | Asset | Type | Description | Owner | Location | Classification | C | I | A | Criticality | Related controls | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HW-001 | File server | Server | Stores shared drives and exam office files | Head of IT | Server room | Confidential | 3 | 3 | 3 | High | A.7.5, A.8.13, A.8.14 | In use |
| HW-002 | Backup NAS | Storage | Local backup target | Head of IT | Admin block store | Confidential | 3 | 3 | 2 | High | A.8.13, A.8.24 | In use |
| HW-003 | Core router and firewall | Network | Internet gateway | Head of IT | Server room | Internal | 2 | 3 | 3 | High | A.8.20, A.8.21 | In use |
| HW-004 | Core switch | Network | Connects all buildings | Head of IT | Server room | Internal | 1 | 3 | 3 | High | A.8.14, A.8.22 | In use |
| HW-005 | Wi-Fi access points (12) | Network | Staff, learner and guest Wi-Fi | Head of IT | All buildings | Internal | 2 | 2 | 3 | High | A.8.20 | In use |
| HW-006 | Staff laptops (60) | Endpoint | Issued to teaching and office staff | Head of IT | Staff (mobile) | Confidential | 3 | 2 | 2 | High | A.8.1, A.8.24 | In use |
| HW-007 | Lab PCs (80) | Endpoint | Two computer labs | Head of IT | Labs 1 and 2 | Internal | 1 | 2 | 2 | Medium | A.8.9, A.8.19 | In use |
| HW-008 | Exam office PC | Endpoint | Exam entries and results | Exams officer | Exam office | Confidential | 3 | 3 | 3 | High | A.7.8, A.8.1 | In use |
| HW-009 | Bursary PCs (3) | Endpoint | Finance and payroll | Bursar | Bursary | Confidential | 3 | 3 | 2 | High | A.7.8, A.8.1 | In use |
| HW-010 | Multifunction printers (6) | Peripheral | Printing and scanning; stores documents on disk | Head of IT | Offices and staffroom | Internal | 2 | 1 | 2 | Medium | A.7.14, A.8.22 | In use |
| HW-011 | CCTV recorder and cameras | Physical security | Entrances, labs, server room, exam store | Bursar | Security office | Confidential | 3 | 2 | 2 | High | A.7.4, A.8.17 | In use |
| HW-012 | UPS units | Power | Backup power for server, router, exam office | Head of IT | Server room, exam office | Internal | 1 | 1 | 3 | High | A.7.11 | Planned |
| HW-013 | Spare switch and access point | Network | Redundancy spares | Head of IT | Admin block store | Internal | 1 | 1 | 2 | Medium | A.8.14 | Planned |
| HW-014 | Encrypted USB sticks (5) | Storage media | For Confidential data transfers | Head of IT | IT office safe | Confidential | 3 | 2 | 1 | High | A.7.10, A.8.24 | In use |
| HW-015 | Projectors and classroom PCs | Endpoint | Teaching displays | Head of IT | Classrooms | Internal | 2 | 1 | 2 | Medium | A.7.7, A.8.1 | In use |

## Software and Services

| Asset ID | Asset | Type | Description | Owner | Location | Classification | C | I | A | Criticality | Related controls | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SW-001 | Student information system | Cloud service | Learner records, marks, attendance, reports | Deputy head | Cloud (vendor) | Confidential | 3 | 3 | 3 | High | A.5.23, A.8.3, A.8.15 | In use |
| SW-002 | Email and cloud storage suite | Cloud service | Staff and learner email, documents | Head of IT | Cloud (vendor) | Confidential | 3 | 3 | 3 | High | A.5.23, A.8.5, A.8.12 | In use |
| SW-003 | Finance system | Application | Fees, payments, accounts | Bursar | Bursary PC and cloud | Confidential | 3 | 3 | 2 | High | A.5.3, A.8.5 | In use |
| SW-004 | Payroll service | Cloud service | Staff pay | Bursar | Cloud (supplier) | Confidential | 3 | 3 | 2 | High | A.5.19, A.5.20 | In use |
| SW-005 | Exam board portal | External service | Entries and results | Exams officer | Exam board | Confidential | 3 | 3 | 3 | High | A.5.14, A.5.17 | In use |
| SW-006 | Learning platform | Cloud service | Assignments and resources | Deputy head | Cloud (vendor) | Internal | 2 | 2 | 2 | Medium | A.5.23 | In use |
| SW-007 | School website | Web application | Public information and news | Office | Web host | Public | 1 | 3 | 2 | High | A.8.8, A.8.30 | In use |
| SW-008 | Report card generator | In-house app | Builds termly report PDFs | Head of IT | Cloud repository and server | Confidential | 3 | 3 | 2 | High | A.8.25, A.8.28, A.8.31 | In use |
| SW-009 | SimpleRisk Core | Application | GRC register for the ISMS | Head of IT | Server | Internal | 2 | 3 | 2 | High | A.5.1, A.5.36 | In use |
| SW-010 | Backup service | Cloud service | Encrypted off-site backups | Head of IT | Cloud (vendor) | Confidential | 3 | 3 | 3 | High | A.8.13 | In use |
| SW-011 | DNS web filtering service | Cloud service | Filters learner and staff browsing | Head of IT | Cloud (vendor) | Internal | 1 | 2 | 2 | Medium | A.8.23 | Planned |
| SW-012 | Anti-malware console | Cloud service | Endpoint protection management | Head of IT | Cloud (vendor) | Internal | 2 | 3 | 2 | High | A.8.7 | In use |
| SW-013 | SMS messaging service | Cloud service | Parent notifications | Office | Cloud (supplier) | Internal | 2 | 2 | 2 | Medium | A.5.19 | In use |
| SW-014 | Office productivity software | Software | Licensed desktop applications | Head of IT | All PCs | Internal | 1 | 2 | 2 | Medium | A.5.32, A.8.19 | In use |

## Information Assets

| Asset ID | Asset | Type | Description | Owner | Location | Classification | C | I | A | Criticality | Related controls | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-001 | Learner records | Personal data | Names, dates of birth, contacts, enrolment details | Data protection lead | SIS | Confidential | 3 | 3 | 2 | High | A.5.34, A.8.3 | In use |
| IN-002 | Health and safeguarding records | Special category data | Medical notes, safeguarding concerns | Deputy head | SIS restricted area and locked cabinet | Confidential | 3 | 3 | 2 | High | A.5.12, A.5.34 | In use |
| IN-003 | Marks and assessment results | Academic records | Coursework and exam marks | Deputy head | SIS | Internal | 2 | 3 | 2 | High | A.8.3, A.8.15 | In use |
| IN-004 | Exam papers before release | Exam materials | Confidential papers in transit and storage | Exams officer | Exam store | Confidential | 3 | 3 | 3 | High | A.7.2, A.7.6 | In use |
| IN-005 | Exam entries and candidate data | Exam records | Entries, candidate numbers, access arrangements | Exams officer | Exam board portal; exam office files | Confidential | 3 | 3 | 3 | High | A.5.14, A.8.13 | In use |
| IN-006 | Released results history | Records | Past results for each learner | Exams officer | Exam office files; archive | Confidential | 3 | 3 | 2 | High | A.5.33 | In use |
| IN-007 | Staff HR files | Personal data | Contracts, checks, appraisals | Headteacher | HR office cabinet and drive | Confidential | 3 | 3 | 1 | High | A.6.1, A.5.34 | In use |
| IN-008 | Payroll data | Personal and financial data | Salaries and bank details | Bursar | Payroll service | Confidential | 3 | 3 | 2 | High | A.5.19, A.5.34 | In use |
| IN-009 | Fee and payment records | Financial data | Invoices, receipts, balances | Bursar | Finance system | Confidential | 2 | 3 | 2 | High | A.5.3, A.5.33 | In use |
| IN-010 | Parent contact details | Personal data | Phone numbers, emails, addresses | Office | SIS; SMS service | Confidential | 3 | 2 | 2 | High | A.5.34 | In use |
| IN-011 | Attendance registers | Records | Daily attendance | Deputy head | SIS; paper fallback | Internal | 2 | 3 | 3 | High | A.5.33 | In use |
| IN-012 | Board minutes and strategy | Business records | Governance decisions | Headteacher | Restricted drive | Confidential | 3 | 2 | 1 | High | A.5.12 | In use |
| IN-013 | Teaching resources | Intellectual property | Lesson plans, schemes of work | Heads of department | Shared drive; learning platform | Internal | 1 | 2 | 2 | Medium | A.5.32 | In use |
| IN-014 | CCTV footage | Personal data | Recorded video | Bursar | CCTV recorder | Confidential | 3 | 2 | 1 | High | A.7.4, A.5.34 | In use |
| IN-015 | ISMS records | Records | Risk register, audits, SoA, policies | Head of IT | SimpleRisk; ISMS folder | Internal | 2 | 3 | 2 | High | A.5.1, A.5.37 | In use |
| IN-016 | Photographs of learners | Personal data | School events and publicity | Office | Shared drive; website | Internal | 2 | 1 | 1 | Medium | A.5.34 | In use |

## Summary

*Asset summary*

| Sheet | Assets | Confidential | Internal | Public | High criticality |
| --- | --- | --- | --- | --- | --- |
| Hardware | 15 | 7 | 8 | 0 | 11 |
| Software and Services | 14 | 7 | 6 | 1 | 10 |
| Information Assets | 16 | 11 | 5 | 0 | 14 |
| Total | 45 | 25 | 19 | 1 | 35 |
