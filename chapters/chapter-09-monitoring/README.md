# Chapter 9 — Examine captured requests and model inputs

[Repository overview](../../README.md) · [Setup](../../docs/setup.md) · [Learning workflow](../../docs/learning-workflow.md)

## Objective

Compare model input characteristics and separate service health from model behaviour.

## Before you begin

Chapter 6 verified deployment; Chapter 9 capture configuration, authorised synthetic requests and baseline data; protect capture files and account for storage/endpoint costs.

**Where to run:** Commands run in your Mac/Linux terminal, from the cloned repository root. For Python commands activate `.venv`; for AWS commands verify the authorised profile and source `scripts/setup-env.sh` before working with project resources. SageMaker executes managed code inside its own containers.

## Work through the chapter

Follow the [monitoring guide](../../monitoring/README.md) to render the capture configuration, create the book's endpoint configuration and collect sample requests. After the baseline CSV and captured JSON Lines are present locally:

```bash
# Compare baseline and captured input statistics.
python monitoring/compare_input.py
```
The script reads `monitoring/baseline-train.csv` and `monitoring/capture/`.

## Expected outcome and verification

Two comparisons: monthly charges mean and month-to-month contract share. No compatible input is an explicit failure, not evidence of no drift. A difference alone does not prove operational drift.

## Stop or continue

Preserve evidence, restore the approved endpoint configuration as instructed in the book, and delete the endpoint when no longer needed; follow [cleanup](../../docs/cleanup.md).

[← Chapter 8](../../chapters/chapter-08-terraform-ownership/README.md) · [Chapter 10 →](../../chapters/chapter-10-recovery-cleanup/README.md)
