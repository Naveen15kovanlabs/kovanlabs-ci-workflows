# Reusable CI Workflows – GitHub Actions

## Project Overview

This project demonstrates centralized reusable CI workflows using GitHub Actions and the `workflow_call` event.

Two application repositories use reusable CI workflows stored in a central repository.

## Repository Architecture

### Central Repository
`kovanlabs-ci-workflows`

Contains:
- `.github/workflows/python-ci.yml`
- `.github/workflows/nodejs-ci.yml`

### Python Application
`python-app`

Calls the central Python reusable workflow.

Pipeline:
1. Checkout application
2. Install dependencies
3. Ruff lint
4. Pytest

Python version: 3.12

### Node.js Application
`nodejs-app`

Calls the central Node.js reusable workflow.

Pipeline:
1. Checkout application
2. Install dependencies using npm ci
3. ESLint
4. Jest tests

Node.js version: 22

## Reusable Workflow Features

- `workflow_call` trigger
- Configurable inputs
- Secure secret passing using `CI_TOKEN`
- Workflow outputs using `test-result`
- Caller reporting jobs

## Inputs

| Application | Input | Value |
|---|---|---|
| Python | python-version | 3.12 |
| Node.js | node-version | 22 |

## Secret

`CI_TOKEN` is passed from each application repository to its reusable workflow.

The workflow verifies that the secret was received. It is not used for API authentication or checkout.

## Output

`test-result` returns either `success` or `failure` to the caller workflow.

## Execution Triggers

Both application workflows execute on:
- Push to main
- Pull request targeting main

## Evidence

See the `images/` folder for architecture and successful GitHub Actions execution screenshots.
