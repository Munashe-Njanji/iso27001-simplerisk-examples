# ISO/IEC 27001:2022 controls in SimpleRisk Core: 93 worked examples

93 Annex A controls, each traced from the standard to dated, owner-signed evidence, the way SimpleRisk Core models it: framework, control, linked risk, mitigation plan, compliance test and review cadence.

The examples are written for a small private secondary school, but the pattern fits any small organisation.

## The scenario

Every example uses the same fictional school, **Example Academy**: about 600 learners and an IT team of one or two people. Names, figures and the current state described in each file are illustrative, not drawn from a real school.

Roles used throughout: headteacher, deputy head, Head of IT, bursar, exams officer, and a data protection lead.

## How SimpleRisk Core links the records

```mermaid
flowchart LR
    F["Framework<br/>ISO/IEC 27001:2022"] -->|holds| C["Control"]
    C -->|tested by| T["Compliance test"]
    T -->|run as| A["Audit result<br/>Pass / Fail + evidence"]
    C -->|Control Number on the risk| R["Risk"]
    R -->|Mitigation tab| M["Mitigation plan"]
    M -.->|attaches the control| C
    A -->|a failed audit links back| R
```

The control sits in the middle: the risk names it, the mitigation attaches it, and the test is defined under it. That is why a failed test can show up against the risk straight away.

## The examples

All 93 Annex A controls, grouped by the standard's four themes. Controls 8.4 and 8.25 to 8.33 assume the school builds small apps of its own; leave them out if it does not.

### Organisational controls (37)

| Control | Title | Linked risk | Likelihood × impact | Test every |
| --- | --- | --- | --- | --- |
| [A.5.1](controls/A.5.1-information-security-policies.md) | Policies for information security | Staff do not know the security rules they are expected to follow | High × Medium | 365 days |
| [A.5.2](controls/A.5.2-roles-and-responsibilities.md) | Information security roles and responsibilities | Security tasks are missed because nobody owns them | Medium × Medium | 365 days |
| [A.5.3](controls/A.5.3-segregation-of-duties.md) | Segregation of duties | One person can make and hide an error or fraud | Medium × High | 90 days |
| [A.5.4](controls/A.5.4-management-responsibilities.md) | Management responsibilities | Security is treated as an IT matter, not a school priority | Medium × Medium | 90 days |
| [A.5.5](controls/A.5.5-contact-with-authorities.md) | Contact with authorities | The school cannot reach the right authority quickly in an incident | Medium × Medium | 90 days |
| [A.5.6](controls/A.5.6-special-interest-groups.md) | Contact with special interest groups | The school misses warnings and good practice from peers | Medium × Low | 365 days |
| [A.5.7](controls/A.5.7-threat-intelligence.md) | Threat intelligence | The school is caught by a threat that was publicly warned about | Medium × Medium | 30 days |
| [A.5.8](controls/A.5.8-security-in-project-management.md) | Information security in project management | New systems go live with security gaps | Medium × Medium | 365 days |
| [A.5.9](controls/A.5.9-inventory-of-assets.md) | Inventory of information and other associated assets | Lost or untracked devices and data go unnoticed | High × Medium | 90 days |
| [A.5.10](controls/A.5.10-acceptable-use.md) | Acceptable use of information and other associated assets | School devices and networks are misused | High × Medium | 90 days |
| [A.5.11](controls/A.5.11-return-of-assets.md) | Return of assets | School assets and data leave with departing staff | Medium × Medium | 90 days |
| [A.5.12](controls/A.5.12-classification-of-information.md) | Classification of information | Confidential information is handled like everyday information | Medium × High | 90 days |
| [A.5.13](controls/A.5.13-labelling-of-information.md) | Labelling of information | Confidential information is not recognised as such | Medium × Medium | 90 days |
| [A.5.14](controls/A.5.14-information-transfer.md) | Information transfer | Confidential information is sent to the wrong person or intercepted | Medium × High | 90 days |
| [A.5.15](controls/A.5.15-access-control.md) | Access control | Staff keep or gain access to data they should not see | High × High | 90 days |
| [A.5.16](controls/A.5.16-identity-management.md) | Identity management | Accounts cannot be traced to a person | Medium × Medium | 90 days |
| [A.5.17](controls/A.5.17-authentication-information.md) | Authentication information | Passwords are guessed or leaked through poor handling | High × High | 90 days |
| [A.5.18](controls/A.5.18-access-rights.md) | Access rights | Access is granted without approval or never removed | High × High | 90 days |
| [A.5.19](controls/A.5.19-supplier-relationships.md) | Information security in supplier relationships | A supplier mishandles or loses school data | Medium × High | 365 days |
| [A.5.20](controls/A.5.20-supplier-agreements.md) | Addressing information security within supplier agreements | Supplier contracts give the school no security protection | Medium × High | 365 days |
| [A.5.21](controls/A.5.21-ict-supply-chain.md) | Managing information security in the ICT supply chain | Compromised or unsupported equipment enters the school | Low × Medium | 365 days |
| [A.5.22](controls/A.5.22-supplier-service-monitoring.md) | Monitoring, review and change management of supplier services | Supplier changes or failures go unnoticed | Medium × Medium | 365 days |
| [A.5.23](controls/A.5.23-cloud-services.md) | Information security for use of cloud services | Learner data ends up in unapproved or poorly set-up cloud apps | High × High | 90 days |
| [A.5.24](controls/A.5.24-incident-management-planning.md) | Information security incident management planning and preparation | Incidents are handled late or badly because nobody owns the response | Medium × High | 365 days |
| [A.5.25](controls/A.5.25-assessment-of-events.md) | Assessment and decision on information security events | Serious events are missed or minor ones overwhelm staff | Medium × Medium | 90 days |
| [A.5.26](controls/A.5.26-response-to-incidents.md) | Response to information security incidents | Incidents are not contained or reported on time | Medium × High | 90 days |
| [A.5.27](controls/A.5.27-learning-from-incidents.md) | Learning from information security incidents | The same incidents keep happening | Medium × Medium | 90 days |
| [A.5.28](controls/A.5.28-collection-of-evidence.md) | Collection of evidence | Evidence is lost or unusable after an incident | Low × Medium | 365 days |
| [A.5.29](controls/A.5.29-security-during-disruption.md) | Information security during disruption | Security is dropped during disruptions | Medium × High | 365 days |
| [A.5.30](controls/A.5.30-ict-readiness-for-continuity.md) | ICT readiness for business continuity | A power or internet outage stops critical school services | High × High | 365 days |
| [A.5.31](controls/A.5.31-legal-and-regulatory-requirements.md) | Legal, statutory, regulatory and contractual requirements | The school breaks a rule it did not know applied | Medium × High | 365 days |
| [A.5.32](controls/A.5.32-intellectual-property-rights.md) | Intellectual property rights | The school uses unlicensed software or materials | Medium × Medium | 365 days |
| [A.5.33](controls/A.5.33-protection-of-records.md) | Protection of records | Important records are lost, altered or destroyed | Medium × High | 365 days |
| [A.5.34](controls/A.5.34-privacy-and-protection-of-pii.md) | Privacy and protection of PII | Learner or staff personal data is exposed or misused | Medium × Very High | 90 days |
| [A.5.35](controls/A.5.35-independent-review.md) | Independent review of information security | Weaknesses go unnoticed because no one checks independently | Medium × Medium | 365 days |
| [A.5.36](controls/A.5.36-compliance-with-policies.md) | Compliance with policies, rules and standards for information security | Security rules are ignored in day-to-day work | High × Medium | 90 days |
| [A.5.37](controls/A.5.37-documented-operating-procedures.md) | Documented operating procedures | Critical tasks fail when the usual person is away | High × Medium | 90 days |

### People controls (8)

| Control | Title | Linked risk | Likelihood × impact | Test every |
| --- | --- | --- | --- | --- |
| [A.6.1](controls/A.6.1-screening.md) | Screening | Unsuitable people are given access to learners, exams or finance | Low × Very High | 90 days |
| [A.6.2](controls/A.6.2-terms-of-employment.md) | Terms and conditions of employment | Security duties cannot be enforced with staff | Medium × Medium | 365 days |
| [A.6.3](controls/A.6.3-security-awareness-training.md) | Information security awareness, education and training | Staff fall for phishing or mishandle data through lack of awareness | High × High | 90 days |
| [A.6.4](controls/A.6.4-disciplinary-process.md) | Disciplinary process | Serious breaches have no consequences | Low × Medium | 365 days |
| [A.6.5](controls/A.6.5-responsibilities-after-termination.md) | Responsibilities after termination or change of employment | Former staff disclose confidential school information | Low × Medium | 90 days |
| [A.6.6](controls/A.6.6-confidentiality-agreements.md) | Confidentiality or non-disclosure agreements | Temporary helpers disclose exam or learner information | Medium × High | 90 days |
| [A.6.7](controls/A.6.7-remote-working.md) | Remote working | Learner data is exposed when staff work from home | High × Medium | 90 days |
| [A.6.8](controls/A.6.8-event-reporting.md) | Information security event reporting | Problems are noticed but not reported | High × Medium | 90 days |

### Physical controls (14)

| Control | Title | Linked risk | Likelihood × impact | Test every |
| --- | --- | --- | --- | --- |
| [A.7.1](controls/A.7.1-physical-security-perimeters.md) | Physical security perimeters | Intruders enter the site or secure areas | Medium × High | 90 days |
| [A.7.2](controls/A.7.2-physical-entry.md) | Physical entry | Unauthorised people enter the server room or exam store | Medium × Very High | 90 days |
| [A.7.3](controls/A.7.3-securing-offices-and-rooms.md) | Securing offices, rooms and facilities | Unattended offices are entered by unauthorised people | Medium × Medium | 90 days |
| [A.7.4](controls/A.7.4-physical-security-monitoring.md) | Physical security monitoring | Unauthorised entry is not detected | Medium × High | 30 days |
| [A.7.5](controls/A.7.5-physical-and-environmental-threats.md) | Protecting against physical and environmental threats | Fire, water, heat or lightning damages critical IT | Medium × High | 90 days |
| [A.7.6](controls/A.7.6-working-in-secure-areas.md) | Working in secure areas | Misconduct in secure areas goes unnoticed | Low × Very High | 90 days |
| [A.7.7](controls/A.7.7-clear-desk-and-clear-screen.md) | Clear desk and clear screen | Confidential papers or unlocked screens are seen by learners or visitors | High × High | 30 days |
| [A.7.8](controls/A.7.8-equipment-siting-and-protection.md) | Equipment siting and protection | Sensitive screens or printouts are seen, or equipment stolen | Medium × Medium | 90 days |
| [A.7.9](controls/A.7.9-security-of-assets-off-premises.md) | Security of assets off-premises | School equipment or papers are lost or stolen off site | Medium × Medium | 90 days |
| [A.7.10](controls/A.7.10-storage-media.md) | Storage media | Data on lost or reused USB drives is exposed | High × Medium | 90 days |
| [A.7.11](controls/A.7.11-supporting-utilities.md) | Supporting utilities | Power cuts stop or damage critical IT | High × High | 30 days |
| [A.7.12](controls/A.7.12-cabling-security.md) | Cabling security | Cables are damaged or tapped | Medium × Medium | 365 days |
| [A.7.13](controls/A.7.13-equipment-maintenance.md) | Equipment maintenance | Poorly maintained equipment fails or leaks data during repair | Medium × Medium | 90 days |
| [A.7.14](controls/A.7.14-secure-disposal-or-reuse.md) | Secure disposal or re-use of equipment | Old school devices leave with data still on them | Medium × High | 90 days |

### Technological controls (34)

| Control | Title | Linked risk | Likelihood × impact | Test every |
| --- | --- | --- | --- | --- |
| [A.8.1](controls/A.8.1-user-endpoint-devices.md) | User endpoint devices | Lost or stolen staff devices expose school data | Medium × High | 90 days |
| [A.8.2](controls/A.8.2-privileged-access-rights.md) | Privileged access rights | Admin accounts are misused or taken over | Medium × Very High | 90 days |
| [A.8.3](controls/A.8.3-information-access-restriction.md) | Information access restriction | Users can see or change data beyond their role | High × High | 90 days |
| [A.8.4](controls/A.8.4-access-to-source-code.md) | Access to source code | School app code or secrets are exposed or altered | Medium × Medium | 90 days |
| [A.8.5](controls/A.8.5-secure-authentication.md) | Secure authentication | Staff accounts are taken over through stolen or guessed passwords | High × High | 90 days |
| [A.8.6](controls/A.8.6-capacity-management.md) | Capacity management | Systems fail because a limit is reached | Medium × Medium | 90 days |
| [A.8.7](controls/A.8.7-protection-against-malware.md) | Protection against malware | Malware or ransomware spreads across school computers | High × High | 30 days |
| [A.8.8](controls/A.8.8-technical-vulnerabilities.md) | Management of technical vulnerabilities | Attackers exploit unpatched school systems | High × High | 30 days |
| [A.8.9](controls/A.8.9-configuration-management.md) | Configuration management | Insecure or drifting settings leave systems exposed | High × Medium | 90 days |
| [A.8.10](controls/A.8.10-information-deletion.md) | Information deletion | Old personal data is kept and exposed | High × Medium | 365 days |
| [A.8.11](controls/A.8.11-data-masking.md) | Data masking | Personal data is shared when it is not needed | Medium × Medium | 90 days |
| [A.8.12](controls/A.8.12-data-leakage-prevention.md) | Data leakage prevention | Sensitive data leaves the school by mistake | High × High | 30 days |
| [A.8.13](controls/A.8.13-information-backup.md) | Information backup | Critical school data cannot be restored after loss | Medium × Very High | 90 days |
| [A.8.14](controls/A.8.14-redundancy.md) | Redundancy of information processing facilities | A single device failure takes down school IT | Medium × High | 365 days |
| [A.8.15](controls/A.8.15-logging.md) | Logging | Misuse goes unnoticed and cannot be investigated | Medium × High | 30 days |
| [A.8.16](controls/A.8.16-monitoring-activities.md) | Monitoring activities | Attacks in progress are not noticed | Medium × High | 30 days |
| [A.8.17](controls/A.8.17-clock-synchronization.md) | Clock synchronization | Wrong clocks make logs and evidence unreliable | Medium × Low | 90 days |
| [A.8.18](controls/A.8.18-privileged-utility-programs.md) | Use of privileged utility programs | Utilities are used to bypass school controls | Medium × Medium | 90 days |
| [A.8.19](controls/A.8.19-installation-of-software.md) | Installation of software on operational systems | Unapproved software brings malware or instability | High × Medium | 90 days |
| [A.8.20](controls/A.8.20-networks-security.md) | Networks security | Learner or guest devices reach staff and office systems | High × High | 90 days |
| [A.8.21](controls/A.8.21-security-of-network-services.md) | Security of network services | Network services are insecure or unreliable | Medium × Medium | 365 days |
| [A.8.22](controls/A.8.22-segregation-of-networks.md) | Segregation of networks | A compromised device reaches critical systems | Medium × High | 365 days |
| [A.8.23](controls/A.8.23-web-filtering.md) | Web filtering | Learners reach harmful sites or users reach malicious sites | High × High | 30 days |
| [A.8.24](controls/A.8.24-use-of-cryptography.md) | Use of cryptography | Unencrypted data is read after loss or interception | Medium × High | 90 days |
| [A.8.25](controls/A.8.25-secure-development-life-cycle.md) | Secure development life cycle | School-built apps are released with security flaws | Medium × High | 365 days |
| [A.8.26](controls/A.8.26-application-security-requirements.md) | Application security requirements | Apps are chosen or built without the security the school needs | Medium × Medium | 365 days |
| [A.8.27](controls/A.8.27-secure-architecture.md) | Secure system architecture and engineering principles | Systems are designed in ways that are hard to secure | Low × Medium | 365 days |
| [A.8.28](controls/A.8.28-secure-coding.md) | Secure coding | Coding flaws expose school app data | Medium × High | 90 days |
| [A.8.29](controls/A.8.29-security-testing.md) | Security testing in development and acceptance | Security flaws are released untested | Medium × High | 90 days |
| [A.8.30](controls/A.8.30-outsourced-development.md) | Outsourced development | Contracted systems are insecure or the school loses control of them | Medium × Medium | 365 days |
| [A.8.31](controls/A.8.31-separation-of-environments.md) | Separation of development, test and production environments | Testing or development changes damage live data | Medium × High | 90 days |
| [A.8.32](controls/A.8.32-change-management.md) | Change management | A poorly planned change causes an outage at a critical time | Medium × High | 90 days |
| [A.8.33](controls/A.8.33-test-information.md) | Test information | Real learner data is exposed through testing | Medium × Medium | 90 days |
| [A.8.34](controls/A.8.34-protection-during-audit-testing.md) | Protection of information systems during audit testing | Audit activity disrupts systems or leaves access behind | Low × Medium | 365 days |

## ISMS documents (clauses 4 to 10)

The [isms folder](isms/README.md) holds the management system documents that ISO/IEC 27001 certification is based on: scope and context, policy and roles, risk method, risk treatment plan, objectives and metrics, support, internal audit, management review and corrective action.

## ISMS toolkit (Word and Excel)

The [toolkit folder](toolkit/) holds ready-to-adapt Word and Excel files for running the ISMS at Example Academy. The workbooks use live formulas, drop-down lists and summary sheets. Related standards (ISO/IEC 27002, 27005, 27701, ISO 22301, ISO 19011) are referenced where they apply.

| Folder | Read on GitHub | Word or Excel file |
| --- | --- | --- |
| 1. Gap Assessment Plan | [Gap Assessment Plan](toolkit/1.%20Gap%20Assessment%20Plan/Gap%20Assessment%20Plan.md)<br>[Guidance on Gap Assessment](toolkit/1.%20Gap%20Assessment%20Plan/Guidance%20on%20Gap%20Assessment.md) | [Gap Assessment Plan.xlsx](toolkit/1.%20Gap%20Assessment%20Plan/Gap%20Assessment%20Plan.xlsx)<br>[Guidance on Gap Assessment.docx](toolkit/1.%20Gap%20Assessment%20Plan/Guidance%20on%20Gap%20Assessment.docx) |
| 2. SOA | [Statement of Applicability with Implementation Status (SOA)](toolkit/2.%20SOA/Statement%20of%20Applicability%20with%20Implementation%20Status%20%28SOA%29.md) | [Statement of Applicability with Implementation Status (SOA).xlsx](toolkit/2.%20SOA/Statement%20of%20Applicability%20with%20Implementation%20Status%20%28SOA%29.xlsx) |
| 3. Risk Register | [Risk Register](toolkit/3.%20Risk%20Register/Risk%20Register.md)<br>[Guidance for Completing Risk Register](toolkit/3.%20Risk%20Register/Guidance%20for%20Completing%20Risk%20Register.md) | [Risk Register.xlsx](toolkit/3.%20Risk%20Register/Risk%20Register.xlsx)<br>[Guidance for Completing Risk Register.docx](toolkit/3.%20Risk%20Register/Guidance%20for%20Completing%20Risk%20Register.docx) |
| 4. Scope and Context Definition | [Scope](toolkit/4.%20Scope%20and%20Context%20Definition/Scope.md) | [Scope.docx](toolkit/4.%20Scope%20and%20Context%20Definition/Scope.docx) |
| 5. Asset Inventory | [Asset Inventory](toolkit/5.%20Asset%20Inventory/Asset%20Inventory.md) | [Asset Inventory.xlsx](toolkit/5.%20Asset%20Inventory/Asset%20Inventory.xlsx) |
| 6. Business Continuity and Disaster Recovery Plan | [Business Continuity Plan](toolkit/6.%20Business%20Continuity%20and%20Disaster%20Recovery%20Plan/Business%20Continuity%20Plan.md)<br>[Disaster Recovery Plan](toolkit/6.%20Business%20Continuity%20and%20Disaster%20Recovery%20Plan/Disaster%20Recovery%20Plan.md) | [Business Continuity Plan.docx](toolkit/6.%20Business%20Continuity%20and%20Disaster%20Recovery%20Plan/Business%20Continuity%20Plan.docx)<br>[Disaster Recovery Plan.docx](toolkit/6.%20Business%20Continuity%20and%20Disaster%20Recovery%20Plan/Disaster%20Recovery%20Plan.docx) |
| 7. Information Security Policy and Procedures | [Information Security Policy and Procedures](toolkit/7.%20Information%20Security%20Policy%20and%20Procedures/Information%20Security%20Policy%20and%20Procedures.md) | [Information Security Policy and Procedures.docx](toolkit/7.%20Information%20Security%20Policy%20and%20Procedures/Information%20Security%20Policy%20and%20Procedures.docx) |
| 8. Awareness and Training Plan | [Awareness and Training Plan](toolkit/8.%20Awareness%20and%20Training%20Plan/Awareness%20and%20Training%20Plan.md) | [Awareness and Training Plan.docx](toolkit/8.%20Awareness%20and%20Training%20Plan/Awareness%20and%20Training%20Plan.docx) |
| 9. Management Review Meeting | [Management Review Meeting](toolkit/9.%20Management%20Review%20Meeting/Management%20Review%20Meeting.md)<br>[Performance Measurement and Findings](toolkit/9.%20Management%20Review%20Meeting/Performance%20Measurement%20and%20Findings.md) | [Management Review Meeting.docx](toolkit/9.%20Management%20Review%20Meeting/Management%20Review%20Meeting.docx)<br>[Performance Measurement and Findings.xlsx](toolkit/9.%20Management%20Review%20Meeting/Performance%20Measurement%20and%20Findings.xlsx) |
| 10. ISMS Checklists | [ISMS Implementation Checklist](toolkit/10.%20ISMS%20Checklists/ISMS%20Implementation%20Checklist.md)<br>[Information Risk Checklist](toolkit/10.%20ISMS%20Checklists/Information%20Risk%20Checklist.md)<br>[Mandatory ISMS Documentation Checklist](toolkit/10.%20ISMS%20Checklists/Mandatory%20ISMS%20Documentation%20Checklist.md) | [ISMS Implementation Checklist.docx](toolkit/10.%20ISMS%20Checklists/ISMS%20Implementation%20Checklist.docx)<br>[Information Risk Checklist.docx](toolkit/10.%20ISMS%20Checklists/Information%20Risk%20Checklist.docx)<br>[Mandatory ISMS Documentation Checklist.docx](toolkit/10.%20ISMS%20Checklists/Mandatory%20ISMS%20Documentation%20Checklist.docx) |
| 11. Internal Audit Plan | [Internal Audit Plan](toolkit/11.%20Internal%20Audit%20Plan/Internal%20Audit%20Plan.md)<br>[Internal Audit Checklist](toolkit/11.%20Internal%20Audit%20Plan/Internal%20Audit%20Checklist.md) | [Internal Audit Plan.docx](toolkit/11.%20Internal%20Audit%20Plan/Internal%20Audit%20Plan.docx)<br>[Internal Audit Checklist.xlsx](toolkit/11.%20Internal%20Audit%20Plan/Internal%20Audit%20Checklist.xlsx) |
| 12. Return on Investment (ROI) | [Return on Investment (ROI)](toolkit/12.%20Return%20on%20Investment%20%28ROI%29/Return%20on%20Investment%20%28ROI%29.md) | [Return on Investment (ROI).docx](toolkit/12.%20Return%20on%20Investment%20%28ROI%29/Return%20on%20Investment%20%28ROI%29.docx) |
| 13. ISMS Registers | [Incident Log](toolkit/13.%20ISMS%20Registers/Incident%20Log.md)<br>[Training Register](toolkit/13.%20ISMS%20Registers/Training%20Register.md)<br>[Supplier Register](toolkit/13.%20ISMS%20Registers/Supplier%20Register.md)<br>[Legal and Regulatory Register](toolkit/13.%20ISMS%20Registers/Legal%20and%20Regulatory%20Register.md) | [Incident Log.xlsx](toolkit/13.%20ISMS%20Registers/Incident%20Log.xlsx)<br>[Training Register.xlsx](toolkit/13.%20ISMS%20Registers/Training%20Register.xlsx)<br>[Supplier Register.xlsx](toolkit/13.%20ISMS%20Registers/Supplier%20Register.xlsx)<br>[Legal and Regulatory Register.xlsx](toolkit/13.%20ISMS%20Registers/Legal%20and%20Regulatory%20Register.xlsx) |

The Risk Register workbook holds the 93 control-linked risks plus 17 further school scenarios, 110 in all.

## Supporting documents

- [Statement of Applicability](docs/statement-of-applicability.md): every control with whether it applies and why.
- [Risk register](docs/risk-register.md): the linked risk from every example in one table.
- [Audit calendar](docs/audit-calendar.md): every compliance test grouped by how often it runs.
- [Framework crosswalk](docs/framework-crosswalk.md): every control mapped to NIST CSF 2.0 and CIS Controls v8, also as [CSV](data/framework-crosswalk.csv).

A flat summary of every example is in [`data/controls-summary.csv`](data/controls-summary.csv).

Each file follows the same layout: why this control, the control, the linked risk, the mitigation plan, the compliance test (steps, pass criteria, evidence) and the review cadence.

## Entering an example in SimpleRisk

Do it in this order, because the risk, mitigation and test all point back to the framework and control. Menu names follow SimpleRisk's own help pages and may differ slightly between versions.

1. **Set up dropdown values.** Under Configure → Add and Remove Values, add the Control Class, Phase, Family and Priority values and the risk Categories used here, if they are missing.
2. **Create the framework once.** Governance → Define Control Frameworks, press +, name it ISO/IEC 27001:2022 with a one-line Framework Description, and press Add.
3. **Create the control.** On the same page, Create Controls, and fill in the fields from the example's control table. Under Mapped Control Frameworks, use Add Mapping to link it to the ISO framework with its control number.
4. **Submit the risk.** Risk Management → Submit Risk, filling in the linked risk table, including Control Regulation and Control Number.
5. **Plan the mitigation.** Open the risk, go to its Mitigation tab, press Edit Mitigation, fill in the mitigation table, add the control in the Mitigation controls card, and save.
6. **Review the risk.** Risk Management → Perform Reviews, approve the risk, choose a Next Step, add a comment, and keep or override the proposed Next Review Date.
7. **Define the test.** Compliance → Define Tests, add a test under the control, and fill in the fields, Test Steps and Expected Results.
8. **Run the first audit.** Press Initiate Audit on the test. When done, open the audit, upload the evidence, choose Pass, Fail or Inconclusive as the Test Result, write a short Summary, and submit. If it fails, link the result to the risk.

## Notes and limits

- **Risk scores depend on your setup.** SimpleRisk turns Classic likelihood and impact into a score using the formula under Settings → Risk Configuration, so no numeric scores are given here.
- **Mitigation Percent reduces the impact side of the score.** SimpleRisk's guidance is that most plans sit between 20% and 80%; the values here are examples.
- **Dropdown values are examples.** Categories, cost ranges, classes and families depend on how your instance is configured.
- **Control descriptions are paraphrased.** Control numbers and titles follow ISO/IEC 27001:2022 Annex A; the wording of each requirement is a plain-language summary, not the standard's text. Get the standard from ISO or your national standards body for the authoritative wording.
- **Not affiliated.** This is an independent example set, not produced by or endorsed by ISO or SimpleRisk.

## Sources

SimpleRisk help pages used for menus and field names:

- [Managing frameworks and controls in SimpleRisk](https://support.simplerisk.com/kb/managing-frameworks-and-controls-in-simplerisk)
- [Submitting a risk](https://support.simplerisk.com/kb/01-02-submitting-a-risk)
- [Risk scoring methodologies](https://support.simplerisk.com/kb/01-03-risk-scoring-methodologies)
- [Mitigating a risk](https://support.simplerisk.com/kb/01-05-mitigating-a-risk)
- [How to perform a review in SimpleRisk](https://support.simplerisk.com/kb/how-to-perform-a-review-in-simplerisk)
- [Control tests and evidence collection](https://support.simplerisk.com/kb/02-07-control-tests-and-evidence-collection)

## Author

Munashe Njanji · Software • Systems • Information Security
