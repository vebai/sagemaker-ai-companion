# Chapter 4 — Prepare data and run managed jobs

[Repository overview](../../README.md) · [Setup](../../docs/setup.md) · [Learning workflow](../../docs/learning-workflow.md)

## Objective

Generate synthetic data, validate splits, submit processing/training and capture the model artefact.

## Before you begin

Python 3.11 and pinned dependencies; local checks first. Live work requires the Chapter 4 bucket and execution role, temporary AWS credentials and quotas in London (`eu-west-2`).

**Where to run:** Commands run in your Mac/Linux terminal, from the cloned repository root. For Python commands activate `.venv`; for AWS commands verify the authorised profile and source `scripts/setup-env.sh` before working with project resources. SageMaker executes managed code inside its own containers.

## Work through the chapter

```bash
# Generate the deterministic synthetic CSV locally.
python data/create_dataset.py
# Validate the data and create train, validation and test CSVs locally.
python processing/process.py --input data/customer_churn.csv --output data/processed
# Confirm all three files exist.
ls data/processed/{train,validation,test}/data.csv
```
Expected: 600 rows; splits of 420/90/90. These commands do not create resources.

For live work, use [Chapter 4 AWS prerequisites](../../docs/learning-workflow.md#5-set-up-aws-infrastructure-in-the-books-order) and [steps A–C](../../docs/learning-workflow.md#7-run-the-learning-workflow) for upload, processing, training and exact model-artefact capture. Run one stage at a time; job submission is billable and asynchronous. See [processing](../../processing/README.md) and [training](../../training/README.md).

## Expected outcome and verification

Each managed job must reach `Completed`; three split objects must exist in S3, and `workflow/latest_model_artifact.txt` must hold the actual model S3 URI. Stop on schema, quota, IAM or missing-object errors.

## Stop or continue

If stopping after live work, inspect active jobs and endpoints and use the [cleanup guide](../../docs/cleanup.md). Retain the artefacts required by the next chapter while completing the sequence.

[← Chapter 3](../../chapters/chapter-03-aws-architecture/README.md) · [Chapter 5 →](../../chapters/chapter-05-evaluate-register/README.md)
