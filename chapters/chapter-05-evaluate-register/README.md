# Chapter 5 — Evaluate, package, register and approve

[Repository overview](../../README.md) · [Setup](../../docs/setup.md) · [Learning workflow](../../docs/learning-workflow.md)

## Objective

Select a threshold using validation data, evaluate held-out test behaviour, and permit only a passing release to be registered.

## Before you begin

Chapter 4 training completed, model URI and held-out splits available, sufficient processing quota. Evaluation launches a billable processing job.

**Where to run:** Commands run in your Mac/Linux terminal, from the cloned repository root. For Python commands activate `.venv`; for AWS commands verify the authorised profile and source `scripts/setup-env.sh` before working with project resources. SageMaker executes managed code inside its own containers.

## Work through the chapter

```bash
# Submit the evaluation job for the completed model.
python workflow/run_evaluation.py
# Read the evaluation job's current state and failure reason.
aws sagemaker describe-processing-job --processing-job-name "$(cat workflow/latest_evaluation_job.txt)" --query '{Status:ProcessingJobStatus,Failure:FailureReason}'
```
Wait for `Completed` before running:

```bash
# Download the actual evaluation report for evidence and packaging.
aws s3 cp "$(cat workflow/latest_evaluation_uri.txt)" evaluation/evaluation.json
# Inspect the metrics, threshold and release decision.
python -m json.tool evaluation/evaluation.json
```
Only if `release_decision` is `pass`, follow [step E](../../docs/learning-workflow.md#7-run-the-learning-workflow) to package, register, review and explicitly approve the candidate. See [evaluation](../../evaluation/README.md) and [workflow](../../workflow/README.md).

## Expected outcome and verification

Package initially `PendingManualApproval`; after authorisation, verify `Approved` and retain the release record. A completed job is not a passing release gate. Do not approve a failing candidate.

## Stop or continue

If stopping after live work, inspect active jobs and endpoints and use the [cleanup guide](../../docs/cleanup.md). Retain the artefacts required by the next chapter while completing the sequence.

[← Chapter 4](../../chapters/chapter-04-data-processing-training/README.md) · [Chapter 6 →](../../chapters/chapter-06-deploy-inference/README.md)
