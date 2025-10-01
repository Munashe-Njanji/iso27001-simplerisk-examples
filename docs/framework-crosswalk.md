# Framework crosswalk: ISO/IEC 27001:2022, NIST CSF 2.0 and CIS Controls v8

*Example Academy · [back to README](../README.md)*

Each Annex A control is mapped to the NIST CSF 2.0 categories and CIS Controls v8 that cover the same ground, so one set of evidence can answer all three frameworks.

This is a high-level mapping at category and control level, written for this example set. It is not an official mapping. For subcategory-level detail, use the ISO/IEC 27001:2022 to CSF 2.0 informative reference in [NIST's informative references catalogue](https://www.nist.gov/cyberframework/csf-20-informative-references), and CIS's own published mapping for CIS Controls v8.

## Organisational controls

| ISO 27001 control | Title | NIST CSF 2.0 | CIS Controls v8 |
| --- | --- | --- | --- |
| [A.5.1](../controls/A.5.1-information-security-policies.md) | Policies for information security | GV.PO | No direct match |
| [A.5.2](../controls/A.5.2-roles-and-responsibilities.md) | Information security roles and responsibilities | GV.RR | No direct match |
| [A.5.3](../controls/A.5.3-segregation-of-duties.md) | Segregation of duties | PR.AA | CIS 6 |
| [A.5.4](../controls/A.5.4-management-responsibilities.md) | Management responsibilities | GV.RR, GV.OV | No direct match |
| [A.5.5](../controls/A.5.5-contact-with-authorities.md) | Contact with authorities | RS.CO | CIS 17 |
| [A.5.6](../controls/A.5.6-special-interest-groups.md) | Contact with special interest groups | ID.RA | No direct match |
| [A.5.7](../controls/A.5.7-threat-intelligence.md) | Threat intelligence | ID.RA | No direct match |
| [A.5.8](../controls/A.5.8-security-in-project-management.md) | Information security in project management | ID.RA | No direct match |
| [A.5.9](../controls/A.5.9-inventory-of-assets.md) | Inventory of information and other associated assets | ID.AM | CIS 1, CIS 2, CIS 3 |
| [A.5.10](../controls/A.5.10-acceptable-use.md) | Acceptable use of information and other associated assets | GV.PO, PR.DS | No direct match |
| [A.5.11](../controls/A.5.11-return-of-assets.md) | Return of assets | ID.AM, PR.AA | CIS 1 |
| [A.5.12](../controls/A.5.12-classification-of-information.md) | Classification of information | ID.AM | CIS 3 |
| [A.5.13](../controls/A.5.13-labelling-of-information.md) | Labelling of information | ID.AM, PR.DS | CIS 3 |
| [A.5.14](../controls/A.5.14-information-transfer.md) | Information transfer | PR.DS | CIS 3 |
| [A.5.15](../controls/A.5.15-access-control.md) | Access control | PR.AA | CIS 6 |
| [A.5.16](../controls/A.5.16-identity-management.md) | Identity management | PR.AA | CIS 5 |
| [A.5.17](../controls/A.5.17-authentication-information.md) | Authentication information | PR.AA | CIS 5 |
| [A.5.18](../controls/A.5.18-access-rights.md) | Access rights | PR.AA | CIS 5, CIS 6 |
| [A.5.19](../controls/A.5.19-supplier-relationships.md) | Information security in supplier relationships | GV.SC | CIS 15 |
| [A.5.20](../controls/A.5.20-supplier-agreements.md) | Addressing information security within supplier agreements | GV.SC | CIS 15 |
| [A.5.21](../controls/A.5.21-ict-supply-chain.md) | Managing information security in the ICT supply chain | GV.SC | CIS 15 |
| [A.5.22](../controls/A.5.22-supplier-service-monitoring.md) | Monitoring, review and change management of supplier services | GV.SC | CIS 15 |
| [A.5.23](../controls/A.5.23-cloud-services.md) | Information security for use of cloud services | GV.SC, PR.PS | CIS 15 |
| [A.5.24](../controls/A.5.24-incident-management-planning.md) | Information security incident management planning and preparation | RS.MA | CIS 17 |
| [A.5.25](../controls/A.5.25-assessment-of-events.md) | Assessment and decision on information security events | DE.AE, RS.MA | CIS 17 |
| [A.5.26](../controls/A.5.26-response-to-incidents.md) | Response to information security incidents | RS.MA, RS.MI | CIS 17 |
| [A.5.27](../controls/A.5.27-learning-from-incidents.md) | Learning from information security incidents | ID.IM | CIS 17 |
| [A.5.28](../controls/A.5.28-collection-of-evidence.md) | Collection of evidence | RS.AN | CIS 17 |
| [A.5.29](../controls/A.5.29-security-during-disruption.md) | Information security during disruption | PR.IR, RC.RP | No direct match |
| [A.5.30](../controls/A.5.30-ict-readiness-for-continuity.md) | ICT readiness for business continuity | PR.IR, RC.RP | CIS 11 |
| [A.5.31](../controls/A.5.31-legal-and-regulatory-requirements.md) | Legal, statutory, regulatory and contractual requirements | GV.OC | No direct match |
| [A.5.32](../controls/A.5.32-intellectual-property-rights.md) | Intellectual property rights | GV.OC | CIS 2 |
| [A.5.33](../controls/A.5.33-protection-of-records.md) | Protection of records | PR.DS | CIS 3 |
| [A.5.34](../controls/A.5.34-privacy-and-protection-of-pii.md) | Privacy and protection of PII | GV.OC, PR.DS | CIS 3 |
| [A.5.35](../controls/A.5.35-independent-review.md) | Independent review of information security | GV.OV, ID.IM | No direct match |
| [A.5.36](../controls/A.5.36-compliance-with-policies.md) | Compliance with policies, rules and standards for information security | GV.OV, ID.IM | No direct match |
| [A.5.37](../controls/A.5.37-documented-operating-procedures.md) | Documented operating procedures | GV.PO | No direct match |

## People controls

| ISO 27001 control | Title | NIST CSF 2.0 | CIS Controls v8 |
| --- | --- | --- | --- |
| [A.6.1](../controls/A.6.1-screening.md) | Screening | GV.RR | No direct match |
| [A.6.2](../controls/A.6.2-terms-of-employment.md) | Terms and conditions of employment | GV.RR | No direct match |
| [A.6.3](../controls/A.6.3-security-awareness-training.md) | Information security awareness, education and training | PR.AT | CIS 14 |
| [A.6.4](../controls/A.6.4-disciplinary-process.md) | Disciplinary process | GV.RR | No direct match |
| [A.6.5](../controls/A.6.5-responsibilities-after-termination.md) | Responsibilities after termination or change of employment | GV.RR | No direct match |
| [A.6.6](../controls/A.6.6-confidentiality-agreements.md) | Confidentiality or non-disclosure agreements | GV.RR | No direct match |
| [A.6.7](../controls/A.6.7-remote-working.md) | Remote working | PR.AA, PR.PS | CIS 4 |
| [A.6.8](../controls/A.6.8-event-reporting.md) | Information security event reporting | DE.AE | CIS 17 |

## Physical controls

| ISO 27001 control | Title | NIST CSF 2.0 | CIS Controls v8 |
| --- | --- | --- | --- |
| [A.7.1](../controls/A.7.1-physical-security-perimeters.md) | Physical security perimeters | PR.AA | No direct match |
| [A.7.2](../controls/A.7.2-physical-entry.md) | Physical entry | PR.AA | No direct match |
| [A.7.3](../controls/A.7.3-securing-offices-and-rooms.md) | Securing offices, rooms and facilities | PR.AA | No direct match |
| [A.7.4](../controls/A.7.4-physical-security-monitoring.md) | Physical security monitoring | DE.CM | No direct match |
| [A.7.5](../controls/A.7.5-physical-and-environmental-threats.md) | Protecting against physical and environmental threats | PR.IR | No direct match |
| [A.7.6](../controls/A.7.6-working-in-secure-areas.md) | Working in secure areas | PR.AA | No direct match |
| [A.7.7](../controls/A.7.7-clear-desk-and-clear-screen.md) | Clear desk and clear screen | PR.DS | CIS 4 |
| [A.7.8](../controls/A.7.8-equipment-siting-and-protection.md) | Equipment siting and protection | PR.IR | No direct match |
| [A.7.9](../controls/A.7.9-security-of-assets-off-premises.md) | Security of assets off-premises | ID.AM, PR.DS | CIS 1 |
| [A.7.10](../controls/A.7.10-storage-media.md) | Storage media | PR.DS | CIS 3 |
| [A.7.11](../controls/A.7.11-supporting-utilities.md) | Supporting utilities | PR.IR | No direct match |
| [A.7.12](../controls/A.7.12-cabling-security.md) | Cabling security | PR.IR | No direct match |
| [A.7.13](../controls/A.7.13-equipment-maintenance.md) | Equipment maintenance | PR.PS | CIS 1 |
| [A.7.14](../controls/A.7.14-secure-disposal-or-reuse.md) | Secure disposal or re-use of equipment | ID.AM, PR.DS | CIS 3 |

## Technological controls

| ISO 27001 control | Title | NIST CSF 2.0 | CIS Controls v8 |
| --- | --- | --- | --- |
| [A.8.1](../controls/A.8.1-user-endpoint-devices.md) | User endpoint devices | PR.PS, PR.DS | CIS 4 |
| [A.8.2](../controls/A.8.2-privileged-access-rights.md) | Privileged access rights | PR.AA | CIS 5, CIS 6 |
| [A.8.3](../controls/A.8.3-information-access-restriction.md) | Information access restriction | PR.AA | CIS 3, CIS 6 |
| [A.8.4](../controls/A.8.4-access-to-source-code.md) | Access to source code | PR.AA, PR.PS | CIS 16 |
| [A.8.5](../controls/A.8.5-secure-authentication.md) | Secure authentication | PR.AA | CIS 6 |
| [A.8.6](../controls/A.8.6-capacity-management.md) | Capacity management | PR.IR | No direct match |
| [A.8.7](../controls/A.8.7-protection-against-malware.md) | Protection against malware | PR.PS, DE.CM | CIS 10 |
| [A.8.8](../controls/A.8.8-technical-vulnerabilities.md) | Management of technical vulnerabilities | ID.RA, PR.PS | CIS 7 |
| [A.8.9](../controls/A.8.9-configuration-management.md) | Configuration management | PR.PS | CIS 4 |
| [A.8.10](../controls/A.8.10-information-deletion.md) | Information deletion | PR.DS | CIS 3 |
| [A.8.11](../controls/A.8.11-data-masking.md) | Data masking | PR.DS | CIS 3 |
| [A.8.12](../controls/A.8.12-data-leakage-prevention.md) | Data leakage prevention | PR.DS, DE.CM | CIS 3 |
| [A.8.13](../controls/A.8.13-information-backup.md) | Information backup | PR.DS, RC.RP | CIS 11 |
| [A.8.14](../controls/A.8.14-redundancy.md) | Redundancy of information processing facilities | PR.IR | No direct match |
| [A.8.15](../controls/A.8.15-logging.md) | Logging | PR.PS | CIS 8 |
| [A.8.16](../controls/A.8.16-monitoring-activities.md) | Monitoring activities | DE.CM, DE.AE | CIS 13 |
| [A.8.17](../controls/A.8.17-clock-synchronization.md) | Clock synchronization | PR.PS | CIS 8 |
| [A.8.18](../controls/A.8.18-privileged-utility-programs.md) | Use of privileged utility programs | PR.PS, PR.AA | CIS 2 |
| [A.8.19](../controls/A.8.19-installation-of-software.md) | Installation of software on operational systems | PR.PS | CIS 2 |
| [A.8.20](../controls/A.8.20-networks-security.md) | Networks security | PR.IR | CIS 12 |
| [A.8.21](../controls/A.8.21-security-of-network-services.md) | Security of network services | PR.IR, GV.SC | CIS 12 |
| [A.8.22](../controls/A.8.22-segregation-of-networks.md) | Segregation of networks | PR.IR | CIS 12 |
| [A.8.23](../controls/A.8.23-web-filtering.md) | Web filtering | PR.PS | CIS 9 |
| [A.8.24](../controls/A.8.24-use-of-cryptography.md) | Use of cryptography | PR.DS | CIS 3 |
| [A.8.25](../controls/A.8.25-secure-development-life-cycle.md) | Secure development life cycle | PR.PS | CIS 16 |
| [A.8.26](../controls/A.8.26-application-security-requirements.md) | Application security requirements | PR.PS | CIS 16 |
| [A.8.27](../controls/A.8.27-secure-architecture.md) | Secure system architecture and engineering principles | PR.PS, PR.IR | CIS 16 |
| [A.8.28](../controls/A.8.28-secure-coding.md) | Secure coding | PR.PS | CIS 16 |
| [A.8.29](../controls/A.8.29-security-testing.md) | Security testing in development and acceptance | PR.PS, ID.RA | CIS 16, CIS 18 |
| [A.8.30](../controls/A.8.30-outsourced-development.md) | Outsourced development | GV.SC, PR.PS | CIS 15, CIS 16 |
| [A.8.31](../controls/A.8.31-separation-of-environments.md) | Separation of development, test and production environments | PR.PS, PR.IR | CIS 16 |
| [A.8.32](../controls/A.8.32-change-management.md) | Change management | PR.PS | CIS 4 |
| [A.8.33](../controls/A.8.33-test-information.md) | Test information | PR.DS | CIS 16 |
| [A.8.34](../controls/A.8.34-protection-during-audit-testing.md) | Protection of information systems during audit testing | ID.IM | CIS 18 |

## NIST CSF 2.0 categories used

| ID | Category | ISO controls mapped |
| --- | --- | --- |
| GV.OC | Organizational Context | 3 |
| GV.RR | Roles, Responsibilities, and Authorities | 7 |
| GV.PO | Policy | 3 |
| GV.OV | Oversight | 3 |
| GV.SC | Cybersecurity Supply Chain Risk Management | 7 |
| ID.AM | Asset Management | 6 |
| ID.RA | Risk Assessment | 5 |
| ID.IM | Improvement | 4 |
| PR.AA | Identity Management, Authentication, and Access Control | 16 |
| PR.AT | Awareness and Training | 1 |
| PR.DS | Data Security | 16 |
| PR.PS | Platform Security | 21 |
| PR.IR | Technology Infrastructure Resilience | 13 |
| DE.CM | Continuous Monitoring | 4 |
| DE.AE | Adverse Event Analysis | 3 |
| RS.MA | Incident Management | 3 |
| RS.AN | Incident Analysis | 1 |
| RS.CO | Incident Response Reporting and Communication | 1 |
| RS.MI | Incident Mitigation | 1 |
| RC.RP | Incident Recovery Plan Execution | 3 |

## CIS Controls v8 used

| Control | Name | ISO controls mapped |
| --- | --- | --- |
| CIS 1 | Inventory and Control of Enterprise Assets | 4 |
| CIS 2 | Inventory and Control of Software Assets | 4 |
| CIS 3 | Data Protection | 13 |
| CIS 4 | Secure Configuration of Enterprise Assets and Software | 5 |
| CIS 5 | Account Management | 4 |
| CIS 6 | Access Control Management | 6 |
| CIS 7 | Continuous Vulnerability Management | 1 |
| CIS 8 | Audit Log Management | 2 |
| CIS 9 | Email and Web Browser Protections | 1 |
| CIS 10 | Malware Defenses | 1 |
| CIS 11 | Data Recovery | 2 |
| CIS 12 | Network Infrastructure Management | 3 |
| CIS 13 | Network Monitoring and Defense | 1 |
| CIS 14 | Security Awareness and Skills Training | 1 |
| CIS 15 | Service Provider Management | 6 |
| CIS 16 | Application Software Security | 9 |
| CIS 17 | Incident Response Management | 7 |
| CIS 18 | Penetration Testing | 2 |

Many ISO controls for governance, people and physical security have no direct CIS match, because CIS Controls v8 focuses on technical safeguards. CSF 2.0's Govern function covers most of them.
