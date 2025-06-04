# A.5.1 Policies for information security

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Every other control points back to it.** Backup, access and clear desk rules all need a policy that says they apply.
- **Schools often have policies nobody has read.** A signed, dated policy that staff acknowledge is real evidence.
- **It is where leadership shows commitment.** The headteacher and board approve it, which makes security a whole-school matter.

## The control

In plain words, A.5.1 asks the organisation to define an information security policy and topic-specific policies, have them approved by management, publish them, make sure staff acknowledge them, and review them at planned intervals. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Policies for information security |
| Control Long Name | An approved, published and reviewed security policy set |
| Control Number | A.5.1 |
| Control Description | The school has an information security policy and short topic policies, approved by the headteacher, published to staff, acknowledged by each staff member, and reviewed every year. |
| Supplemental Guidance | Topic policies: acceptable use, access control, backup, clear desk, incident reporting, data protection and remote working. Each shows an owner, an approval date and a next review date. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Staff do not know the security rules they are expected to follow |
| Category | Governance |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.1 |
| Affected Assets | All school systems and records |
| Owner | Deputy head (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | High: rules exist only in emails and habits, and new staff are not told them |
| Current Impact | Medium: without written rules, other controls cannot be enforced or audited |
| Risk Assessment | If there is no approved policy, staff follow their own habits, controls cannot be enforced consistently, and the school cannot show an auditor or the exam board what its rules are. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.1 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Deputy head · senior leadership, with the Head of IT |
| Mitigation Percent | 30 |
| Current Solution | No written security policy; rules passed on by word of mouth. |
| Security Requirements | A two-page top-level policy approved by the headteacher; short topic policies; a staff acknowledgement record; a review date on each policy. |
| Security Recommendations | Add policy acknowledgement to the staff induction pack; keep policies on the staff shared drive in one folder. |
| Mitigation controls | A.5.1 Policies for information security |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.1 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual policy review and acknowledgement check |
| Control Name | Policies for information security (A.5.1) |
| Tester · Additional Stakeholders | Deputy head · Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that the policies are current, approved and acknowledged by staff. |
| Approximate Time | 2 hours |
| Tags | policy, governance |

**Test Steps**

1. List every security policy with its owner, approval date and next review date.
2. Check that each one was approved by the headteacher within the last 12 months.
3. Compare the acknowledgement record with the current staff list.
4. Ask three staff where the policies are kept.

**Expected Results** (the pass criteria)

- Every policy has an owner and an approval date within 12 months.
- At least 95% of current staff have acknowledged the current version.
- All three staff can find the policies.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The policy list with approval dates.
- The signed approval page or minutes.
- The acknowledgement record export.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Acknowledgement by new staff | On each joiner's first week | Office | Outside SimpleRisk (acknowledgement record) |
| Policy review (the audit) | Every 365 days, raised 30 days ahead | Deputy head | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Policy set refresh | Once a year, or after a major incident or change in law | Senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
