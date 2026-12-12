# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-chart Helm repository deploying [Home Assistant](https://www.home-assistant.io/) to Kubernetes, backed by an **external** PostgreSQL. The chart handles DB bootstrapping, optional templated `configuration.yaml` generation, HACS install, and an optional nginx WebDAV sidecar authenticated against Home Assistant's own API.

## Commands

Enter the dev shell first — it provides `helm`, `kubectl`, `helm-unittest`, `minikube`, etc. (`nixs` is the user's alias for `nix-shell`):

```bash
nixs                       # or: nix-shell

helm unittest .            # run all unit tests (tests/*_test.yaml)
helm unittest . -f tests/dav_test.yaml   # run a single test suite
helm lint .                # lint the chart
helm template test .       # render all templates with default values
helm template test . --set dav.enabled=true   # render with overrides
```

CI (`.github/workflows/validate-chart.yaml`) runs four jobs: `ct lint` (chart-testing), `helm unittest`, template rendering across a value matrix, and a full `helm install` into a kind cluster. Note CI still calls `helm dependency build`, which is now a no-op (see below).

## Architecture

**No chart dependencies.** PostgreSQL is *always* supplied externally. The Bitnami `postgresql` subchart was removed in 0.3.0 (its `helm dependency build` was hitting docker.io rate limits in Argo even when disabled). Consequently:
- `Chart.yaml` declares no `dependencies:`.
- `postgresql.enabled` in `values.yaml` is effectively vestigial — no subchart renders. Real deployments use `externalPostgres.*` and set `postgresql.enabled: false`.
- When `externalPostgres.host` is unset, DB connection defaults derive from `<release>-postgresql` (host + secret name) and `postgres`/`postgres-password` — a convention matching an externally-managed Bitnami/Zalando-style release, *not* a bundled one.

**Everything of substance lives in `templates/deployment.yaml`.** The other templates (`service`, `ingress`, `pvc`, `configmap-nginx`) are thin. The deployment orchestrates a chain of init containers that run in order:
1. `wait-for-db` — `pg_isready` loop against the external Postgres.
2. `create-ha-db-if-missing` — `CREATE DATABASE` if the target DB doesn't exist. Uses `bitnami/postgresql:17` for the `psql` client.
3. `generate-config` *(if `configGeneration.enabled`)* — writes `/config/configuration.yaml` into an in-memory `emptyDir`, splicing in `.Values.haconfig`, the `recorder:` block (db_url + `.Values.database.exclude`), and `purge_keep_days`. Mounted read-only over the persistent config via `subPath`.
4. `bootstrap-configs-if-needed` — seeds empty `automations.yaml`/`scripts.yaml`/`scenes.yaml` on first run.
5. `bootstrap-hacs-if-needed` *(if `hacs`)* — downloads HACS via `get.hacs.xyz` into `custom_components/`.

**Two storage layers:**
- `persist-configs` PVC (`pvc.yaml`, sized by `haConfigStorage`) — the durable HA config directory, mounted at `/config` in every container.
- `config` in-memory `emptyDir` — holds *only* the generated `configuration.yaml`, mounted over the PVC via `subPath` so the templated file never persists.

**WebDAV sidecar** *(if `dav.enabled`)*: an nginx container serving `/config` over WebDAV. `files/nginx-dav.conf` (injected via `configmap-nginx.yaml` using `.Files.Get`) uses nginx `auth_request` to proxy each request's `Authorization: Bearer` token to Home Assistant's `/api/` on `localhost:8123` — so WebDAV auth reuses HA long-lived access tokens rather than a separate credential store.

**DB password flow:** never rendered into values. Init containers and the recorder `db_url` pull it from a `secretKeyRef` (`externalPostgres.passwordFromSecretKeyRef`, defaulting to the `<release>-postgresql` secret's `postgres-password` key) via a `DB_PASSWORD` env var.

## Conventions

- **Bump `Chart.yaml` `version`** on any template/values change — CI's `ct lint` enforces `check-version-increment` against `main`.
- `appVersion` tracks the Home Assistant release (e.g. `"2025.7"`) and is the default image tag unless `image.tag` overrides it.
- Tests assert on init-container *ordering* by index (e.g. `initContainers[2].name`). Adding or reordering init containers will break `tests/config_generation_test.yaml` — update the indices.
- The deployment uses `strategy: Recreate` (single replica, RWO volume) — do not change to RollingUpdate.
