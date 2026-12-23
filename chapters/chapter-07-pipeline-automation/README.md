# Chapter 7 — Build a pipeline and review release automation

[Repository overview](../../README.md) · [Setup](../../docs/setup.md) · [Learning workflow](../../docs/learning-workflow.md)

## Objective

Automate the evidence path while retaining the explicit model approval boundary.

## Before you begin

Chapter 4–5 artefacts, verified project roles, quotas and AWS identity. Use your own approved account and repository.

**Where to run:** Commands run in your Mac/Linux terminal, from the cloned repository root. For Python commands activate `.venv`; for AWS commands verify the authorised profile and source `scripts/setup-env.sh` before working with project resources. SageMaker executes managed code inside its own containers.

## Work through the chapter

Follow the [Pipeline IAM instructions](../../pipeline/README.md) and [GitHub IAM templates](../../workflow/README.md). With the configured environment, run:

```bash
# Render the local pipeline IAM documents; inspect them before applying any policy.
python scripts/render-iam.py pipeline
# Build the pipeline definition; SDK may access AWS during preparation.
python pipeline/build_pipeline.py
# Check that the generated definition is valid JSON.
python -m json.tool pipeline/pipeline_definition.json >/dev/null
```
Follow Chapter 7 for actual pipeline creation/execution. The [release workflow](../../examples/chapter-07/ml-release.yml) is an inactive example; moving it into the active workflows folder may trigger billable jobs.

## Expected outcome and verification

Review the definition; when intentionally executed, a failed gate must fail without registration; a passing gate may register only a pending package. Investigate failed steps and preserve outputs before retrying.

## Stop or continue

If stopping after live work, inspect active jobs and endpoints and use the [cleanup guide](../../docs/cleanup.md). Retain the artefacts required by the next chapter while completing the sequence.

[← Chapter 6](../../chapters/chapter-06-deploy-inference/README.md) · [Chapter 8 →](../../chapters/chapter-08-terraform-ownership/README.md)
