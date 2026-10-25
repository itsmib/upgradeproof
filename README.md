# UpgradeProof

UpgradeProof is an open-source tool for detecting behavioral regressions introduced by software upgrades.

It replays HTTP requests against different versions of an application, compares their responses, and produces reports highlighting behavioral differences.

## Tech Stack

- Java 21
- Spring Boot 3
- Maven (Multi-module)
- PostgreSQL
- Flyway
- Docker
- GitHub Actions

## Project Structure

- `api`: REST API and application entry point
- `worker`: HTTP replay and comparison engine
- `common`: Shared domain models and contracts

## Getting Started

### Prerequisites

- Java 21
- Maven 3.9+

### Build

```bash
mvn clean verify