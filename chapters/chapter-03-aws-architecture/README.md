# Chapter 3 — Understand the AWS architecture and ownership

[Repository overview](../../README.md) · [Setup](../../docs/setup.md) · [Learning workflow](../../docs/learning-workflow.md)

## Objective

Identify who calls AWS, which role executes jobs, where state and artefacts live.

## Before you begin

For reading, no AWS account. For optional identity checks, configure an authorised learning profile as described in [setup](../../docs/setup.md).

**Where to run:** Commands run in your Mac/Linux terminal, from the cloned repository root. For Python commands activate `.venv`; for AWS commands verify the authorised profile and source `scripts/setup-env.sh` before working with project resources. SageMaker executes managed code inside its own containers.

## Work through the chapter

Read the [infrastructure sequence](../../docs/learning-workflow.md#5-set-up-aws-infrastructure-in-the-books-order) and [IAM templates](../../pipeline/README.md). If already authenticated, run:

```bash
# Read the current caller identity without creating resources.
aws sts get-caller-identity
```
No IAM roles, buckets or endpoints should be created here. The managed setup starts in Chapter 4, adoption in Chapter 8.

## Expected outcome and verification

Explain the caller's identity versus SageMaker's execution role, `iam:PassRole`, S3 ownership and the shared GitHub OIDC provider.

## Stop or continue

No AWS resources are created by this chapter guide.

[← Chapter 2](../../chapters/chapter-02-sagemaker-services/README.md) · [Chapter 4 →](../../chapters/chapter-04-data-processing-training/README.md)
