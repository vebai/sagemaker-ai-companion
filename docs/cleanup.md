# SageMaker AI — safe project cleanup

These steps intentionally separate control-plane cleanup, versioned S3 deletion, Terraform-managed resources and shared AWS infrastructure. **They are destructive; nothing runs automatically.**

[Repository overview](../README.md) · [AWS account checks](setup.md) · [S3 helper](../workflow/empty_versioned_bucket.sh)

## Stop compute, preserve evidence and remove project resources

> **Destructive actions.** This is not one command. Follow **Chapter 10, sections 10.13–10.14**, preserve evidence first, and verify ownership and dependencies. **Never run cleanup in a shared account without approval.** Deleting S3 versions and SageMaker control-plane resources is irreversible unless you have independently retained a backup.

**Where to run:** your workstation terminal, from the repository root. Authenticate with the original project profile, source `scripts/setup-env.sh`, and confirm the account, Region and exact bucket before every destructive operation. Do not run inside a SageMaker container.

**A. Stop active compute first.** Inspect rather than assuming all jobs are finished:

```bash
# List candidate resources and inspect actual names/statuses; do not assume ownership.
aws sagemaker list-endpoints --name-contains sagemaker-churn
# List candidate resources and inspect actual names/statuses; do not assume ownership.
aws sagemaker list-training-jobs --name-contains sagemaker-churn
# List candidate resources and inspect actual names/statuses; do not assume ownership.
aws sagemaker list-processing-jobs --name-contains sagemaker-churn
# List candidate resources and inspect actual names/statuses; do not assume ownership.
aws sagemaker list-pipelines --pipeline-name-prefix sagemaker-churn
# List candidate resources and inspect actual names/statuses; do not assume ownership.
aws sagemaker list-monitoring-schedules --name-contains sagemaker-churn
```

Stop in-progress jobs if necessary, and **delete project-owned endpoints** as soon as serving experiments are complete, using the actual names returned by AWS. Do **not** delete another team's resources. A SageMaker model, endpoint configuration, registered package and pipeline have separate lifecycles. After confirming there are no dependent endpoints or active executions, delete project-owned endpoint configurations, models, model package *versions*, model package group and pipeline in that order, using Chapter 10 and the actual resource names. Do not assume resources from a different run will have the example names.

For a specific **project-owned endpoint** that you have finished using, set `ENDPOINT_NAME` to its exact name from the inventory above (not another team's endpoint). Inspect it first:

```bash
# Verify the endpoint identity, configuration and status.
aws sagemaker describe-endpoint --endpoint-name "$ENDPOINT_NAME" --query '{Name:EndpointName,Config:EndpointConfigName,Status:EndpointStatus}'
```

After confirming ownership, saving required deployment evidence and stopping any monitoring schedules that depend on it, run separately:

```bash
# DESTRUCTIVE: delete only the verified endpoint (stops serving).
aws sagemaker delete-endpoint --endpoint-name "$ENDPOINT_NAME"
# Inspect remaining endpoints; repeat until the specific endpoint is absent.
aws sagemaker list-endpoints --name-contains sagemaker-churn
```

For an active training or processing job, set the corresponding variable to the exact owned job name from the list; stop only after confirming that it is not needed by a running pipeline. For a pipeline, stop its execution through the book's procedure before stopping individual jobs. These are independent commands, not a batch:

```bash
# Stop the selected in-progress training job only if authorised.
aws sagemaker stop-training-job --training-job-name "$TRAINING_JOB"
# Stop the selected in-progress processing job only if authorised.
aws sagemaker stop-processing-job --processing-job-name "$PROCESSING_JOB"
```

Re-list jobs and verify the selected names have reached a terminal state. Deletion requests and stop requests are asynchronous. Check the exact endpoint is absent, not merely undergoing deletion. If its name does not contain `sagemaker-churn`, the filtered list is insufficient: use `aws sagemaker describe-endpoint --endpoint-name "$ENDPOINT_NAME"` to check the exact name, and distinguish a not-found result from an IAM or network error. Do not delete endpoint configurations or models while dependent resources still exist.

**B. Back up S3 data and versions before emptying the project bucket.** The bucket has Terraform `force_destroy = false` and **versioning enabled**. `aws s3 rm --recursive` alone is **not enough** to clear versions; it can create delete markers. Export artefacts and metadata to a separate, trusted location and verify the backup first.

List versions and delete markers:

```bash
# Inspect object versions and delete markers in the selected project bucket.
aws s3api list-object-versions --bucket "$S3_BUCKET" \
  --query '{Versions:Versions[].{Key:Key,VersionId:VersionId},DeleteMarkers:DeleteMarkers[].{Key:Key,VersionId:VersionId}}' \
  --output json
```

For a **dedicated, verified project bucket only**, after separately backing up the data and recording the complete version inventory, use the existing [versioned-S3 cleanup helper](../workflow/empty_versioned_bucket.sh). It is a sourced function, **not an automatically executed script**. The function checks the selected Region, your actual AWS account via STS, the exact expected project bucket name, `S3_BUCKET`, and an explicit confirmation variable before deleting versions or delete markers.

From the **repository root**, inspect first and proceed only after independently verifying the backup and every resource identifier:

```bash
# Export project variables for the current authenticated shell.
source scripts/setup-env.sh
# Verify the active AWS account and caller identity.
aws sts get-caller-identity
# Inspect object versions and delete markers in the selected project bucket.
aws s3api list-object-versions --bucket "$S3_BUCKET" --output json
# Check the inventory and the separate backup before proceeding.
source workflow/empty_versioned_bucket.sh
# Explicitly confirm the approved, backed-up bucket deletion operation.
export CONFIRM_EMPTY_PROJECT_BUCKET="YES_DELETE_ALL_PROJECT_VERSIONS"
# DESTRUCTIVE: delete versions and markers only from the verified dedicated bucket.
empty_versioned_bucket "$S3_BUCKET" "sagemaker-churn-${ACCOUNT_ID}-eu-west-2"
# Remove the explicit destructive-operation acknowledgement from the shell.
unset CONFIRM_EMPTY_PROJECT_BUCKET
# Inspect object versions and delete markers in the selected project bucket.
aws s3api list-object-versions --bucket "$S3_BUCKET" --output json
```

**Stop if the inventory changes after backup.** Never run this operation on a shared bucket or without permission. The helper reports and aborts when AWS returns object-level deletion errors; verify that both versions and delete markers are absent afterwards. It is not a replacement for backup, review or cost verification.

**C. Destroy only the Terraform-managed project resources, after resolving shared OIDC ownership.** From the repository root, with the **same Terraform backend, workspace and state** originally used for deployment:

```bash
# Verify the active AWS account and caller identity.
aws sts get-caller-identity
# Confirm the active Terraform workspace.
terraform -chdir=infrastructure/terraform workspace show
# List resource addresses tracked by this selected state.
terraform -chdir=infrastructure/terraform state list
# Create a saved destruction plan for review; no resources are deleted yet.
terraform -chdir=infrastructure/terraform plan -destroy -out=destroy.tfplan
# Inspect the saved plan in readable form.
terraform -chdir=infrastructure/terraform show destroy.tfplan
# Confirm the exact resources, account and state before executing:
terraform -chdir=infrastructure/terraform apply destroy.tfplan
# List resource addresses tracked by this selected state.
terraform -chdir=infrastructure/terraform state list
```

**Critical:** The canonical Chapter 8 Terraform stack reads the account-wide GitHub OIDC provider through a data source; it does not own or destroy that provider. Never apply the destruction plan if it proposes deleting or replacing shared infrastructure; separate its lifecycle into an approved owning state or otherwise settle ownership before destruction. A clean state listing should show no project resources. Verify the actual S3 bucket and IAM roles are absent with AWS CLI as well. **Do not** use `terraform destroy` against a backend whose ownership or contents you have not established.

**D. Clean remaining non-Terraform resources deliberately.** Inspect any project-specific endpoint logs, monitoring data, model records and AWS alarms. CloudWatch log groups such as **`/aws/sagemaker/TrainingJobs`** and **`/aws/sagemaker/ProcessingJobs`** are shared; **do not delete them**. The endpoint log group may hold useful evidence; retain it or remove it only after separate review. Confirm the absence of active endpoints and jobs, and check Billing/Cost Explorer for delayed charges.

**E. Keep the state backend and shared identity resources separate.** The state bucket, its previous versions and lock history are **outside this Terraform stack**. Retain state evidence or destroy the backend only after confirming that **no other workspace, deployment or owner uses it**. Do not delete shared OIDC identity providers or GitHub roles: these are outside the SageMaker Terraform module.

