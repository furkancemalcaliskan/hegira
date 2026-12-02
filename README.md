> **Project archived**
>
> I started Hegira to build an all-in-one framework for Rust, and I learned a lot along
> the way. With the announcement of Laravel for Rust, I’ve decided to archive Hegira
> and put my energy into supporting existing projects in the Rust ecosystem.
> [Laravel for Rust on GitHub](https://github.com/laravel/rust)
>
> Thanks for everything!

<p align="center">
  <img src="assets/branding/hegira-logo.png" width="320" alt="Hegira logo">
</p>

<h1 align="center">Hegira</h1>

<p align="center"><strong>Your destination. A proven path.</strong></p>

<p align="center">
  An opinionated full-stack application framework for the journey from idea to production.
</p>

Hegira is a production-oriented, opinionated full-stack application framework built around
Axum, Leptos, SQLx, an ABP-inspired layered architecture, and DDD-oriented layers. It provides
reusable framework packages, an official Identity module, a canonical layered application
template, and a source-runnable CLI. Authentication, authorization, persistence, observability,
background work, deployment, and security are approached through sensible defaults and explicit
conventions.

The product and its destination remain yours. Hegira provides a proven path through recurring
architectural and infrastructure decisions so that development can focus on the application
itself rather than rebuilding the same foundation.

## The Hegira Philosophy

Every application begins as a journey into uncertain territory. Before developers can build
what makes their product unique, they must repeatedly solve the same problems: architecture,
authentication, authorization, persistence, observability, background work, deployment, and
security.

Hegira exists so that this journey does not have to begin from an empty map.

Its philosophy is inspired by the caravan: a group of travelers following a route shaped by
accumulated experience. A caravan does not choose the travelers' destination, nor does it
prevent them from taking another path. It carries shared knowledge, reduces avoidable risk,
and allows each traveler to focus on the purpose of the journey rather than the mechanics of
survival.

Hegira applies the same principle to software development. It provides a production-oriented
path, sensible defaults, and explicit conventions for recurring architectural decisions. These
conventions are guides, not walls. Applications remain free to evolve, replace components, and
leave the established path whenever their requirements demand it.

The destination belongs to the developer. Hegira simply makes the road clearer.

**Your destination. A proven path.**

## Stack

- Axum HTTP API and middleware
- Leptos SSR with client hydration
- SQLx with PostgreSQL and SQLite adapters
- ABP-inspired layered architecture with DDD-oriented domain and application layers
- RBAC, audit logging, OAuth, TOTP, and secure web sessions
- Durable jobs, scheduler, health checks, metrics, and tracing
- Single-process or separated web/worker deployment

The canonical application template supports a containers-free SQLite development profile and
a PostgreSQL deployment profile. Redis, Meilisearch, S3, SMTP, Prometheus, and OpenTelemetry
remain optional compile-time capabilities.

## Repository Model

Hegira separates reusable framework code from official modules and generated application
ownership:

| Surface | Responsibility |
|---|---|
| `crates/` | Application-independent framework primitives, application-manifest contract, providers, and runtime support |
| `modules/identity/` | Canonical source for the official layered Identity module and its SQLx, Axum, and Leptos adapters |
| `templates/applications/layered/` | Workspace-external recommended Identity-enabled layered application source |
| `templates/applications/layered-minimal/` | Explicit module-free server, Leptos, provider, configuration, and deployment variant built on the same layered base |
| `templates/package.toml` | Versioned canonical component-package identity, framework compatibility, component graph, and source digest |
| `templates/components/` | Typed data-only manifests for canonical rendering and trusted additive component contributions |
| `tools/application_mutator/` | Typed additive component and general change plans, canonical file ownership, controlled Cargo/Rust/TOML integration, and failure-safe publication for coordinated existing-application changes |
| `tools/hegira_cli/` | Source-runnable creation, inspection, direct-upgrade readiness/preview/apply, additive component installation, layered resource and migration generation; public application dev/check/test/build previews and explicitly trusted Linux execution, backed by typed operation planning and process-lifecycle libraries |
| `tools/resource_generator/` | Typed layered resource specifications plus inward-layer, provider-specific SQLx persistence, explicit Axum/OpenAPI and Leptos UI composition, and append-only migration planning |
| `tools/template_renderer/` | Reusable deterministic render core with no-follow, digest-verified package-source loading and a separate disposable repository-validation adapter; it is not a public CLI |
| `tools/upgrade_test_support/` | Test-only authenticated access to immutable, content-addressed released-application baselines |
| `test-fixtures/application-baselines/` | Closed released-source baseline data for deterministic offline application-upgrade tests |

The canonical rendered application is an independent Cargo workspace, consumes framework
packages from a pinned release source, and records its generation identity, installed
composition, and selected adapters in a validated `hegira.toml`. Runtime configuration and
secrets remain outside that manifest. Its generated-once README and architecture,
development, and ownership guides describe the selected application and remain
under the application owner's control after installation and upgrades.
Its canonical `AGENTS.md` supplies the same working contract for humans and
agents, with thin Claude/Cursor adapters and owner-controlled contribution policy.
Generated-once repository/PR policy scripts, configuration, and a read-only GitHub
workflow validate application conventions; remote hosting and protection setup
remain explicit application-owner actions.
The generated `quality` workflow checks formatting, architecture, selected-provider
native/WASM compilation, tests, release output, disposable database startup, and
Rust/frontend supply-chain policy. It uses explicitly bounded CLI-owned validation
output and a stable aggregate that requires every constituent to succeed.
The canonical package locks its source inputs with a
deterministic SHA-256 digest so repository-local or untracked files cannot silently enter
generated output. Package and framework identity, declared paths, regular-file types, and the
opened package root are verified before those snapshot bytes become render input. Releases remain
source-only; the CLI is not distributed through crates.io or as a standalone
executable. Keep the source tree available when running the source-built CLI.

The source-runnable CLI can create the canonical layered application non-interactively with
explicit, automation-friendly inputs:

```sh
cargo run --locked -p hegira_cli -- --help
cargo run --locked -p hegira_cli -- new my-application \
  --destination ../my-application
```

See [Building and invoking the CLI](docs/getting-started.md#build-and-invoke-the-cli)
for source requirements and the distinction between released and unreleased generation inputs.

Run `cargo run --locked -p hegira_cli -- new` in an interactive terminal for a guided workflow.
The prompts show the implemented choices and defaults, summarize the resulting application, and
ask for confirmation before any files are written. Non-interactive terminals never wait for
prompt input and require the application name and destination explicitly.
Supplying both inputs skips prompts and confirmation. SQLite/PostgreSQL and
Leptos are supported for application creation. Identity remains the recommended
default composition; an explicit module-free `minimal` composition is also
available. The
CLI also generates complete layered resources and application-owned migration
scaffolds and applies explicitly reviewed, authenticated direct upgrades. It does
not provide module management, arbitrary source merging, or unattended upgrades.

Its stable process outcomes are success (`0`), internal error (`1`), usage
error (`2`), validation error (`3`), and conflict (`4`). Human-readable help
and version output use standard output; diagnostics use standard error except
typed upgrade assessments and execution results, and JSON operation/artifact
reports, which use standard output even when unsuccessful.

Choose the appropriate source, execution or maintenance command using the
[application workflow table](docs/getting-started.md#choose-an-application-workflow).
Application source changes, trusted process execution, database migration and
deployment are separate decisions. Read the [tool and application trust boundary](SECURITY.md#local-tool-and-application-trust)
before executing an application or sharing raw child output.

`hegira doctor --operation check` diagnoses an operation's application files
and declared prerequisites without running it. Narrow native tool-version
probes require explicit `--probe-tools` and trusted tool selections; no
application hook, frontend script, installation, or provider connection is
performed. See [Operation diagnostics](docs/getting-started.md#diagnose-operation-prerequisites).

Use `hegira check --dry-run` or `hegira test --dry-run` to inspect the current
application's locked native/provider and hydration steps. Execution requires
`--execute --trust-application`, an absolute `--cargo` selection, and explicit
`--tool-directory` entries. It runs trusted code, not a sandbox; ignored database
tests are never selected. See [Application checks and tests](docs/getting-started.md#check-and-test-an-application)
for trust, output, and prerequisite boundaries.

`hegira dev --dry-run` reviews the provider-correct localhost development plan.
Explicit Linux execution additionally selects a lock-matched `--wasm-bindgen`
and verifies installed Rust/WASM, Cargo Leptos, Node, and Tailwind prerequisites
before delegating foreground watch/serve. Startup can migrate, seed, and access
configured dependencies; review the intended development database first.
No tools are automatically installed. See [Application development](docs/getting-started.md#develop-an-application)
for the command and trust boundaries.

`hegira build --release --dry-run` reviews a selected-provider application
production-bundle build. Explicit Linux execution verifies frontend tools,
including Binaryen `wasm-opt` 123, and selects a separately claimed
release-output area, leaving ordinary developer Cargo output alone. It reports
verified native/server and browser artifact locations without starting or
deploying an application. See [Application release builds](docs/getting-started.md#build-an-application-release-bundle).
Framework releases remain source-only.

`hegira artifacts status` reports local application output ownership and disk
usage on Linux, with `--json` for schema-1 automation. It separates developer
output from validated CLI release output, observes active operations, and
performs no build, claim, or cleanup. Explicit `--validation-cache` on
check/test/release builds selects separately claimed disposable output with a
configurable 64 GiB default budget, pre/post enforcement and inactive LRU
reclamation. `artifacts cache-status` reports that lifecycle; `artifacts prune`
requires a preview or explicit execution selection. Ordinary developer/watch
and release-bundle output remain uncapped. See [Application artifact usage](docs/getting-started.md#inspect-application-artifact-usage)
for measurements, exclusions, and partial results.

`hegira db status --profile sqlite --dry-run` reviews read-only database
inspection; `db migrate` reviews explicit forward migration. Linux execution
requires reviewed application/toolchain trust and delegates to the application-owned
`app_database` binary, not a CLI SQL engine. Production migration additionally
requires `--approve-production-migration`. Neither command provisions a database,
seeds Identity, or starts HTTP. See [Application database operations](docs/getting-started.md#operate-an-application-database)
for target selection, safe reports, and SQLite WAL coordination.

## Quick Start

Create the default layered application with SQLite, Leptos, and the official Identity
component. Generation writes files only; it does not install tools, run migrations, initialize
Git, or execute generated code:

```sh
cargo run --locked -p hegira_cli -- new my-application \
  --destination ../my-application
cd ../my-application
```

Pass `--database postgres` to make PostgreSQL the generated application's selected and default
database adapter. `--client leptos` and `--composition identity` may be supplied explicitly for
automation. Use `--composition minimal` only for a layered application without
an installed authentication or authorization module; protected resource
generation remains unavailable in that state.

Use a new destination under an existing real parent directory. Existing entries
are never overwritten. See [Getting started](docs/getting-started.md) for identity,
path, and safe-publication platform requirements.

Install the pinned Cargo Leptos release, the lockfile-matched WebAssembly
binding tool, and frontend dependencies:

```sh
rustup target add wasm32-unknown-unknown
cargo install --locked cargo-leptos --version 0.3.7
tool_bin=$(sh scripts/prepare-wasm-bindgen.sh install Cargo.lock target/hegira-tools/wasm-bindgen/bin)
export PATH="$tool_bin:$PATH"
npm ci --prefix apps/web/src
```

Start with SQLite and no external services:

```sh
APP_ENV=sqlite cargo leptos watch -p app_server \
  --bin-features ssr,db-sqlite --lib-features hydrate \
  --bin-cargo-args=--locked --lib-cargo-args=--locked
```

Open `http://127.0.0.1:3000`. The SQLite profile seeds the development admin
configured in the generated application's `config/sqlite.yaml`. Development startup owns its
SQLite database creation, migrations, and configured seed behavior.

Inspect the application identity, selected adapters, framework release, and
mutation compatibility without changing any files:

```sh
cargo run --locked --manifest-path /path/to/hegira/Cargo.toml \
  -p hegira_cli -- inspect
```

Run the command from anywhere below the application root, or pass
`--application-root <path>` explicitly. Add `--json` for the deterministic,
versioned machine-readable contract. See [Inspecting an existing application](docs/getting-started.md#inspect-an-existing-application)
for discovery, compatibility, and safety behavior.

Use `upgrade status` (optionally `--json`) to assess the authenticated direct
upgrade target, and `upgrade --dry-run` to review its content-redacted plan
without changing application source. After review, `upgrade` applies one
supported direct transition through the atomic mutation boundary. See
[Upgrade readiness](docs/getting-started.md#assess-application-upgrade-readiness)
for supported release states, recovery checks, and process outcomes.

The bundled transition supports v0.7.0 → v0.8.0 for default, minimal, and
Identity-added applications with either supported database. It edits
`Cargo.toml`, `Cargo.lock`, and `hegira.toml` and creates only the absent
`crates/infrastructure/src/database_operations.rs`; customized managed files fail
closed rather than being merged. Application-owned product code, generated-once
scaffolding, and immutable migration history are preserved. Review the
[ownership contract](docs/getting-started.md#generated-ownership-and-hegiratoml),
[post-upgrade checks](docs/getting-started.md#after-an-application-upgrade), and
[conflict and recovery guidance](docs/getting-started.md#resolve-upgrade-conflicts-and-recovery)
before applying a transition. Source upgrade does not execute database migrations
or deploy the application. The new operation source remains unregistered until
the owner completes the [manual database integration](docs/getting-started.md#adopt-database-operations-after-a-source-upgrade).

From a generated application, create an append-only migration scaffold for
the database adapter selected in `hegira.toml`:

```sh
cargo run --locked --manifest-path /path/to/hegira/Cargo.toml \
  -p hegira_cli -- generate migration add_orders
```

Use `--dry-run` to review the same content-redacted change plan that apply
publishes, or `--json` for deterministic machine-readable output. The command
writes a provider-specific SQL scaffold under
`crates/infrastructure/migrations/` and advances its private generator state;
it never connects to a database, runs a migration, or edits historical files.
Replace `/path/to/hegira` with the framework source checkout or release archive
used to run the source-only CLI. See [Getting started](docs/getting-started.md#generate-an-application-migration)
for identity, conflict, and publication details.

Generate one explicitly typed resource across the Domain, Application
Contracts, Application, selected SQLx, Axum/OpenAPI, and selected Leptos
surfaces with one atomic plan:

```sh
cargo run --locked --manifest-path /path/to/hegira/Cargo.toml \
  -p hegira_cli -- generate resource Order \
  --field name:string --field fulfilled_at:datetime?
```

Use `--plural <NAME>` for an irregular plural. The command reports the manual
migration and validation steps after publication; it does not execute them.

New Leptos resource lists include 50-row pagination, navigation and refresh with
record counts. Application services retain authorization before repository
access; UI permission gates do not replace it. Existing customized pages are
preserved. See [resource generation](docs/getting-started.md#generate-a-layered-resource)
for supported fields, provider selection and pagination behavior.

## Documentation

- [Getting started](docs/getting-started.md)
- [Architecture](docs/architecture.md)
- [Configuration](docs/configuration.md)
- [Deployment](docs/deployment.md)
- [Operations](docs/operations.md)
- [Maintainer workflow](docs/maintainers.md)
- [Contribution policy](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [Changelog](CHANGELOG.md)

## Quality Gate

Validate repository governance and workspace dependency boundaries:

```sh
sh scripts/repository-policy.sh
```

Run the aggregate backend gate for framework, official-module, template, and
source-runnable CLI ownership:

```sh
sh scripts/backend-check.sh
```

Audit both canonical frontend lockfiles, including build dependencies:

```sh
sh scripts/frontend-check.sh
```

This gate also runs in the existing supply-chain and release validation jobs.

Validate CLI-generated and resource-mutated SQLite and PostgreSQL
applications, including their fresh and upgrade migration paths, production
image, and HTTP contract, with disposable Docker state:

```sh
sh scripts/generated-application-check.sh
```

Repository-owned validation builds use stable workspaces and automatically
bounded LRU caches under `target/validation/`. Inspect ownership and usage,
preview budget reclamation, or remove only those caches without touching normal
`target/debug` development output:

```sh
sh scripts/clean-validation-cache.sh --status
sh scripts/clean-validation-cache.sh --prune-dry-run
sh scripts/clean-validation-cache.sh --prune
sh scripts/clean-validation-cache.sh --dry-run
sh scripts/clean-validation-cache.sh
```

The CI official-module job sets `WITH_IGNORED_DB_TESTS=true` and supplies a
disposable PostgreSQL database. The generated-application lifecycle matrix is
the sole owner of application database, provider, upgrade, container,
hydration, and HTTP integration coverage. Its isolated default and
Identity-added cells and released-upgrade default, minimal, and Identity-added
cells run in parallel while the stable `quality` result waits for all five.
The default cell also validates fresh minimal applications with both providers.
Each upgrade cell checks unchanged public release locks before local staging and
validates both providers through the public v0.7.0-to-v0.8.0 workflow, explicit
database status/approved migration, preserved history/data, and production behavior.

PostgreSQL tests marked `ignored` require a disposable `DATABASE_URL` because
they reset the target database.

## Integration Workflow

`develop` is the integration branch for milestone work and `main` contains
release-ready history. Create issue branches from `develop`, open pull requests
back to `develop`, and promote a verified milestone from `develop` to `main`
through a pull request before tagging a release.

The repository validation workflow runs for pull requests targeting `develop`
or `main`, post-merge pushes to those branches, and explicit manual dispatches.
It separates framework, official-module, tooling, generated-application,
capability-matrix, and supply-chain responsibilities. Every capability-matrix
entry renders and compiles the canonical application as an external framework
consumer. The stable `quality`
status succeeds only when every repository ownership gate passes. Plain
feature-branch pushes do not run these gates unless they update an open pull
request. Superseded runs for the same pull request or integration ref are
cancelled.

Release automation publishes source-first GitHub Releases only for stable
`vMAJOR.MINOR.PATCH` tags. GitHub provides the source archives, and the
source-scoped SPDX SBOM is the only custom release asset. Release automation validates the
framework, official modules, rendering tooling, and generated application; it does not publish
an executable, crate, CLI package, container image, preview application, public URL, or GitHub
Environment. Immutable GitHub Releases receive GitHub's automatic release attestation. See
the [maintainer workflow](docs/maintainers.md) for the complete trigger and
release contract.

## Project Policy

This project is published as open-source software, but external code
contributions are not currently accepted unless explicitly requested or
approved by the maintainer. See [CONTRIBUTING.md](CONTRIBUTING.md) for the
current policy. Security vulnerabilities should be reported privately
according to [SECURITY.md](SECURITY.md).

## License

[Apache 2.0](LICENSE.txt)
