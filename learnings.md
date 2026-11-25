# Learnings – Reusable CI Workflows

## 1. GitHub Actions

GitHub Actions automates software development workflows such as linting, testing, building and deployment.

## 2. Reusable Workflows

Reusable workflows allow common CI logic to be maintained in one repository and called by other repositories.

## 3. workflow_call

The `workflow_call` event makes a workflow reusable by another GitHub Actions workflow.

## 4. Inputs

Inputs allow callers to configure reusable workflows.

Examples:
- Python version: 3.12
- Node.js version: 22

## 5. Secrets

Secrets allow sensitive values to be passed securely between caller and reusable workflows.

This project uses a repository secret named `CI_TOKEN`.

The workflow verifies its presence without printing the token.

## 6. Outputs

Outputs allow a reusable workflow to return information to its caller.

This project returns `test-result`, with either `success` or `failure`.

## 7. Python CI

Tools:
- Ruff for linting
- Pytest for testing

## 8. Node.js CI

Tools:
- ESLint for linting
- Jest for testing

## 9. Centralized CI Management

The central repository reduces duplicated workflow logic and makes maintenance easier.

When shared CI logic needs to change, the central reusable workflow can be updated rather than independently editing each application's CI implementation.

## 10. Key Takeaway

A central reusable workflow repository can provide standardized CI pipelines to multiple application repositories using workflow_call, inputs, secrets and outputs.
