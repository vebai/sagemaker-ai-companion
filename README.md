# Deploying Machine Learning with Amazon SageMaker AI

[![Validate companion code](https://github.com/vebai/sagemaker-ai-companion/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/vebai/sagemaker-ai-companion/actions/workflows/validate.yml)

This is the companion repository for *Deploying Machine Learning with Amazon SageMaker AI: Training, Deployment, Automation, and Production Operations on AWS* by **Victor Ebai**. It contains the Python scripts, Terraform configuration and IAM templates for the book’s customer-churn workload. The book is self-contained, and these files let you run and inspect the exercises.

## Get the book on Amazon

<a id="get-the-paperback"></a>

**Paperback:** [Amazon UK](https://www.amazon.co.uk/dp/B0HS2PZHN9) · [Amazon US](https://www.amazon.com/dp/B0HS2PZHN9) · [Amazon India](https://www.amazon.in/dp/B0HS2PZHN9)

**Kindle eBook:** [Amazon UK](https://www.amazon.co.uk/dp/B0HS2CS26C) · [Amazon US](https://www.amazon.com/dp/B0HS2CS26C) · [Amazon India](https://www.amazon.in/dp/B0HS2CS26C)

**Quick navigation:** [Before you begin](#before-you-begin) · [Getting started](#getting-started) · [Chapter guide](#chapter-guide) · [Validation](#verify-the-repository-files) · [Cleanup](#cleaning-up)

![Seven-stage SageMaker AI learning journey from understanding a machine-learning problem to building, deploying, automating, observing, diagnosing and recovering a model service; includes distinctions between training jobs, model artefacts, endpoints, model quality, production health and business outcomes.](docs/images/sagemaker-ai-overview.png)

*Follow one workload from data preparation and training through model release, deployment, monitoring and recovery.*

## What you will build and practise

- Prepare customer-churn data, run managed processing and training jobs, and evaluate the model against a release gate.
- Register and approve a model version, deploy it for real-time inference, and verify the request-to-prediction path.
- Build a SageMaker Pipeline and inspect a GitHub Actions release example.
- Review infrastructure ownership with Terraform, monitor service and model health, and verify recovery after a failure.

## Before you begin

- **Python 3.11 and Git** for local work. Install Python packages from the pinned [requirements file](requirements.txt).
- **Terraform 1.10 or later** for repository validation and Chapter 8. Install **AWS CLI v2** for live exercises. See the [workstation setup guide](docs/setup.md#2-install-tools-on-your-workstation).
- **An authorised AWS learning account** for managed jobs. Use temporary credentials and check the account, Region, instance availability and quotas. The examples use London (`eu-west-2`). See [AWS prerequisites](docs/setup.md#1-before-creating-anything-in-aws).

> [!WARNING]
> SageMaker jobs, idle endpoints, S3 and CloudWatch can incur charges. Start with local validation. Review ownership and Terraform state before adopting existing infrastructure, and follow the cleanup guide when finished.

## Getting started

<a id="3-clone-configure-python-and-verify-identity"></a>

1. **Clone the examples and create the Python environment.** Run commands from the repository root after cloning.

   ```bash
   # Clone the repository to your workstation.
   git clone https://github.com/vebai/sagemaker-ai-companion.git sagemaker-churn
   # Change to the project directory (adjust the path if needed).
   cd sagemaker-churn
   # Create an isolated Python 3.11 virtual environment.
   python3.11 -m venv .venv
   # Activate the local Python environment in this shell.
   source .venv/bin/activate
   # Update pip inside the virtual environment.
   python -m pip install --upgrade pip
   # Install the repository's pinned dependencies in the active environment.
   python -m pip install -r requirements.txt
   ```

2. **Run the [repository checks](#verify-the-repository-files).** You can also [generate the dataset](data/README.md) locally before signing in to AWS.
3. **Verify your AWS identity before live work.** Sign in with your authorised profile or temporary credentials. For an IAM Identity Center profile, run `aws sso login --profile <your-profile>` and set `AWS_PROFILE` to that profile. Run `aws sts get-caller-identity`, then `source scripts/setup-env.sh` and confirm `AWS_REGION`, `S3_BUCKET` and `SAGEMAKER_ROLE_ARN`. The script reads the account and sets shell variables. Verify the execution role separately. In a new shell, reactivate `.venv` and source the script again.
4. **Follow the [learning workflow](docs/learning-workflow.md#7-run-the-learning-workflow).** Set up the [project bucket and role in Chapter 4](docs/learning-workflow.md#5-set-up-aws-infrastructure-in-the-books-order). In Chapter 8, [review ownership, state and the plan](docs/learning-workflow.md#6-verify-the-chapter-8-configuration-before-changes) before adopting those resources with Terraform.

## Chapter guide

<a id="find-the-code-for-each-book-chapter"></a>

Chapters 1–3 introduce the problem, SageMaker services and AWS architecture; the runnable exercises begin in Chapter 4. Use these chapter guides to identify execution location, prerequisites, commands, expected outcomes and next steps. Stage folders remain the source of the book code.

| Chapter | Guide | Outcome |
|---|---|---|
| 1 | [Understand the customer-churn problem](chapters/chapter-01-problem/README.md) | Distinguish the business decision, model prediction and operational outcome. |
| 2 | [Understand SageMaker AI services](chapters/chapter-02-sagemaker-services/README.md) | Distinguish data preparation, training, evaluation, registry and inference. |
| 3 | [Understand the AWS architecture and ownership](chapters/chapter-03-aws-architecture/README.md) | Identify who calls AWS, which role executes jobs, where state and artefacts live. |
| 4 | [Prepare data and run managed jobs](chapters/chapter-04-data-processing-training/README.md) | Generate synthetic data, validate splits, submit processing/training and capture the model artefact. |
| 5 | [Evaluate, package, register and approve](chapters/chapter-05-evaluate-register/README.md) | Select a threshold using validation data, evaluate held-out test behaviour, and permit only a passing release to be registered. |
| 6 | [Deploy an approved model and verify inference](chapters/chapter-06-deploy-inference/README.md) | Verify that the endpoint serves the evaluated model, content type and decision policy. |
| 7 | [Build a pipeline and review release automation](chapters/chapter-07-pipeline-automation/README.md) | Automate the evidence path while retaining the explicit model approval boundary. |
| 8 | [Review and adopt existing AWS infrastructure](chapters/chapter-08-terraform-ownership/README.md) | Review Terraform state, import ownership and a saved plan without creating duplicate resources. |
| 9 | [Examine captured requests and model inputs](chapters/chapter-09-monitoring/README.md) | Compare model input characteristics and separate service health from model behaviour. |
| 10 | [Diagnose failures, verify recovery and control costs](chapters/chapter-10-recovery-cleanup/README.md) | Locate the failed boundary, preserve evidence, verify recovery and remove only authorised project resources. |

The [repository map](docs/learning-workflow.md#8-follow-the-repository-map) shows where each stage’s source and instructions live.

## Verify the repository files

From the repository root, run the local validation suite before signing in to AWS:

```bash
# Run offline source, guard and Terraform checks (providers may be downloaded).
bash scripts/validate.sh
```

Terraform may download provider plugins during validation. Run the offline suite in a clean clone before configuring a live Terraform backend; do not reinitialise an active deployment directory with different backend settings.

### What the automated checks cover

[GitHub Actions](.github/workflows/validate.yml) runs on pushes and pull requests. The suite checks Python and Bash syntax, dependency pins, IAM template rendering, legacy Terraform formatting, and Terraform configuration for both stacks without a backend. CI also tests the Chapter 8 plan guard against offline fixtures.

### Documentation refresh — 23 December 2026

In a local Python 3.12.16 environment, the mocked S3 deletion guard, reader-asset/template tests, Chapter 8 plan guard, Python compilation and Bash syntax passed. The local data exercise generated 600 rows and 420/90/90 train/validation/test rows (pandas 2.2.3; scikit-learn 1.8.0). This was a documentation smoke test, not validation of the pinned Python 3.11 environment or AWS resources. Terraform was unavailable in that environment; the full validation suite and live AWS execution were not rerun.

### What to verify in your AWS account

Live resource creation and managed job execution depend on your AWS identity, permissions, Region, and service quotas. Verify each job's status and expected artefacts, then use the book's approval and deployment steps to verify model quality and endpoint health. A clean-account apply of the Chapter 8 stack is outside the automated checks and has yet to be independently verified for this repository. Follow the [Chapter 8 plan review](infrastructure/terraform/README.md#review-the-exact-plan-read-only) before applying the stack.

The [Chapter 7 release workflow](examples/chapter-07/ml-release.yml) is an inactive reference example. Configure its repository variables, AWS role ARNs, and OIDC trust for your own environment before enabling it. The separate [manual OIDC identity test](.github/workflows/oidc-identity.yml) targets the book's reference account. If you reuse it, update the role ARN, allowed account ID, and expected caller identity together.

## Troubleshooting

Check the AWS identity, Region and first failed step before resubmitting a job. Use the [diagnostic guide](docs/learning-workflow.md#9-how-to-inspect-failures) to check quotas, IAM, S3 paths, model approval and endpoint health.

## Cleaning up

> [!WARNING]
> Stop billable jobs and endpoints, preserve evidence, and confirm resource ownership before deleting anything. Protect shared resources such as OIDC providers, CloudWatch log groups and Terraform state.

Follow the [cleanup and versioned S3 procedure](docs/cleanup.md) in Chapter 10’s order, then verify what remains.

## Continue with AWS Cloud Engineering

*AWS Cloud Engineering in 10 Days* gives you more practice with the IAM, EC2, networking and monitoring used in AWS workloads.

**[Amazon UK — Paperback](https://www.amazon.co.uk/dp/B0HR7NQM3R)** · [Companion labs](https://github.com/vebai/aws-cloud-engineering-in-10-days)

## Licence

The reusable code is available under the [MIT License](LICENSE). Book text and the overview illustration are © 2026 Victor Ebai.
