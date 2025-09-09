# Risk assessment and treatment method

*Example Academy · ISO/IEC 27001:2022 clauses 6.1.2, 6.1.3, 8.2 and 8.3 · [back to ISMS index](README.md)*

Every information security risk is scored as likelihood × impact on two five-level scales, compared with acceptance criteria, and recorded in SimpleRisk.

## When risks are assessed

- Once a year, before the yearly management review.
- When a significant change happens, such as a new system, a new supplier or a serious incident.
- When a compliance test fails, through SimpleRisk's link from the failed audit to the risk.

## Likelihood scale

| Level | Label | Meaning |
| --- | --- | --- |
| 1 | Very Low | Not expected in the next five years |
| 2 | Low | Could happen once in the next few years |
| 3 | Medium | Likely to happen about once a year |
| 4 | High | Likely to happen several times a year |
| 5 | Very High | Happening now or expected every month |

## Impact scale

| Level | Label | Learners and exams | Money | Reputation and legal |
| --- | --- | --- | --- | --- |
| 1 | Very Low | No noticeable effect | Trivial | None |
| 2 | Low | Minor delay, fixed the same day | Small, within a department budget | A few complaints |
| 3 | Medium | Reports or registers delayed by days | Needs bursar approval | Parents' concern; local attention |
| 4 | High | Exam entries or results affected; learner data exposed | Needs board approval | Regulator or exam board involvement |
| 5 | Very High | An exam series compromised; serious harm to learners | Threatens the school's finances | Sanctions, legal action or loss of exam centre status |

## Risk score and levels

The score is likelihood × impact, from 1 to 25.

| Score | Risk level | Who can accept it | Required action |
| --- | --- | --- | --- |
| 1 to 4 | Low | Risk owner | Accept and review once a year |
| 5 to 9 | Medium | Deputy head | Treat if it is cheap to do so, otherwise accept and review each term |
| 10 to 16 | High | Headteacher, only with a treatment plan | Treat within one term |
| 20 to 25 | Very High | Cannot be accepted | Treat at once and report to the board |

In SimpleRisk, set the Classic likelihood and impact labels to match these scales and adjust the risk formula and level thresholds under Settings → Risk Configuration so its levels match the bands above.

## Treatment options (6.1.3)

| Option | When used | In SimpleRisk |
| --- | --- | --- |
| Mitigate | Add or improve controls | Planning Strategy: Mitigate, with controls attached |
| Accept | Score is within acceptance criteria | Review Next Step: Accept Until Next Review |
| Transfer | Insurance or a contract moves part of the impact | Planning Strategy: Transfer |
| Avoid | Stop the activity that creates the risk | Planning Strategy: Avoid |

Every treatment choice is compared with Annex A to make sure no necessary control is missed. The result is recorded in the [Statement of Applicability](../docs/statement-of-applicability.md).

## Residual risk

Residual risk is estimated by reducing the impact by the mitigation's percentage, which is how SimpleRisk applies Mitigation Percent. Risk owners approve the residual level, and a residual High risk needs the headteacher's sign-off.
