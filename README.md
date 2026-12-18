# Clinical AI Medication Safety Checker

n8n and Gemini agent checking medication lists for drug interactions contraindications and side effects.

**Status:** Documented workflow prototype | **Stack:** n8n, Gemini, Gmail

[What It Does](#what-it-does) · [Project Structure](#project-structure)

## What It Does

* **Interaction checks:** Reviews a medication list for drug to drug interactions, such as combinations that raise bleeding risk.
* **Contraindications:** Flags medications that conflict with stated patient conditions.
* **Side effects:** Surfaces serious side effects and safer alternatives for clinician review.
* **Alerts:** Routes a detailed alert to the doctor and a plain language warning to the patient through Gmail in the documented workflow.
* **Risk levels:** Groups findings into high, medium, and low risk so urgent cases stand out first.

This repo holds documentation and sample data for the workflow. The n8n workflow definition itself is not in the tree, so setup follows `docs/SETUP.md` and the architecture notes in `docs/ARCHITECTURE.md`. Accuracy and processing time figures from earlier drafts had no recorded test behind them and are not repeated here.

This is a prototype for review support only. It does not replace clinical judgment, and every alert needs a qualified clinician to confirm it before any medication change.

## Project Structure

```text
README.md                       Workflow overview and sample output
docs/API.md                     Request and response shape
docs/ARCHITECTURE.md            Component and data flow notes
docs/SETUP.md                   Credential and deployment steps
docs/WORKFLOW_DIAGRAM.md        Workflow diagram notes
test-data/                      Sample medical report data
clinical_AI/                    Nested copy of the same documentation set
LICENSE                         MIT License text
```

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
