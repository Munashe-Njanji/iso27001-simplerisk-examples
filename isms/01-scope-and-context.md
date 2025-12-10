# ISMS scope and context

*Example Academy · ISO/IEC 27001:2022 clauses 4.1 to 4.4 · [back to ISMS index](README.md)*

The information security management system (ISMS) covers all information Example Academy uses to teach, assess, run exams and manage the school, in every format and wherever it is held.

## Internal and external issues (4.1)

These issues shape what the ISMS must achieve. They are reviewed at each management review.

| Issue | Type | Effect on information security |
| --- | --- | --- |
| Small IT team of one or two people | Internal | Controls must be simple, automated where possible, and not depend on one person |
| Exam centre duties to the exam board | External | Exam materials and candidate data need strict confidentiality and evidence of control |
| Data protection law (in Zimbabwe, the Cyber and Data Protection Act [Chapter 12:07] and SI 155 of 2024) | External | Learner, parent and staff personal data must be protected and handled lawfully; the school needs a data controller licence and a certified data protection officer |
| Frequent power cuts and internet outages | External | Continuity and backup power controls are essential |
| Heavy reliance on cloud services | Internal | Supplier and cloud controls carry much of the risk |
| Limited budget | Internal | Free and built-in tools are preferred; spending is prioritised by risk |
| Learners and visitors on site daily | Internal | Physical, network and acceptable use controls must separate them from staff systems |

## Interested parties (4.2)

| Party | What they need from the school's information security | How the ISMS meets it |
| --- | --- | --- |
| Learners | Their records are accurate, private and available | Access control, privacy, backup |
| Parents and guardians | Their children's data is protected; communications are genuine | Privacy, email security, awareness |
| Staff | Clear rules and working systems | Policies, training, roles |
| Board and owners | Risk is managed; the school's reputation is protected | Management review, risk register |
| Exam boards | Secure handling of papers, entries and results | Exam-related controls, secure areas, transfer rules |
| Data protection regulator (POTRAZ) | Lawful processing, a current licence, and breach notice within 24 hours | Privacy controls, incident response, Legal and Regulatory Register |
| Education ministry | Accurate returns and compliance with education rules | Records, legal register |
| Suppliers | Clear requirements and cooperation | Supplier agreements and reviews |

Requirements from these parties that the ISMS addresses are recorded in the legal and contractual register (see [A.5.31](../controls/A.5.31-legal-and-regulatory-requirements.md)).

## Scope statement (4.3)

> The ISMS of Example Academy covers the management and protection of information used for teaching, assessment, examination administration, finance, human resources and school administration, at the main campus, on school-managed devices, and in the cloud services the school uses.

| In scope | Out of scope |
| --- | --- |
| Main campus buildings, server room and exam store | Learners' and parents' personal devices, except when connected to school networks |
| School-owned laptops, PCs, tablets and network equipment | Systems run by the exam board itself |
| Cloud email, storage, the student information system, finance and payroll services | Third parties' internal systems, which are covered through supplier controls |
| Staff, contractors, invigilators and volunteers | |
| In-house apps and the school website | |

## The ISMS and its processes (4.4)

The ISMS runs as a yearly cycle:

1. **Plan:** confirm scope and context, assess risks, set objectives (this folder, documents 01 to 05).
2. **Do:** run the controls and their tests in SimpleRisk ([controls](../controls/), [audit calendar](../docs/audit-calendar.md)).
3. **Check:** measure, audit and review (documents 05, 07 and 08).
4. **Act:** correct problems and improve (document 09).
