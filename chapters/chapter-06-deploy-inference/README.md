# Chapter 6 — Deploy an approved model and verify inference

[Repository overview](../../README.md) · [Setup](../../docs/setup.md) · [Learning workflow](../../docs/learning-workflow.md)

## Objective

Verify that the endpoint serves the evaluated model, content type and decision policy.

## Before you begin

Chapter 5 approved release; Chapter 6 deployment steps completed in your authorised account. Endpoint running is billable, including idle time. Confirm `ENDPOINT_NAME` is the actual project-owned endpoint.

**Where to run:** Commands run in your Mac/Linux terminal, from the cloned repository root. For Python commands activate `.venv`; for AWS commands verify the authorised profile and source `scripts/setup-env.sh` before working with project resources. SageMaker executes managed code inside its own containers.

## Work through the chapter

Follow the book's deployment steps; the [inference guide](../../inference/README.md) explains the serving contract. The script is loaded by SageMaker's serving container, not run as a local server. Verify your exact endpoint and use the book's known request:

```bash
# Show endpoint status, configuration and failure reason (if applicable).
aws sagemaker describe-endpoint --endpoint-name "$ENDPOINT_NAME" --query '{Status:EndpointStatus,Config:EndpointConfigName,Failure:FailureReason}'
```
Only after `InService` and creating the book's `inference/request.csv`:

```bash
# Send the CSV bytes to the deployed endpoint and save its JSON response.
aws sagemaker-runtime invoke-endpoint --endpoint-name "$ENDPOINT_NAME" --content-type text/csv --accept application/json --body fileb://inference/request.csv inference/response.json
# Inspect the prediction response.
python -m json.tool inference/response.json
```
Compare the hosted result with the locally approved release using Chapter 6, then follow the book's verification-record sequence ([record writer](../../workflow/write_deployment_verification.py)).

## Expected outcome and verification

`InService`, valid JSON list with `prediction`, `probability` and `decision_threshold` for each row; matching prediction and probability within the book's tolerance. Stop if the endpoint, request format, artefact or threshold differs.

## Stop or continue

The endpoint incurs charges while idle. If stopping instead of continuing the live exercises, preserve evidence and delete the project-owned endpoint using [cleanup](../../docs/cleanup.md); deployment must be repeated for later endpoint exercises.

[← Chapter 5](../../chapters/chapter-05-evaluate-register/README.md) · [Chapter 7 →](../../chapters/chapter-07-pipeline-automation/README.md)
