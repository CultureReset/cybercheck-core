# cybercheck-core

**What it is.** A small Postgres schema repo: 2 migration files, 1 test script and a CI workflow. It is an earlier design for CyberCheck's "platform records": which organizations and businesses exist, who or what can act for them, and which products each business has installed. There is no service and no screen.

**What it does.** `migrations/` creates a `core` schema with 16 tables and strict constraints. `tests/run_tests.sh` rebuilds a database, loads the migrations and checks that bad rows are rejected and good rows accepted.

**Status.** Earlier attempt, kept as a snapshot (the old README says it is "not part of Ghost"). Last real change was 2026-08-26 (4 feature commits); the 2026-09-29 commits only touched the README. I ran the tests against a local Postgres 16: 30 passed, 0 failed.

## Where it fits

Part of the CyberCheck side (the private business network) and the app-store idea. The old README says the "what each business has installed" role has since moved to `store_installs` and `store_grants` in `gcr-api-clean`, with `cybercheck-marketplace` as the catalog and `cybercheck-data-schema` and `cybercheck-identity` owning canonical facts and human identity. I did not check those repos. The node, device and agent tables echo the Ghost box idea (a "box" node kind, a physical Android device that must be attached to a node), but the repo has nothing about approvals, SMS, Paperclip or Jarvis.

## How it works

1. `migrations/001_platform.sql` creates schema `core`, two domains (`contract_id`: lowercase dotted or dashed ids; `semver`), and the tenancy and install tables.
2. A business holds installations. Each `installations` row pins a copy of the manifest it was installed with (`pinned_manifest`), so a later catalog change cannot widen what a running install may do.
3. A partial unique index `installations_one_live_per_product` allows one live install per business and product, while uninstalled rows stay as history so a product can be reinstalled. Check constraints force `installed_at` on installed rows, `failure_reason` on failed rows and `uninstalled_at` on uninstalled rows.
4. `migrations/002_identity.sql` adds `agents`, `nodes`, `node_capabilities`, `devices` and `actors`, plus `workspaces.device_id`. The `actors` table has one row per acting identity (user, agent or system); a check constraint makes sure the kind and its id columns agree. An online node must have a heartbeat, a revoked agent must have a timestamp, a physical Android device must have a node.
5. Secrets are never stored: `workspaces` keep only `external_reference` and `secret_reference` pointers.

## What's inside

| Path | Contents |
|---|---|
| `migrations/001_platform.sql` (164 lines) | `organizations`, `org_members`, `businesses`, `workspaces`, `products`, `product_versions`, `installations`, `installation_permissions`, `installation_surfaces`, `installation_bindings`, `service_registrations` |
| `migrations/002_identity.sql` (110 lines) | `agents`, `nodes`, `node_capabilities`, `devices`, `actors` |
| `tests/run_tests.sh` | rebuilds `$TEST_DB` (default `core_test`), seeds a sample organization "culturereset", business "coastal-grill" and product "qr-menu", then runs 30 expect-ok and expect-fail cases |
| `.github/workflows/` | CI that runs the tests against a Postgres 16 service on push to `cybercheck-main` and on pull requests |
| `LICENSE` | proprietary, all rights reserved |

## Run / deploy

```bash
createdb core_test
TEST_DB=core_test ./tests/run_tests.sh   # needs psql, createdb, dropdb on PATH
```

Nothing is deployed. The script uses the standard `PG*` variables and `TEST_DB`. Note that the script drops and recreates the named database.

## Last month

No commits since 2026-11-07. History: 2026-08-26 four feature commits (a Frappe-based control-plane app with an install-state model, then the universal schema as DocTypes, then replacing the Frappe app with Postgres platform records, then the agent/node/device/actor identities); 2026-09-29 four README-only commits. Other branches (not read): `claude/review-codebase-zips-hck9hd` (has 4 commits not in the work branch), `claude/repo-code-analysis-y4n1k7`, `ci/woodpecker`, `docs/product-readme`, `docs/repository-readme-overview`. The default branch is `cybercheck-main`.

## Gaps and risks

- No application code: nothing reads or writes these tables. The schema is not wired into any service here.
- Probably superseded by `store_installs` and `store_grants` in `gcr-api-clean` (per the old README).
- The earlier Frappe entity model (28 business entities) is only recoverable from git history at commit `f65a04d`.
- The old README said "30 cases"; the script has 30 passing checks, consistent with that.
- The CI workflow has a throwaway local `postgres` password for the service container only. No other secrets found.
