<p align="center">
  <img src="assets/readme-cover-en.jpg" alt="Model Evaluation Doc: from evidence to decision" width="100%" />
</p>

# Model Evaluation Doc

[简体中文](README.md) · **English**

**Can we ship the new model? Get an answer your evidence can support.**

An agent skill that designs, writes and reviews evaluation reports for LLMs, classifiers, RAG and agents. It starts from the decision you have to make, traces each key number to its source, and says so when the data isn't enough.

<p align="center">
  <img src="assets/figure-audit.svg" alt="Two rows of 20 runs. The baseline succeeds in 17 of 20, or 85.0%. The candidate has 16 successes in 18 recorded runs, or 88.9%, but only 80.0% of the 20 planned. Two runs were never recorded, so the audit reports null and exits with code 1." width="100%">
</p>

On paper the candidate wins by four points. But two of its runs were never recorded, so its true rate could be anywhere from 80% to 90%, on either side of the baseline. The included audit script catches this before it reaches a slide. Try it on the same data:

```bash
python3 scripts/audit_evidence.py examples/missing-runs.json
```

## Bring what you have

| You have | You get |
|---|---|
| **A question**, and no data yet | An evaluation plan you can run: metrics, scoring rules, acceptance thresholds, empty results tables |
| **Results**, as logs or totals | A report with a recommendation, results by slice, failure analysis and an evidence ledger |
| **A finished report** | Its problems ranked by how much they affect the decision, with edits |

No data means a plan, never invented results. If you only have totals, they stay marked as unchecked.

## How strong is each claim?

| Label | What it takes |
|---|---|
| **Verified** | The source can be located and the key calculation was checked |
| **Reported, unchecked** | Someone supplied the number, but the raw records are missing |
| **Hypothesis** | An explanation or prediction, listed with a way to test it |
| **Missing** | Not available, with a note on which decision it affects |

Risk limits stand apart from averages. A model that is cheaper and better overall still fails if it crosses a line you set in advance.

## Install

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/MavCui/LLM-Eval-Doc-Skill.git \
  "$HOME/.agents/skills/model-evaluation-doc"
```

This is a location where [Codex looks for local skills](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills). For another agent, clone into its own skills directory and keep the folder complete.

Then describe the decision, the real task and the evidence you have:

```text
Use $model-evaluation-doc to assess whether model A can replace our current model B.
The task is Chinese customer-support ticket classification. I will provide the task
requirements and existing experiment artifacts. Write the report in English.
Verify key metrics and identify evidence gaps and adoption conditions.
```

The skill's own instructions are written in Chinese. It replies in the language you ask for.

<details>
<summary><strong>Three more prompts to copy</strong></summary>

**Plan from scratch**

```text
Use $model-evaluation-doc. We plan to use a new model for customer-support ticket
classification, but have no experiment data yet. We want to reduce processing cost
while controlling high-risk misclassifications. Write an executable evaluation plan
in English. Mark proposed acceptance thresholds with their rationale and any items
that need confirmation.
```

**Review a report**

```text
Use $model-evaluation-doc to review this agent evaluation report. Check whether
attempt budgets are comparable, actual task outcomes were verified, graders are
valid, and the statistical evidence supports the deployment recommendation.
Preserve the structure, make the edits directly, and write in English.
```

**Test decision stability**

```text
Use $model-evaluation-doc. We observe different output letters when answer choices
are reordered. Design a semantics-preserving perturbation test. Separate correctness,
repeated-run stability and semantic decision flips. Define label mapping, the unit
of analysis and all denominators. Write the plan in English.
```

</details>

## What it checks for each kind of system

- **Classifiers:** performance per class, high-risk errors, thresholds, calibration.
- **Reworded or reordered inputs:** whether the decision changed, or only the label.
- **RAG and open-ended text:** correctness, retrieval coverage, whether citations support the claim.
- **Agents:** the real final state, permissions, side effects, and equal attempt budgets.

Details are in the [methodology](references/methodology.md) and [task modules](references/task-modules.md).

<details>
<summary><strong>Using the audit script on your own logs</strong></summary>

Map your logs to the [evidence format](references/evidence-contract.md), then run:

```bash
python3 scripts/audit_evidence.py /path/to/evidence.json --out /path/to/audit.json
```

| Exit code | Meaning |
|---|---|
| `0` | No issues found by the implemented checks |
| `1` | Gaps to resolve or disclose |
| `2` | Invalid input, or a file could not be read or written |

It needs only Python 3, and suits tasks with a clear success or failure. It counts; it does not judge. It cannot tell whether records are true, graders are right or samples are independent, and it does not calculate confidence intervals.

</details>

## What has been tested

All 21 script tests pass. The [eight behavior scenarios](evals/scenarios.json) for the skill itself are written, but **have not yet been run independently with a model**.

```bash
python3 -m unittest discover -s tests -v
```

A finished report is not a finished experiment, and passing offline does not prove a benefit in production.

**Read further:** [Skill instructions](SKILL.md) · [Report template](references/report-template.md) · [Sources and their limits](references/sources.md)

## License

Source-available under [PolyForm Noncommercial 1.0.0](LICENSE). Personal, research and educational use is allowed; **commercial use is not**.
