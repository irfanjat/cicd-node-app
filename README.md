# CI/CD Node.js App

> Express demo service with a GitHub Actions pipeline for ESLint, Jest tests on Node 18 and 20, coverage artifacts, and optional publishing to GitHub Packages on release.

## Overview

The application exposes two JSON endpoints and exports the Express app so it can be tested without opening a port. The main CI workflow runs linting first, then a matrix test job, and uploads Jest coverage. A separate release workflow builds, tests and publishes the package to GitHub Packages.

This is a CI example; it does not deploy to a runtime environment.

## Architecture

```mermaid
flowchart TD
    Push[Push to main/develop<br/>or PR to main] --> Lint[Lint job<br/>Node 20 + ESLint]
    Lint --> Tests[Test matrix<br/>Node 18 and 20]
    Tests --> Jest[Jest + coverage]
    Jest --> Artifact[Upload coverage artifact]

    Release[GitHub release created] --> RBuild[Build job<br/>npm ci + npm test]
    RBuild --> Publish[Publish job<br/>npm publish to GitHub Packages]
```

## Tech Stack

| Tool | Role |
|------|------|
| Node.js 18 / 20 | Runtime and CI matrix |
| Express 4 | HTTP application |
| Jest 29 | Test runner and coverage |
| Supertest | HTTP assertions against the Express app |
| ESLint 8 | Static linting |
| GitHub Actions | CI and package publishing |

## Prerequisites

- Node.js 18 or 20 and npm
- No credentials for CI: the workflows use the automatic `GITHUB_TOKEN`
- For publishing: repository permission for GitHub Packages; the workflow requests `packages: write`

## Quick Start

```bash
git clone https://github.com/irfanjat/cicd-node-app.git
cd cicd-node-app

npm ci
npm run lint
npm test
npm start
```

The server listens on <http://localhost:3000>.

```bash
curl http://localhost:3000/
# {"message":"Hello from CI/CD demo!","status":"ok"}

curl http://localhost:3000/health
# {"status":"healthy"}
```

## CI Pipeline

`.github/workflows/main.yml`:

| Job | Runs on | Steps |
|-----|---------|-------|
| `lint` | Push to `main`/`develop`, PR to `main` | Checkout, Node 20, `npm ci`, `npm run lint` |
| `test` | After `lint` | Matrix over Node 18 and 20: `npm ci`, `npm test`, upload `coverage/` as an artifact named `test-results-node-<version>` |

`.github/workflows/npm-publish-github-packages.yml` runs when a GitHub release is created:

1. Build job checks out the code, installs dependencies and runs the tests.
2. Publish job publishes `@irfanjat/cicd-demo` to `https://npm.pkg.github.com/` using `GITHUB_TOKEN`.

## Project Structure

```text
cicd-node-app/
├── .github/workflows/
│   ├── main.yml                         # lint + test matrix
│   └── npm-publish-github-packages.yml  # release publishing
├── src/app.js                           # Express app and optional listener
├── tests/app.test.js                    # Jest + Supertest tests
├── .eslintrc.json                       # ESLint 8 configuration
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Verification

```bash
npm ci
npm run lint
npm test
```

`npm test` runs Jest with coverage and writes `coverage/`, which is the path uploaded by CI. A successful local run reports two passing tests.

## Limitations

- The workflows trigger on pushes, pull requests and releases; there is no manual `workflow_dispatch` input.
- Publishing targets GitHub Packages and assumes the package scope matches the repository owner.
- No Docker image, deployment target or environment approval is included.
- The test suite covers the two success paths only; error handling and port binding are not exercised.
- ESLint 8 and Jest 29 are older major versions retained for compatibility with the existing workflow.

## Author

Irfan Ali — [github.com/irfanjat](https://github.com/irfanjat)
