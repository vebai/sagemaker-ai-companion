# Chapter 10 — Diagnose failures, verify recovery and control costs

[Repository overview](../../README.md) · [Setup](../../docs/setup.md) · [Learning workflow](../../docs/learning-workflow.md)

## Objective

Locate the failed boundary, preserve evidence, verify recovery and remove only authorised project resources.

## Before you begin

Use the same project account, Region, ownership and state as previous chapters. Cleanup is destructive; back up all required evidence first.

**Where to run:** Commands run in your Mac/Linux terminal, from the cloned repository root. For Python commands activate `.venv`; for AWS commands verify the authorised profile and source `scripts/setup-env.sh` before working with project resources. SageMaker executes managed code inside its own containers.

## Work through the chapter

Start with the [diagnostic guide](../../docs/learning-workflow.md#9-how-to-inspect-failures). From your authorised workstation:

```bash
# Confirm caller identity before resource inspection.
aws sts get-caller-identity
# List candidate endpoints, not a deletion command.
aws sagemaker list-endpoints --name-contains sagemaker-churn
# Identify pending or active training jobs from the returned statuses.
aws sagemaker list-training-jobs --name-contains sagemaker-churn
# Identify pending or active processing jobs.
aws sagemaker list-processing-jobs --name-contains sagemaker-churn
```
Apply the book's recovery steps based on evidence, re-verify the approved model and request path, then follow [safe cleanup](../../docs/cleanup.md). Never perform indiscriminate deletion.

## Expected outcome and verification

Recovery has independent evidence; no project-owned serving endpoint or active managed job remains after cleanup. Verify storage and state separately; CloudWatch and shared identity resources are not automatically removed.

## Stop or continue

Follow the full [cleanup guide](../../docs/cleanup.md), then check Billing/Cost Explorer for delayed usage.

[← Chapter 9](../../chapters/chapter-09-monitoring/README.md) · [Return to overview](../../README.md)
