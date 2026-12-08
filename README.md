# ApexFleet GT

**ApexFleet GT** is an internal Global Motorsport Fleet & Financial Management Platform for operating an international fleet of GT3 rental cars.

The platform is intended to help staff manage vehicles, racing circuits, individual customers, rentals, maintenance, logistics and operational finances. It is an internal business system, not a public self-service rental marketplace.

## Product scope

The planned MVP covers:

- Fleet and circuit management
- Individual customer records
- Rental operations and availability control
- Payments, outstanding balances and expenses
- Maintenance eligibility and service history
- Operational dashboards and reports

Public self-service booking, payment gateway integration, live GPS/telemetry, full statutory accounting and microservices are outside the initial MVP.

## Technology direction

| Area | Technology |
|---|---|
| Backend | ASP.NET Core Web API, C# |
| Frontend | Next.js, React, TypeScript |
| Database | PostgreSQL |
| Data access | Entity Framework Core, Npgsql |
| Testing | xUnit and integration tests against PostgreSQL |
| CI | GitHub Actions |

The backend will start as a modular monolith with clear project boundaries. We will avoid premature microservices and keep business rules on the server.

## Repository layout

The intended top-level structure is:

```text
backend/       ASP.NET Core solution and tests
frontend/      Next.js application
docs/          Product, architecture and decision records
.github/       Issue templates and GitHub Actions workflows
```

The folders will be introduced as their corresponding implementation tasks are completed.

## Development status

The repository is in the foundation phase. The implementation plan is tracked in [GitHub Issues](https://github.com/PotatoHakers/ApexFleet-GT/issues), with the overall scope recorded in the [project roadmap](https://github.com/PotatoHakers/ApexFleet-GT/issues/1).

## Getting started

Local setup instructions will be added as the backend, frontend and PostgreSQL development environment are introduced.

Planned prerequisites:

- Visual Studio with the ASP.NET and web development workloads
- A supported .NET SDK (the exact version will be pinned with the solution)
- Node.js (the supported version will be documented with the frontend)
- Docker Desktop or another Docker Engine-compatible runtime for PostgreSQL

Do not commit credentials, connection strings containing secrets, local environment files or machine-specific configuration.

## Contributing and workflow

All work should be tracked by a GitHub Issue.

1. Select or create an Issue with a clear objective and acceptance criteria.
2. Create a short-lived branch from `main`.
3. Use a branch name that includes the Issue number:
   - `feat/123-short-description`
   - `fix/123-short-description`
   - `chore/123-short-description`
   - `docs/123-short-description`
4. Make focused commits using Conventional Commit-style prefixes:
   - `feat:` new functionality
   - `fix:` bug fix
   - `docs:` documentation
   - `test:` tests
   - `refactor:` code restructuring without behavior change
   - `build:` build and dependency configuration
   - `ci:` continuous integration
   - `chore:` maintenance work
5. Open a Pull Request targeting `main`, link the Issue (for example, `Closes #123`) and describe the change, design decisions and validation performed.
6. Review the diff and ensure required checks pass before merging.

Keep `main` in a releasable state. Prefer small, reviewable Pull Requests over large batches of unrelated changes.

## Engineering principles

- Validate important business rules on the server.
- Protect booking integrity against concurrent requests.
- Store timestamps as UTC instants and retain IANA time zones for circuit-local display.
- Store money using decimal precision and an explicit ISO 4217 currency.
- Never combine unlike currencies without an explicit conversion policy.
- Preserve operational and financial history; use cancellation, reversal or archival rather than silent deletion.
- Never commit secrets. Use local environment configuration and the repository's secret-management facilities for automation.

## License

No open-source license has been selected. Unless a license is added, the repository should be treated as "all rights reserved".
