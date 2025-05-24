# ISO/IEC 27001:2022 controls in SimpleRisk Core: 11 worked examples

Eleven Annex A controls, each traced from the standard to dated, owner-signed evidence, the way SimpleRisk Core models it: framework, control, linked risk, mitigation plan, compliance test and review cadence.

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

| Control | Title | Linked risk | Likelihood × impact | Test every |
| --- | --- | --- | --- | --- |
| [A.5.9](controls/A.5.9-inventory-of-assets.md) | Inventory of information and other associated assets | Lost or untracked devices and data go unnoticed | High × Medium | 90 days |
| [A.5.15](controls/A.5.15-access-control.md) | Access control | Staff keep or gain access to data they should not see | High × High | 90 days |
| [A.5.19](controls/A.5.19-supplier-relationships.md) | Information security in supplier relationships | A supplier mishandles or loses school data | Medium × High | 365 days |
| [A.5.24](controls/A.5.24-incident-management-planning.md) | Information security incident management planning and preparation | Incidents are handled late or badly because nobody owns the response | Medium × High | 365 days |
| [A.5.34](controls/A.5.34-privacy-and-protection-of-pii.md) | Privacy and protection of PII | Learner or staff personal data is exposed or misused | Medium × Very High | 90 days |
| [A.6.3](controls/A.6.3-security-awareness-training.md) | Information security awareness, education and training | Staff fall for phishing or mishandle data through lack of awareness | High × High | 90 days |
| [A.7.7](controls/A.7.7-clear-desk-and-clear-screen.md) | Clear desk and clear screen | Confidential papers or unlocked screens are seen by learners or visitors | High × High | 30 days |
| [A.8.5](controls/A.8.5-secure-authentication.md) | Secure authentication | Staff accounts are taken over through stolen or guessed passwords | High × High | 90 days |
| [A.8.7](controls/A.8.7-protection-against-malware.md) | Protection against malware | Malware or ransomware spreads across school computers | High × High | 30 days |
| [A.8.8](controls/A.8.8-technical-vulnerabilities.md) | Management of technical vulnerabilities | Attackers exploit unpatched school systems | High × High | 30 days |
| [A.8.13](controls/A.8.13-information-backup.md) | Information backup | Critical school data cannot be restored after loss | Medium × Very High | 90 days |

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
