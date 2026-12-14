# FinovaBank

[![CI/CD Status](https://img.shields.io/github/actions/workflow/status/quantsingularity/FinovaBank/cicd.yml?branch=main&label=CI%2FCD&logo=github)](https://github.com/quantsingularity/FinovaBank/actions/workflows/cicd.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/QuantSingularity/FinovaBank/blob/main/LICENSE) [![Java 17](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)](https://github.com/QuantSingularity/FinovaBank/blob/main/code/backend) [![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://github.com/QuantSingularity/FinovaBank/blob/main/code/ml-services) [![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)](https://github.com/QuantSingularity/FinovaBank/blob/main/web-frontend)

FinovaBank is a digital banking platform built as a set of independently deployable services: a Eureka service registry, a Spring Cloud Gateway, and eight Spring Boot business services (auth, security, accounts, transactions, loans, savings goals, reporting, and notifications), paired with three Flask services for fraud scoring, risk assessment, and compliance. Every service is routed through the gateway under one `/api` surface and consumed by a React web dashboard and a React Native mobile app.

[![FinovaBank HomePage](https://github.com/QuantSingularity/FinovaBank/raw/main/docs/images/homepage.bmp)](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/images/homepage.bmp)

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Feature Status](#feature-status)
- [Technology Stack](#technology-stack)
- [Installation and Setup](#installation-and-setup)
- [Running the Stack](#running-the-stack)
- [API Surface](#api-surface)
- [Testing](#testing)
- [CI/CD Pipeline](#cicd-pipeline)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

## Overview

| Topic            | Summary                                                                                                                                                                                                                 |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Deployment model | Ten Java modules (Eureka server, API gateway, and eight Spring Boot services) and three Python/Flask services, giving 13 deployable services. The gateway routes 11 of them; Eureka and the gateway are infrastructure. |
| Scoring engines  | Fraud detection and risk scoring are deterministic, rule-based engines (weighted feature checks), not trained machine learning models.                                                                                  |
| Blockchain       | None. The repository has no Solidity contracts, no Hyperledger or Ethereum client libraries, and no web3 or ethers references in either frontend.                                                                       |
| Data layer       | PostgreSQL, with one database per service in `infrastructure/docker-compose.yml`. The root `docker-compose.yml` builds the services but expects you to supply your own PostgreSQL instances.                            |
| Testing          | JUnit and Spring Boot Test for the Java services, pytest for the ML services, and Jest for the web and mobile apps.                                                                                                     |
| CI/CD            | One GitHub Actions workflow with eight jobs covering formatting, the Java build and tests, ML services, web, mobile, docs, infrastructure, and scripts.                                                                 |

## Architecture

```mermaid
flowchart TD
    web["web-frontend<br/>React, TypeScript"]
    mobile["mobile-frontend<br/>React Native, Expo"]

    gw["api-gateway<br/>Spring Cloud Gateway"]
    eureka["eureka-server<br/>service registry"]

    subgraph java["Java services (Spring Boot)"]
        auth["auth-service"]
        accounts["account-management"]
        tx["transaction-service"]
        loans["loan-management"]
        savings["savings-goals"]
        reports["reporting"]
        notify["notification-service"]
        sec["security-service"]
    end

    subgraph ml["ML services (Flask)"]
        ai["ai-service"]
        risk["risk-assessment"]
        comp["compliance-service"]
    end

    pg[("PostgreSQL<br/>one database per service")]

    web -->|"HTTP, JSON"| gw
    mobile -->|"HTTP, JSON"| gw

    gw -->|"/api/auth"| auth
    gw -->|"/api/accounts"| accounts
    gw -->|"/api/transactions"| tx
    gw -->|"/api/loans"| loans
    gw -->|"/api/savings-goals"| savings
    gw -->|"/api/reports"| reports
    gw -->|"/api/notifications"| notify
    gw -->|"/api/security"| sec

    gw -->|"/api/ai"| ai
    gw -->|"/api/risk"| risk
    gw -->|"/api/compliance"| comp

    gw -.->|"looks up instances"| eureka
    java -.->|"register"| eureka
    java --> pg
```

| Connection                  | How it works                                                                                                      |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Clients to gateway          | The web and mobile apps send HTTP and JSON requests to the gateway, which is the only entry point                 |
| Gateway to Java services    | Path-prefix routing under `/api`; instances are resolved through Eureka and load balanced                         |
| Gateway to ML services      | Path-prefix routing to direct URIs; these services are not resolved through Eureka                                |
| Java services to Eureka     | Each Java service registers with `eureka-server`, and the gateway reads the registry                              |
| Java services to PostgreSQL | One database per service in `infrastructure/docker-compose.yml`; the root Compose file expects your own instances |

See [docs/architecture.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/architecture.md) for detail.

## Project Structure

| Path                 | Purpose                                                                                                                                                                                                                                             |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `code/backend`       | Maven multi-module build: `eureka-server`, `api-gateway`, `auth-service`, `security-service`, `account-management`, `transaction-service`, `loan-management`, `savings-goals`, `reporting`, `notification-service`, and shared config and resources |
| `code/ml-services`   | Three independent Flask services: `ai-service`, `risk-assessment`, and `compliance-service`                                                                                                                                                         |
| `web-frontend`       | React (TypeScript) dashboard                                                                                                                                                                                                                        |
| `mobile-frontend`    | React Native (Expo Router, TypeScript) app                                                                                                                                                                                                          |
| `infrastructure`     | Docker, Kubernetes, Terraform, Ansible, and monitoring configuration                                                                                                                                                                                |
| `scripts`            | `finovabank.sh` (build, start, stop, list, frontend) plus setup, database, deploy, test, and monitoring scripts                                                                                                                                     |
| `docs`               | Project documentation                                                                                                                                                                                                                               |
| `.github`            | CI/CD workflow and its documentation                                                                                                                                                                                                                |
| `docker-compose.yml` | Root Compose file that builds every Java and Python service from source                                                                                                                                                                             |
| `lint.sh`            | Repository lint helper                                                                                                                                                                                                                              |

## Feature Status

| Component                 | Status and details                                                                                                                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Registry and gateway**  | Eureka server and a Spring Cloud Gateway that routes 11 services under `/api`, using Eureka's load balancer for the Java services and direct URIs for the Python ones.                           |
| **Auth**                  | JWT issuance and validation in `auth-service` (JJWT). The default profile falls back to a hardcoded signing key when `JWT_SECRET` is unset, so set it in every shared or production environment. |
| **Core banking services** | Accounts, transactions, loans, savings goals, reporting, and notifications, each with its own controller, service layer, and JUnit suite.                                                        |
| **Security service**      | Encryption and authentication-flow utilities with their own tests, registered with Eureka. It has no REST controller of its own, so it is not reachable as an API in its own right.              |
| **Fraud detection**       | A deterministic, rule-based scoring engine in `ai-service`: transaction features are extracted and combined into a weighted risk score. It is not a trained classifier.                          |
| **Risk and compliance**   | Two further Flask services routed through the gateway (`/api/risk`, `/api/compliance`), covering risk scoring, audit logging, and compliance reporting.                                          |
| **Web dashboard**         | React and TypeScript with Material-UI, Chart.js and react-chartjs-2, and axios. Covers core banking, AI insights, and authentication screens.                                                    |
| **Mobile app**            | React Native (Expo Router, TypeScript) covering the same core areas.                                                                                                                             |

## Technology Stack

| Area                     | Technology                                                                |
| ------------------------ | ------------------------------------------------------------------------- |
| Backend services         | Java 17, Spring Boot 2.7.14, Spring Cloud, Maven (multi-module)           |
| Service discovery        | Netflix Eureka                                                            |
| API gateway              | Spring Cloud Gateway                                                      |
| Auth                     | JJWT (JSON Web Tokens)                                                    |
| Data layer               | PostgreSQL                                                                |
| AI, risk, and compliance | Python 3.11+, Flask                                                       |
| Web frontend             | React 18, TypeScript, Material-UI, Chart.js, react-chartjs-2, axios       |
| Mobile frontend          | React Native, Expo Router, TypeScript                                     |
| Infrastructure           | Docker, Docker Compose, Kubernetes, Terraform, Ansible                    |
| Monitoring               | Prometheus, Grafana                                                       |
| CI/CD                    | GitHub Actions                                                            |
| Testing                  | JUnit and Spring Boot Test (Java), pytest (Python), Jest (web and mobile) |

## Installation and Setup

Prerequisites: Java 17 and Maven, Node.js and npm, Python 3.11+, and Docker.

```bash
git clone https://github.com/quantsingularity/FinovaBank.git
cd FinovaBank

# Java backend
cd code/backend
./mvnw install
cd ../..

# ML services (each has its own requirements.txt)
for svc in code/ml-services/*/; do
  if [ -f "${svc}requirements.txt" ]; then
    pip install -r "${svc}requirements.txt"
  fi
done

# Web frontend
cd web-frontend && npm install && cd ..

# Mobile frontend
cd mobile-frontend && npm install && cd ..
```

For an automated setup:

```bash
git clone https://github.com/quantsingularity/FinovaBank.git
cd FinovaBank
./scripts/finovabank_setup.sh
./scripts/finovabank.sh build
```

Environment-specific instructions are in [docs/INSTALLATION.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/INSTALLATION.md).

## Running the Stack

```bash
# Full local stack, building every Java and Python service from source
# (Docker required; point each service at your own PostgreSQL instance,
# because this file does not provision one)
docker-compose up -d

# Or run the Java services with the project script
./scripts/finovabank.sh build
./scripts/finovabank.sh start                       # or: start transaction-service
./scripts/finovabank.sh list                        # PIDs and status
./scripts/finovabank.sh frontend                    # web and mobile frontends

# Web dashboard (from web-frontend)
npm start

# Mobile app (from mobile-frontend)
npm start
```

For a production-style stack with per-service PostgreSQL containers and pre-built images, use `infrastructure/docker-compose.yml`. See [docs/USAGE.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/USAGE.md) and [docs/CONFIGURATION.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/CONFIGURATION.md).

## API Surface

Every request goes through the gateway at `http://localhost:8080/api`. Full request and response shapes are in [docs/API.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/API.md).

| Group                                  | Prefix               | Backing service                           |
| -------------------------------------- | -------------------- | ----------------------------------------- |
| Auth                                   | `/api/auth`          | `auth-service` (Java)                     |
| Accounts                               | `/api/accounts`      | `account-management` (Java)               |
| Transactions                           | `/api/transactions`  | `transaction-service` (Java)              |
| Loans                                  | `/api/loans`         | `loan-management` (Java)                  |
| Savings goals                          | `/api/savings-goals` | `savings-goals` (Java)                    |
| Reports                                | `/api/reports`       | `reporting` (Java)                        |
| Notifications                          | `/api/notifications` | `notification-service` (Java)             |
| Security                               | `/api/security`      | `security-service` (Java, utilities only) |
| AI (fraud, recommendations, analytics) | `/api/ai`            | `ai-service` (Python/Flask)               |
| Risk                                   | `/api/risk`          | `risk-assessment` (Python/Flask)          |
| Compliance                             | `/api/compliance`    | `compliance-service` (Python/Flask)       |

## Testing

| Suite         | Directory                               | Run locally                    |
| ------------- | --------------------------------------- | ------------------------------ |
| Java services | `code/backend`                          | `./mvnw test`                  |
| ML services   | Each directory under `code/ml-services` | `pytest`                       |
| Web           | `web-frontend`                          | `npm test`                     |
| Mobile        | `mobile-frontend`                       | `npm test`                     |
| Everything    | Repository root                         | `./scripts/finovabank_test.sh` |

Run each command from the directory shown. The Java services carry 39 JUnit test files (1 to 5 per service), each ML service has its own pytest suite, the web dashboard has 18 test files, and the mobile app has 1. See [CI/CD Pipeline](#cicd-pipeline) for what runs automatically.

## CI/CD Pipeline

GitHub Actions (`.github/workflows/cicd.yml`) runs on push, pull request, and manual dispatch. Every job after the first depends on **Code Quality Checks**, so the other seven run in parallel once formatting passes.

| #   | Job                           | Depends on          | What it does                                                                                                                                                             |
| --- | ----------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Code Quality Checks           | None                | Formatter checks across the repository                                                                                                                                   |
| 2   | Backend Build & Test          | Code Quality Checks | Builds all Java services with Maven, runs the JUnit test suites, publishes a test report, and uploads the built JARs as an artifact                                      |
| 3   | ML Services Test & Validation | Code Quality Checks | Installs each service's requirements, byte-compiles the sources, and runs the pytest suites for `ai-service`, `risk-assessment`, and `compliance-service`                |
| 4   | Web-Frontend Build & Test     | Code Quality Checks | Installs locked dependencies, runs the Jest suite, builds the production bundle, and uploads the build artifact                                                          |
| 5   | Mobile-Frontend Build & Test  | Code Quality Checks | Installs locked dependencies, runs the Jest suite, and builds the Expo production bundle                                                                                 |
| 6   | Docs Validation               | Code Quality Checks | markdownlint, offline link and anchor checks, syntax checks for fenced code blocks, docs index and `docs/CLI.md` consistency checks, and an advisory external link check |
| 7   | Infrastructure Validation     | Code Quality Checks | Terraform fmt, validate, and TFLint; Ansible syntax and lint checks; Kubernetes manifest schema validation; yamllint; Compose config; hadolint; hard-coded secret scan   |
| 8   | Scripts Validation            | Code Quality Checks | ShellCheck, syntax and shebang checks, executable-bit checks, and `--help` smoke tests for the helper scripts                                                            |

The step-by-step breakdown of each job is in [.github/readme/README.md](https://github.com/QuantSingularity/FinovaBank/blob/main/.github/readme/README.md).

## Documentation

| Document                                                                                                    | Contents                               |
| ----------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [docs/README.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/README.md)                   | Documentation index                    |
| [docs/architecture.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/architecture.md)       | System architecture                    |
| [docs/API.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/API.md)                         | REST API reference                     |
| [docs/INSTALLATION.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/INSTALLATION.md)       | Setup for all components               |
| [docs/CONFIGURATION.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/CONFIGURATION.md)     | Environment variables and config       |
| [docs/USAGE.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/USAGE.md)                     | Running and using the platform         |
| [docs/CLI.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/CLI.md)                         | Helper scripts reference               |
| [docs/FEATURE_MATRIX.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/FEATURE_MATRIX.md)   | Feature status, implemented vs planned |
| [docs/TROUBLESHOOTING.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/TROUBLESHOOTING.md) | Common issues and fixes                |
| [docs/CONTRIBUTING.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/CONTRIBUTING.md)       | Contribution guide                     |
| [docs/examples/](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/examples)                    | Worked examples                        |

## Contributing

See [docs/CONTRIBUTING.md](https://github.com/QuantSingularity/FinovaBank/blob/main/docs/CONTRIBUTING.md).

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/QuantSingularity/FinovaBank/blob/main/LICENSE) file for details.
