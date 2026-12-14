# CI/CD Pipeline

FinovaBank uses a single GitHub Actions workflow, [`cicd.yml`](https://github.com/QuantSingularity/FinovaBank/blob/main/.github/workflows/cicd.yml), to validate every change. It contains eight jobs: one formatting gate followed by seven jobs that run in parallel and cover the backend, ML services, web app, mobile app, documentation, infrastructure, and shell scripts. See the [root README](https://github.com/QuantSingularity/FinovaBank/blob/main/README.md) for the project overview.

## Triggers

| Trigger             | Scope                                   | Purpose                                              |
| ------------------- | --------------------------------------- | ---------------------------------------------------- |
| `push`              | Branches listed under `on.push`         | Validate every commit that lands on a protected line |
| `pull_request`      | Branches listed under `on.pull_request` | Block merges that fail any check                     |
| `workflow_dispatch` | Any branch, run manually                | On-demand execution                                  |

## Pipeline Overview

```mermaid
flowchart LR
    cq["1. Code Quality Checks"] --> be["2. Backend Build & Test"]
    cq --> py["3. ML Services Test & Validation"]
    cq --> web["4. Web-Frontend Build & Test"]
    cq --> mob["5. Mobile-Frontend Build & Test"]
    cq --> docs["6. Docs Validation"]
    cq --> infra["7. Infrastructure Validation"]
    cq --> scripts["8. Scripts Validation"]
```

| #   | Display name                  | Depends on          | Runtime                    |
| --- | ----------------------------- | ------------------- | -------------------------- |
| 1   | Code Quality Checks           | None                | Python, Node.js            |
| 2   | Backend Build & Test          | Code Quality Checks | Java 17, Maven             |
| 3   | ML Services Test & Validation | Code Quality Checks | Python 3.11                |
| 4   | Web-Frontend Build & Test     | Code Quality Checks | Node.js                    |
| 5   | Mobile-Frontend Build & Test  | Code Quality Checks | Node.js                    |
| 6   | Docs Validation               | Code Quality Checks | Node.js, Python            |
| 7   | Infrastructure Validation     | Code Quality Checks | Terraform, Ansible, Docker |
| 8   | Scripts Validation            | Code Quality Checks | Bash, ShellCheck           |

If Code Quality Checks fails, none of the other seven jobs start, so any formatting deviation blocks the whole pipeline.

## Job 1: Code Quality Checks

| Stage                 | Control area          | Detail                                                                                           |
| --------------------- | --------------------- | ------------------------------------------------------------------------------------------------ |
| Source integrity      | Checkout              | Full repository checkout                                                                         |
| Python style          | Formatting            | `black --check` across the repository                                                            |
| Repository formatting | Prettier              | Checks `js`, `jsx`, `ts`, `tsx`, `json`, `html`, `css`, `md`, `yml`, and `yaml` files            |
| Compliance gate       | Fail on any deviation | Both checks are non-mutating, so a formatting difference fails the job instead of rewriting code |

## Job 2: Backend Build & Test

| Stage       | Control area       | Detail                                                                                                                           |
| ----------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| Environment | Java runtime       | Java 17 with Maven dependency caching                                                                                            |
| Build       | Maven multi-module | Builds every module under `code/backend` (Eureka server, API gateway, and the eight Spring Boot services) with the Maven wrapper |
| Tests       | JUnit suites       | Runs the JUnit and Spring Boot Test suites for the Java services (39 test files, 1 to 5 per service)                             |
| Reporting   | Test report        | Publishes the JUnit test report on every run                                                                                     |
| Reporting   | Artifact           | Uploads the built service JARs for downstream use                                                                                |

## Job 3: ML Services Test & Validation

| Stage             | Control area        | Detail                                                                             |
| ----------------- | ------------------- | ---------------------------------------------------------------------------------- |
| Scope             | Services            | `ai-service`, `risk-assessment`, and `compliance-service` under `code/ml-services` |
| Environment       | Python runtime      | Python 3.11 with pip caching keyed on each service's `requirements.txt`            |
| Dependencies      | Per-service install | Installs each service's `requirements.txt` plus `pytest`                           |
| Static validation | Byte-compile        | `python -m compileall -q code/ml-services` over all sources and tests              |
| Tests             | pytest suites       | Runs `pytest` from each service directory; a failure in any service fails the job  |

## Job 4: Web-Frontend Build & Test

| Stage        | Control area   | Detail                                                             |
| ------------ | -------------- | ------------------------------------------------------------------ |
| Environment  | Node runtime   | Node.js with npm caching keyed on `web-frontend/package-lock.json` |
| Dependencies | Locked install | `npm ci` in `web-frontend`                                         |
| Tests        | Jest           | `npm test` in non-interactive mode (18 test files)                 |
| Build        | Production     | `npm run build`                                                    |
| Reporting    | Artifact       | Uploads the web build output on success                            |

## Job 5: Mobile-Frontend Build & Test

| Stage        | Control area   | Detail                                                                |
| ------------ | -------------- | --------------------------------------------------------------------- |
| Environment  | Node runtime   | Node.js with npm caching keyed on `mobile-frontend/package-lock.json` |
| Dependencies | Locked install | `npm ci` in `mobile-frontend`                                         |
| Tests        | Jest           | `npm test` in non-interactive mode                                    |
| Build        | Expo bundle    | Exports the production JavaScript bundle for the Expo Router app      |

## Job 6: Docs Validation

| Stage             | Control area       | Detail                                                                                                                                                              |
| ----------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Markdown linting  | markdownlint       | Lints `docs/**/*.md` and the root `README.md`. Line length is left to Prettier, and a short list of inline HTML elements is allowed for badges and images           |
| Link integrity    | Offline link check | Checks internal links and heading anchors in `docs/**/*.md`, `README.md`, and `.github/readme/README.md`                                                            |
| Code samples      | Syntax validation  | Parses fenced `python` blocks with `ast`, checks `bash`, `sh`, and `shell` blocks with `bash -n`, and parses `json` blocks, across `docs/` and the root `README.md` |
| Script docs       | Consistency        | Every `scripts/*.sh` must be documented in `docs/CLI.md`, and every script documented there must exist                                                              |
| Docs index        | Consistency        | Every page in `docs/` and `docs/examples/` must be linked from `docs/README.md`                                                                                     |
| Repository weight | Size warning       | Warns (does not fail) about files in `docs/` larger than 5 MB                                                                                                       |
| External links    | Advisory           | Checks external links in `docs/` and `README.md` with retries and a timeout; marked `continue-on-error`, so it never fails the job                                  |

## Job 7: Infrastructure Validation

| Stage      | Control area       | Detail                                                                                                                                                 |
| ---------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Terraform  | Formatting         | `terraform fmt -check -recursive -diff` in `infrastructure/terraform`                                                                                  |
| Terraform  | Validation         | `terraform init -backend=false` and `terraform validate` on the root module                                                                            |
| Terraform  | Linting            | `tflint --recursive` fails on errors and prints warnings                                                                                               |
| Ansible    | Playbooks          | Syntax check and `ansible-lint` on the playbooks under `infrastructure`                                                                                |
| Kubernetes | Manifests          | Renders the manifests offline and validates them with `kubeconform -strict`                                                                            |
| YAML       | yamllint           | Lints every tracked YAML file under `infrastructure/`                                                                                                  |
| Docker     | Compose validation | `docker compose config --quiet` for the root `docker-compose.yml` and `infrastructure/docker-compose.yml`                                              |
| Docker     | Dockerfile linting | `hadolint --failure-threshold error` on the service and frontend Dockerfiles                                                                           |
| Secrets    | Hard-coded secrets | Scans infrastructure, Docker, and monitoring files for password, secret, API key, and private key patterns, ignoring `.example` files and placeholders |

## Job 8: Scripts Validation

| Stage        | Control area      | Detail                                                                                                                                                                                                                                                            |
| ------------ | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Static check | ShellCheck        | `shellcheck --severity=warning` on every tracked `*.sh` file, including the root `lint.sh`; warnings and errors fail the job                                                                                                                                      |
| Static check | Stricter findings | Advisory: `shellcheck --severity=info`, marked `continue-on-error`                                                                                                                                                                                                |
| Syntax       | `bash -n`         | Parses every tracked shell script and requires a `bash` or `sh` shebang on the first line                                                                                                                                                                         |
| Repository   | Executable bit    | Every tracked `*.sh` file must be mode `100755` in Git; the error message shows the `git update-index --chmod=+x` fix                                                                                                                                             |
| Runtime      | `--help` smoke    | Runs `--help` with a timeout on `finovabank.sh`, `finovabank_setup.sh`, `finovabank_db.sh`, `finovabank_deploy.sh`, `finovabank_test.sh`, `finovabank_monitoring.sh`, and the other helper scripts that support it, and requires exit code 0 with a usage message |
| Safety       | Clean tree        | Fails if any `--help` run modifies the working tree                                                                                                                                                                                                               |

## Artifacts

| Artifact            | Produced by               | Contents                                  |
| ------------------- | ------------------------- | ----------------------------------------- |
| Backend JARs        | Backend Build & Test      | Built Java service JARs                   |
| Backend test report | Backend Build & Test      | JUnit test results                        |
| Web frontend build  | Web-Frontend Build & Test | Production build output of `web-frontend` |

## Advisory Steps

These steps report problems without failing the pipeline (`continue-on-error: true`):

| Job                | Step                               |
| ------------------ | ---------------------------------- |
| Docs Validation    | External link check                |
| Scripts Validation | ShellCheck stricter style findings |

## Reproducing the Checks Locally

```bash
# Job 1: formatting (from the repository root)
pip install black
black . --check
npm install -g prettier
prettier --check "**/*.{js,jsx,ts,tsx,json,html,css,md,yml,yaml}"

# Job 2: Java build and tests (from code/backend)
./mvnw -B package -DskipTests
./mvnw -B test

# Job 3: ML services (from the repository root)
for svc in code/ml-services/*/; do
  (cd "$svc" && pip install -r requirements.txt pytest && pytest)
done

# Jobs 4 and 5: frontends
(cd web-frontend && npm ci && npm test && npm run build)
(cd mobile-frontend && npm ci && npm test)

# Job 8: shell scripts
git ls-files -z '*.sh' | xargs -0 shellcheck --severity=warning
```
