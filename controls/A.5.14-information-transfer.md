# A.5.14 Information transfer

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools send sensitive data out every week.** Reports to parents, entries to exam boards, returns to the ministry.
- **Email mistakes are common.** A wrong recipient or an attachment to the whole parent list.
- **It covers paper too.** Exam scripts and reports travel by courier and by hand.

## The control

In plain words, A.5.14 asks the organisation to have rules, procedures or agreements for transferring information, whether by electronic means, physical media or other routes. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information transfer |
| Control Long Name | Approved routes for sending confidential information |
| Control Number | A.5.14 |
| Control Description | Confidential information leaves the school only through approved routes: the exam board portal, encrypted email or password-protected files, or tracked courier. |
| Supplemental Guidance | Covers exam entries and scripts, reports to parents, staff data to payroll, and returns to authorities. Bulk email to parents uses blind copy or a mailing tool. Passwords are sent by a different route from the file. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Confidential information is sent to the wrong person or intercepted |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.14 |
| Affected Assets | Exam entries and scripts, learner reports, staff payroll data |
| Owner | Exams officer (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: plain email and open attachments are used for most transfers |
| Current Impact | High: misdirected exam or learner data can breach privacy and exam rules |
| Risk Assessment | If confidential information is sent by unprotected email or untracked post, it can reach the wrong person or be intercepted, breaching privacy law and exam board rules. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.14 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Exams officer · exams office, bursary, IT |
| Mitigation Percent | 40 |
| Current Solution | Plain email attachments; parent emails sent with all addresses visible; scripts sent by ordinary post. |
| Security Requirements | A list of approved routes; password-protected attachments with the password sent separately; blind copy for bulk email; tracked courier for exam scripts with a dispatch log. |
| Security Recommendations | Turn on the email system's warning for messages sent outside the school. |
| Mitigation controls | A.5.14 Information transfer |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.14 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly transfer route check |
| Control Name | Information transfer (A.5.14) |
| Tester · Additional Stakeholders | Exams officer · Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that confidential transfers used approved routes. |
| Approximate Time | 2 hours |
| Tags | transfer, email, exams |

**Test Steps**

1. List this term's confidential transfers from the exams office and bursary.
2. Check each one against the approved routes.
3. Check the courier dispatch log for exam scripts.
4. Check five bulk emails to parents for visible addresses.

**Expected Results** (the pass criteria)

- Every confidential transfer used an approved route.
- Every script dispatch has a tracking number in the log.
- No bulk email shows parents' addresses.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The transfer list with routes.
- The dispatch log.
- Screenshots of the sampled bulk emails.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Dispatch log | Each exam dispatch | Exams office | Outside SimpleRisk (dispatch log) |
| Route check (the audit) | Every 90 days, raised 14 days ahead, plus after each exam series | Exams officer | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Routes review | Once a year, or when an exam board changes its rules | Exams officer and Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
