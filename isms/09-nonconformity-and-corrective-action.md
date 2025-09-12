# Continual improvement, nonconformity and corrective action

*Example Academy · ISO/IEC 27001:2022 clauses 10.1 and 10.2 · [back to ISMS index](README.md)*

When something does not meet a requirement, the school fixes it, finds the root cause, acts to stop it happening again, and checks that the action worked.

## Sources of nonconformities

- Failed or inconclusive control tests in SimpleRisk.
- Internal and external audit findings.
- Incidents and their reviews.
- Complaints and management review findings.

## Steps (10.2)

1. **React:** contain and correct the problem, and deal with its consequences.
2. **Find the cause:** ask why it happened, using a simple "five whys".
3. **Check for similar problems:** could the same cause affect other areas?
4. **Act:** agree a corrective action with an owner and due date.
5. **Check effectiveness:** confirm at the next test or audit that the problem has not returned.
6. **Update the ISMS:** change risks, controls or documents if needed.

## Corrective action log template

| Ref | Date raised | Source | Nonconformity | Root cause | Correction | Corrective action | Owner | Due | Effectiveness check | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Worked example

| Field | Entry |
| --- | --- |
| Ref | CA-001 |
| Source | SimpleRisk audit: termly restore test for [A.8.13](../controls/A.8.13-information-backup.md), result Fail |
| Nonconformity | The finance system could not be restored from the off-site copy within one working day |
| Root cause | The off-site job had silently excluded the finance database since a software update; job alerts went to an unread mailbox |
| Correction | Ran a full off-site backup of the finance database and restored it successfully |
| Corrective action | Added the finance database to the job's checklist; redirected alerts to the Head of IT; added a backup coverage check to the monthly routine |
| Owner | Head of IT |
| Due | Within two weeks |
| Effectiveness check | Next termly restore test passes for all three systems |
| Also updated | Risk "Critical school data cannot be restored after loss" linked to the failed audit in SimpleRisk until the next pass |

## Continual improvement (10.1)

Improvement ideas come from audits, incidents, objective results and staff suggestions. They are recorded, prioritised by risk at the termly security review, and the larger ones are approved at the management review.
