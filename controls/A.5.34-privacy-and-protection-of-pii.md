# A.5.34 Privacy and protection of PII

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools hold children's personal data.** Names, dates of birth, health notes, results and family details.
- **There is a legal duty.** Data protection law applies (in Zimbabwe, the Cyber and Data Protection Act [Chapter 12:07] and SI 155 of 2024, which require a data controller licence and a certified data protection officer).
- **It is a whole-school control.** The office, teachers, the exams office and the bursary all handle personal data.

## The control

In plain words, A.5.34 asks the organisation to identify and meet its requirements for protecting personally identifiable information (PII) under the laws and contracts that apply to it. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Privacy and protection of PII |
| Control Long Name | Personal data is known, used for set purposes and kept only as long as needed |
| Control Number | A.5.34 |
| Control Description | Personal data about learners, parents and staff is identified, collected only for stated purposes, protected, and kept no longer than needed, in line with data protection law. |
| Supplemental Guidance | Keep a record of what personal data is held, why, where and for how long. Give parents and staff a privacy notice. Record consent for photos and marketing. Name a data protection lead. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Learner or staff personal data is exposed or misused |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.34 |
| Affected Assets | Learner records, parent contacts, staff files, photos |
| Owner | Data protection lead (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: data is spread across spreadsheets, email and paper, with no retention rules |
| Current Impact | Very High: children's data, legal penalties and loss of parents' trust |
| Risk Assessment | If the school does not know what personal data it holds and why, data is over-collected, shared without a basis, kept too long, or exposed, breaching data protection law and harming learners and families. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.34 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Significant |
| Mitigation Cost | Your lowest cost range (staff time and a lockable archive) |
| Mitigation Owner · Team | Data protection lead · office, exams office, bursary |
| Mitigation Percent | 40 |
| Current Solution | Personal data spread across spreadsheets, email and paper files; no privacy notice; photos posted without recorded consent. |
| Security Requirements | A record of processing; a privacy notice in the enrolment pack and staff contract; a photo consent register; a retention schedule; a named data protection lead. |
| Security Recommendations | Remove names from reports shared outside the school where they are not needed; hold one disposal day each year for paper records past retention. |
| Mitigation controls | A.5.34 Privacy and protection of PII |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.34 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly privacy compliance check |
| Control Name | Privacy and protection of PII (A.5.34) |
| Tester · Additional Stakeholders | Data protection lead · deputy head |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that personal data is recorded, used with a basis and disposed of on time. |
| Approximate Time | 3 hours |
| Tags | privacy, pii, data-protection |

**Test Steps**

1. Pick three activities from the record of processing and check purpose, location and retention against reality.
2. Check that the privacy notice is in the current enrolment pack.
3. Pick 10 learner photos from the school's newsletter or social media and check each against the consent register.
4. Check the disposal log for records past their retention period.

**Expected Results** (the pass criteria)

- All three sampled records are accurate.
- The privacy notice is in the current enrolment pack.
- All 10 photos have recorded consent.
- Records past retention are logged as destroyed.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- An extract of the record of processing.
- The current enrolment pack's privacy notice page.
- The consent register check and the disposal log.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Consent and requests | As they come in | Office and data protection lead | Outside SimpleRisk (consent register) |
| Privacy check (the audit) | Every 90 days, raised 14 days ahead | Data protection lead | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Headteacher | Risk Management → Perform Reviews |
| Record and notice review | Once a year, or when the law or a system changes | Data protection lead and senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
