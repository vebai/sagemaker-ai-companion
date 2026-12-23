# Chapter 8 — Review and adopt existing AWS infrastructure

[Repository overview](../../README.md) · [Setup](../../docs/setup.md) · [Learning workflow](../../docs/learning-workflow.md)

## Objective

Review Terraform state, import ownership and a saved plan without creating duplicate resources.

## Before you begin

Chapter 8 of the book; authorised AWS identity, correct state/backend/key and workspace; existing project and shared account-wide GitHub OIDC provider inspected. Use one stack/state at a time.

**Where to run:** Commands run in your Mac/Linux terminal, from the cloned repository root. For Python commands activate `.venv`; for AWS commands verify the authorised profile and source `scripts/setup-env.sh` before working with project resources. SageMaker executes managed code inside its own containers.

## Work through the chapter

Follow [canonical Terraform instructions](../../infrastructure/terraform/README.md). The shared OIDC provider is referenced, not managed. Once the correct backend and book imports are complete:

```bash
# Confirm active workspace and tracked resources.
terraform -chdir=infrastructure/terraform workspace show
# List resource addresses tracked by this selected state.
terraform -chdir=infrastructure/terraform state list
# Create and inspect a saved plan; no apply.
terraform -chdir=infrastructure/terraform plan -out=project.tfplan
# Inspect the saved plan in readable form.
terraform -chdir=infrastructure/terraform show project.tfplan
# Export the exact plan for the offline ownership guard (may contain sensitive data).
terraform -chdir=infrastructure/terraform show -json project.tfplan > /tmp/sagemaker-ch08-plan.json
# Check plan actions for forbidden shared-resource changes or deletion.
python scripts/review-chapter8-plan.py /tmp/sagemaker-ch08-plan.json
```
Protect the saved plan and JSON; do not commit them. Stop if deletions, replacements or shared provider changes are proposed. Only authorised operators may apply after review.

## Expected outcome and verification

Reviewed plan and passing guard; these are necessary but not sufficient for authorising an apply. No clean-account live apply is established by these checks.

## Stop or continue

If stopping after live work, inspect active jobs and endpoints and use the [cleanup guide](../../docs/cleanup.md). Retain the artefacts required by the next chapter while completing the sequence.

[← Chapter 7](../../chapters/chapter-07-pipeline-automation/README.md) · [Chapter 9 →](../../chapters/chapter-09-monitoring/README.md)
