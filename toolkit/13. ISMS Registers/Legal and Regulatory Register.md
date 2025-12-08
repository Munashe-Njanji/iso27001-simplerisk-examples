# Legal and Regulatory Register

*Example Academy · ISO/IEC 27001:2022 ISMS toolkit · illustrative data for a fictional school.*

Excel version, with formulas, drop-down lists and summary sheets: [Legal and Regulatory Register.xlsx](Legal%20and%20Regulatory%20Register.xlsx). Values below are the workbook's calculated results.

## How to use

- **Purpose:** Lists the laws, regulations, exam board rules and contracts that set information security requirements, with owners and the controls that meet them (clause 4.2, A.5.31).
- **How to fill in:** Record each requirement, who owns it, the related controls and the compliance status. Next review calculates itself.
- **Caution:** Entries summarise requirements in plain language for a fictional school. Laws were checked against ZimLII, POTRAZ and published commentary on 19 December 2026. Check current versions of each law and rule, and take legal advice, before relying on them.
- **Example data:** Illustrative for a school in Zimbabwe. Bills that are not yet law are marked Watching.

## Register

| Status as at | 2026-12-19 |
| --- | --- |

| Ref | Source | Type | Key requirements (summary) | Applies to | Owner | Related controls | Compliance status | Last reviewed | Next review | Review status | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LR-01 | Constitution of Zimbabwe, section 57 (right to privacy) | Constitution | Everyone has a right to privacy, including the privacy of their communications. The data protection law builds on this right | All personal data and communications | Headteacher | A.5.34, A.5.31 | Compliant | 2026-12-19 | 2027-12-19 | Current | Privacy policy; privacy notices |
| LR-02 | Cyber and Data Protection Act [Chapter 12:07] (Act 5 of 2021, in force 11 March 2022) | Law | Appropriate technical and organisational security, and written contracts with processors (s 18); tell POTRAZ of a security breach within 24 hours (s 19); written consent for sensitive data such as health records (ss 11 to 12); a parent or guardian consents for a child (ss 10, 26); transfers abroad only with adequate protection (ss 28 to 29); rights to access, correct, object and delete (ss 14, 25). POTRAZ is the Data Protection Authority | Learner, parent and staff personal data | Data protection officer | A.5.34, A.5.14, A.5.19, A.5.24, A.5.26, A.8.24 | Partly compliant | 2026-12-19 | 2027-12-19 | Current | Record of processing; privacy notices; consent forms; breach procedure |
| LR-03 | Cyber and Data Protection (Licensing of Data Controllers and Appointment of Data Protection Officers) Regulations, 2024 (SI 155 of 2024, gazetted 13 September 2024) | Regulation | Hold a data controller licence, valid for 12 months, with renewal applied for at least 3 months before expiry (ss 3 to 5). About 600 learners, their parents, 60 staff and past records put the school in Tier 2 (1,001 to 100,000 data subjects): USD 30 application fee and USD 300 a year. Appoint a certified data protection officer and notify POTRAZ on Form DP2, with changes within 14 days (ss 12 to 13). Report a personal data breach to POTRAZ within 24 hours on Form DP3, tell affected people within 72 hours where the risk is high, send an investigation report within 21 days and keep a breach record (s 17) | School as data controller | Data protection officer | A.5.2, A.5.31, A.5.34, A.5.24, A.5.26, A.6.3 | Partly compliant | 2026-12-19 | 2027-12-19 | Current | Licence certificate; Form DP2 copy; DPO certificate; Incident Log |
| LR-04 | POTRAZ guidelines and inspection programme | Regulator guidance | POTRAZ has issued guidelines on licensing, consent and transfers abroad, and announced inspections of non-exempt data controllers from 1 September 2026. Keep the licence, DPO appointment, processing records and security evidence ready to show | School as data controller | Data protection officer | A.5.31, A.5.35, A.5.36 | Partly compliant | 2026-12-19 | 2027-12-19 | Current | Inspection readiness pack |
| LR-05 | Criminal Law (Codification and Reform) Act [Chapter 9:23], ss 163 to 166 (computer crimes inserted by the Cyber and Data Protection Act) | Law | Hacking, unlawful acquisition of or interference with data, cyber-bullying and harassment, sharing intimate images without consent, identity offences, child sexual abuse material and exposing children to pornography are crimes. Shapes acceptable use rules, web filtering, evidence handling and reporting to the police | Staff and learner use of school IT | Headteacher | A.5.10, A.5.26, A.5.28, A.6.4, A.8.23 | Compliant | 2026-12-19 | 2027-12-19 | Current | Acceptable use policy; filtering logs; Incident Log |
| LR-06 | Education Act [Chapter 25:04], as amended by the Education Amendment Act, 2019 (Act 15 of 2019, in force 6 March 2020) | Law | A non-government school must be registered (s 15). Keep the accounts and records the Secretary requires (s 23) and the registers set by regulations (s 69); officials may inspect them (s 66). No discrimination in admission (s 4); the child's best interests come first in discipline (s 68A) | Registers, learner records | Deputy head | A.5.33, A.5.31, A.5.12 | Compliant | 2026-12-19 | 2027-12-19 | Current | Registration certificate; records index; submitted returns |
| LR-07 | Zimbabwe School Examinations Council Act [Chapter 25:18], and exam board instructions (ZIMSEC; Cambridge where the school is a centre) | Law and exam board rules | Secure storage of papers; access to the secure store; invigilation; handling of scripts; reporting malpractice and security breaches. The ZIMSEC Act is being amended, so check the current text each year | Exam materials, entries and results | Exams officer | A.7.2, A.7.6, A.5.14, A.6.6 | Compliant | 2026-10-15 | 2027-10-15 | Current | Secure store log; inspection report |
| LR-08 | Labour Act [Chapter 28:01] | Law | Employment records; fair disciplinary procedures | Staff files, disciplinary process | Headteacher | A.6.2, A.6.4, A.5.33 | Compliant | 2026-02-01 | 2027-02-01 | Due soon | HR policy; contracts |
| LR-09 | Copyright and Neighbouring Rights Act [Chapter 26:05], and software licences | Law and contract | Use software and teaching materials within copyright and licence terms | Software, teaching resources | Head of IT | A.5.32, A.8.19 | Partly compliant | 2026-06-20 | 2027-06-20 | Current | Licence register |
| LR-10 | Freedom of Information Act [Chapter 10:33] (Act 1 of 2020) | Law | Sets out how public bodies answer requests for information. Take legal advice on whether any duty reaches a private school, and log any request received | Requests for information | Headteacher | A.5.31, A.5.33 | Under review | 2026-12-19 | 2027-12-19 | Current | Legal advice note |
| LR-11 | Supplier contracts (SIS, email, payroll, backup) | Contract | Confidentiality; breach notice fast enough for the 24-hour POTRAZ deadline; data return at exit; acceptable use of the service | Supplier-held data | Bursar | A.5.19, A.5.20, A.5.22 | Partly compliant | 2026-04-15 | 2027-04-15 | Current | Supplier Register |
| LR-12 | Insurance policy conditions | Contract | Reasonable security measures such as backups and anti-malware as a condition of cyber cover | School IT | Bursar | A.8.7, A.8.13 | Compliant | 2026-01-31 | 2027-01-31 | Due soon | Policy schedule; backup test records |
| LR-13 | Payment card and bank requirements | Contract | Protect bank access credentials; dual approval for payments | Fee collection, payments | Bursar | A.5.3, A.8.5 | Compliant | 2026-05-05 | 2027-05-05 | Current | Bank mandate |
| LR-14 | ISO/IEC 27001:2022 (if certification is sought) | Standard | Clauses 4 to 10 and the Statement of Applicability | Whole ISMS | Head of IT | All | In progress | 2026-12-01 | 2027-12-01 | Current | This repository |
| LR-15 | Electronic Transactions and Electronic Commerce Bill | Bill (not yet law) | Cabinet approved the bill's principles in September 2021. Would set rules for electronic records, signatures and online transactions. Watch for it becoming law | Online fee payments, e-signatures | Bursar | A.5.31 | Watching | 2026-12-19 | 2027-12-19 | Current | Watch note |
| LR-16 | Postal and Telecommunications Amendment Bill, 2025 | Bill (not yet law) | Pending. Includes a proposed section 93L on surveillance of communications. Watch for effects on the school's internet and email providers | Internet and email services | Head of IT | A.5.31, A.5.19 | Watching | 2026-12-19 | 2027-12-19 | Current | Watch note |

## Sources

*Where each entry was checked (19 December 2026)*

| Refs | Source checked | Link |
| --- | --- | --- |
| LR-01, LR-16 | allAfrica, July 2026, on reform of the digital sector (section 57 and the 2025 bill) | https://allafrica.com/stories/202607020053.html |
| LR-02, LR-05 | Cyber and Data Protection Act, 2021 on ZimLII | https://zimlii.org/akn/zw/act/2021/5/eng@2022-03-11 |
| LR-03 | SI 155 of 2024, as published by POTRAZ | https://www.potraz.gov.zw/wp-content/uploads/2025/02/sI-155-of-2024-Cyber-and-Data-Protection-Normal_240913_1250178.pdf |
| LR-04 | Interview on data protection compliance, allAfrica, 31 August 2026 | https://allafrica.com/stories/202608310170.html |
| LR-04 | Veritas Bill Watch on the Act and POTRAZ guidelines | https://www.veritaszim.net/node/8054 |
| LR-06 | Education Act on ZimLII (version of 6 March 2020) | https://zimlii.org/akn/zw/act/1987/5/eng@2020-03-06 |
| LR-07 | ZIMSEC Act [Chapter 25:18] on ZimLII | https://old.zimlii.org/zw/legislation/act/1994/17 |
| LR-08 | Labour Act [Chapter 28:01] on FAOLEX | https://faolex.fao.org/fr/documents/LEX-FAOC221727/labour-act-chapter-28-01-zwe-1985 |
| LR-09 | Copyright and Neighbouring Rights Act on ZimLII | https://www.zimlii.org/akn/zw/act/2000/11 |
| LR-10 | Freedom of Information Act, 2020 on ZimLII | https://zimlii.org/akn/zw/act/2020/1/eng@2020-07-01 |
| LR-15 | The Herald, 21 September 2021, on Cabinet approving the bill's principles | https://www.heraldonline.co.zw/online-business-bill-approved/ |

## Summary

*Legal register summary*

| Indicator | Value |
| --- | --- |
| Requirements | 16 |
| Compliant | 7 |
| Partly compliant | 5 |
| Not compliant | 0 |
| Under review or in progress | 2 |
| Bills being watched | 2 |
| Reviews due soon or overdue | 2 |
