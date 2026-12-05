# AGENTS.md

Guidance and operational standards for AI agents and developers working on the **Ceph Test Dashboard** codebase.

---

## Repository Overview

Ceph Test Dashboard is a Python-based Streamlit application used to inspect, analyze, and diagnose Ceph Teuthology test runs reported by a [Paddles](https://github.com/ceph/paddles) REST API, with links to [Pulpito](https://github.com/ceph/pulpito) run logs.

The repository includes:
1. **Interactive Web Dashboard**: Streamlit multi-page application with operational views, historical reports, sent-mail archives, and diagnostic tools.
2. **Scheduled Digest & Alert Emails**: In-process APScheduler jobs (`templates/reports/*.toml`) that send weekly nightly digests and daily smoke failure alerts over SMTP, backed by SQLite deduplication and archiving.
3. **Container & Cloud Deployments**: Rootless Podman compose setup (`deployment/podman-compose.yaml`, `deployment/Containerfile`) and production OpenShift manifests with automated deployment scripting (`deployment/openshift/`).

---

## Technology Stack

| Component | Technology | Details |
|-----------|------------|---------|
| **Language** | Python | `>= 3.14` (as defined in `pyproject.toml`) |
| **Package Manager** | `uv` | Fast virtual environment & dependency management (`hatchling` build backend) |
| **Web Framework** | Streamlit | `>= 1.54.0` multi-page navigation (`st.navigation`, `st.Page`) |
| **Scheduling** | APScheduler | `>= 3.11.0` in-process UTC cron jobs for digest emails |
| **Persistence** | SQLite | Stdlib `sqlite3` for mail deduplication and sent-mail archive |
| **Data Processing** | pandas | `>= 2.3.3` |
| **Visualizations** | Plotly Express & Graph Objects | `>= 6.9.0` |
| **HTTP Client** | requests | `>= 2.32.5` |
| **Containerization** | Podman / Docker | Rootless multi-stage container via `deployment/Containerfile` |
| **Orchestration** | OpenShift / Kubernetes | Manifests & orchestrator script in `deployment/openshift/` |

---

## Directory Architecture & Responsibilities

The codebase is organized modularly by domain layer and functional responsibility. Rather than tracking individual page or script names, agents should follow the designated responsibilities for each directory:

```
.
├── app.py                  # Streamlit entrypoint, page routing, and catalog lifecycle
├── pyproject.toml          # Project configuration, Python runtime, and dependencies
├── templates/              # Reference configuration and mail report templates
│   └── reports/            # TOML definitions for scheduled digest/alert emails
├── libs/                   # Core business logic, API clients, mail, and UI helpers
│   └── reports/            # Domain models, parsing logic, and statistical aggregators
├── pages/                  # Streamlit multi-page UI views
│   ├── dashboard/          # Operational health and active test run tracking
│   ├── reports/            # Long-term regression, release, and coverage scorecards
│   ├── archive/            # Sent-mail archive views for weekly & daily digests
│   └── tools/              # Diagnostic utilities, search, and alerting tools
└── deployment/             # Containerization definitions and orchestrator manifests
    └── openshift/          # Kubernetes / OpenShift manifests and deployment scripts
```

### Directory Breakdown

#### Root (`.`)
* **Purpose**: Application orchestration and project metadata.
* **Responsibilities**:
  * `app.py`: Acts as the central entrypoint. Configures the multi-page navigation tree declaratively via `st.navigation` (including `url_path=DASHBOARD_JOBS_PAGE_PATH` on Jobs for email deep links), initializes persistent storage (`ensure_data_dir()`), starts the background catalog worker and mail scheduler (`start_catalog()`, `start_mail_scheduler()`), manages startup initialization screens, and invokes `pg.run()`.
  * `pyproject.toml` & `uv.lock`: Manage Python requirements (`>= 3.14`), third-party dependencies, `hatchling` wheel packaging (force-including `templates/reports`), and the `ceph-test-dashboard-digest` CLI script (`libs.mail_reports:main`) using `uv`.

#### `templates/`
* **Purpose**: Template and baseline configuration files.
* **Responsibilities**:
  * Holds `config.ini.template` documenting supported INI sections (`paddles`, `pulpito`, `nightly`, `cache`, `release`, `storage`, `digest`; `[hardware]` is also supported as an optional section).
  * Holds `templates/reports/*.toml` (`daily_smoke.toml`, `weekly_digest.toml`) defining schedules, branch/suite scopes, deduplication modes, and email templates for periodic digest/alert mails.
  * Never commit real credentials, tokens, or environment-specific hostnames here.

#### `libs/`
* **Purpose**: Shared business logic, external service integration, and reusable UI components.
* **Responsibilities**:
  * **Configuration & Defaults**: Loads INI settings (`config.py`) with environment variable overrides and backwards-compatible key resolution. Maintains semantic constants, thresholds, and the standard status color palette (`defaults.py`).
  * **API Client & Exceptions**: Handles HTTP communications with Paddles (`paddle.py`) with timeout handling, path encoding, and TLS verification. Exposes application-level exceptions (`exceptions.py`).
  * **URL Helpers**: Centralizes Pulpito link generation and Streamlit `LinkColumn` helpers (`pulpito.py`).
  * **Caching & Catalog Worker**: Manages the rolling 30-day background catalog sync thread with clock alignment (`refresh.py`), ensuring UI responsiveness without blanking screens.
  * **Storage & Mail Archive**: Initializes persistent on-disk storage under `[storage] data_dir` (`storage.py`) and manages SQLite-backed deduplication and sent-mail history (`mail_state.py`).
  * **Scheduled Digest Emails**: Loads `templates/reports/*.toml` (`report_definitions.py`), builds HTML payloads with `/jobs` deep links (`report_runner.py`), and runs the in-process `APScheduler` UTC cron jobs plus the `ceph-test-dashboard-digest` CLI (`mail_reports.py`).
  * **UI Presentation**: Houses shared widgets, charts, and table formatters (`views.py`) and sent-mail archive views (`mail_archive_ui.py`) that consume domain models from `libs/reports/`.

#### `libs/reports/`
* **Purpose**: Domain models, raw API payload parsing, and statistical calculation engines.
* **Responsibilities**:
  * Pure Python analytics layer decoupled from the Streamlit UI.
  * Defines dataclasses and models (`models.py`) for test runs, jobs, results, and cluster health metrics.
  * Parses raw Paddles JSON structures (`parsing.py`) into typed entities.
  * Implements statistical collections and analytical routines: run aggregations (`testruns.py`), job failure grouping and flakiness scoring (`jobs.py`), machine-type reliability analysis (`hardware.py`), and nightly mail scope filtering, SMTP transport, and dashboard deep-link generation (`email.py`).
  * Provides datetime, math, and formatting helpers (`utils.py`).

#### `pages/`
* **Purpose**: Streamlit multi-page interface scripts rendered by `app.py`.
* **Subdirectories**:
  * `pages/dashboard/`: Operational landing pages. Focuses on cluster health summaries, active runs, in-flight jobs, and high-level platform trends. Reads primarily from the background catalog snapshot.
  * `pages/reports/`: Deep-dive and historical analytics. Covers stable branch release readiness, nightly regression runs, commit SHA build scorecards, suite test coverage comparisons, and hardware reliability matrices.
  * `pages/archive/`: Sent-mail archive views (`weekly_digest.py`, `daily_digest.py`) showing outbound digest configuration status and historical emails stored in SQLite.
  * `pages/tools/`: Operational and diagnostic tools. Reserved for search, alerting, and diagnostic utilities (`search.py`, `alerts.py`, and `agent.py` are currently WIP placeholders).
* **Conventions**:
  * Page scripts must be lightweight controllers: extract filters from user inputs, delegate computation to `libs/reports/`, and render with `libs/views.py`.
  * Do not call `st.set_page_config()` within page scripts (managed centrally in `app.py`).

#### `deployment/`
* **Purpose**: Container packaging and infrastructure orchestration.
* **Responsibilities**:
  * Contains rootless container definitions (`Containerfile`) and local compose definitions (`podman-compose.yaml`).
  * `deployment/openshift/`: Production Kubernetes/OpenShift resources including `Deployment`, `Service`, `Route`, `ConfigMap`, cert-manager certificates, and the automated `deploy.sh` orchestrator script using `envsubst`.

---

## Domain Model & Key Concepts

Ceph uses [Teuthology](https://github.com/ceph/teuthology) for integration and system testing. Results are reported to **Paddles** (a central database and REST service) and viewed via **Pulpito**.

```mermaid
erDiagram
    BRANCH ||--o{ TEST-RUN : schedules
    TEST-RUN ||--|{ JOB : contains
    SUITE ||--o{ TEST-RUN : runs
    JOB ||--o{ FAILURE-REASON : records
    JOB ||--o{ MACHINE-TYPE : targets
```

### Core Entities

* **TestRun (or Run)**: A scheduled batch of tests for a specific Ceph `branch`, `suite`, and git `sha1`.
  * Identified by a unique `name` string (e.g. `teuthology-2026-08-27_05:00:03-rados-main...`).
  * Has status indicators (`pass`, `fail`, `dead`, `running`).
  * Contains multiple individual **Jobs**.
* **Job**: An individual test execution within a run.
  * Identified by `job_id` under parent `run_name`.
  * Reports a `status`, `duration`, `machine_type`, `os_type`, target nodes, and a `failure_reason` if it failed.
* **Failure Reason**: The extracted error traceback or exit reason from a failed job.
* **Flaky Test**: In the Coverage report, any job description with `flakiness_score > 0` (mixed pass/fail across runs or multiple distinct failure reasons); same-SHA flakiness (`same_sha_flaky`) is tracked separately.
* **Nodes / Hardware**: Physical or virtual test nodes in the lab (e.g., machine types `smithi`, `mira`) that jobs lock during execution.

### Status Categorization

All status semantics are standardized in [`libs/defaults.py`](libs/defaults.py):

* **`STATUS_COMPLETED`**: `{"pass", "fail", "dead"}`
* **`STATUS_FAILING`**: `{"fail", "dead"}`
* **`STATUS_ACTIVE`**: `{"running", "queued", "waiting"}`
* **`STATUS_ALERTING`**: `{"fail", "dead", "queued", "running"}`

---

## Development Environment & Commands

The project uses `uv` for dependency management.

### Setup

```bash
# Install uv (if not already present)
pip install uv

# Install dependencies and sync virtual environment
uv sync
```

### Running the Dashboard

Before launching on a fresh checkout, create `~/.config/ceph-test-dashboard.ini` (or set `CEPH_TEST_DASHBOARD_CONFIG`) from [`templates/config.ini.template`](templates/config.ini.template), otherwise `ensure_data_dir()` fails at startup with `FileNotFoundError`:
* Set `[paddles] base_url` and `[pulpito] base_url`, and replace `tls_verify = <true|false|1|0>` with a boolean (e.g. `true`).
* Point `[storage] data_dir` to a user-writable directory instead of `/var/lib/ceph-test-dashboard`.

```bash
uv run streamlit run app.py
```

Streamlit will serve the dashboard at `http://localhost:8501`. Note that startup calls `start_catalog()` and blocks on an initialization screen until Paddles is reachable and loads the 30-day catalog.

### Running Digest Emails Manually (CLI)

Sending reports (`weekly`, `daily-smoke`, `run`) requires `[digest] enabled = true` with `recipients` and SMTP settings configured (`enabled = false` exits early even with `--force`, which only bypasses deduplication):

```bash
# List configured report definitions from templates/reports/*.toml
uv run ceph-test-dashboard-digest list

# Trigger a digest report manually (add --force to bypass dedup)
uv run ceph-test-dashboard-digest weekly
uv run ceph-test-dashboard-digest daily-smoke
uv run ceph-test-dashboard-digest run <report_id> --force
```

### Container Builds

```bash
# Build dashboard image
podman build --format docker -f deployment/Containerfile -t ceph-test-dashboard:latest .

# Launch dashboard service with Podman Compose
podman-compose -f deployment/podman-compose.yaml up -d
```

### OpenShift Deployment

Manifests and automated deployment orchestrator are located in `deployment/openshift/`:

```bash
cd deployment/openshift
cp ./dashboard.config.tmpl ./dashboard.config
# Edit dashboard.config with namespace, image, route host, paddles/pulpito URLs
chmod +x ./deploy.sh
./deploy.sh --dashboard-config ./dashboard.config
```

---

## Configuration System

Configuration is read via [`libs/config.py`](libs/config.py). The loader looks for configuration files in this priority order:

1. Path specified in the `CEPH_TEST_DASHBOARD_CONFIG` environment variable.
2. User configuration: `~/.config/ceph-test-dashboard.ini`.
3. System fallback: `/home/appuser/.config/ceph-test-dashboard.ini`.

### Configuration Structure

A complete template is available at [`templates/config.ini.template`](templates/config.ini.template):

```ini
[paddles]
base_url = http://paddles.example.com
timeout = 60
tls_verify = true

[pulpito]
base_url = http://pulpito.example.com

[nightly]
run_user = jenkins-build

[cache]
# Rolling background catalog refresh interval in minutes (aligned to UTC clock)
refresh_minutes = 60

[release]
branches = main, umbrella, tentacle, squid

[storage]
# Writable volume (OpenShift PVC or Podman bind mount at this path)
data_dir = /var/lib/ceph-test-dashboard

[digest]
enabled = false
recipients = dev@ceph.io
smtp_host = relay.front.sepia.ceph.com
smtp_port = 25
from_addr = ceph-nightly@sepia.ceph.com
daily_lookback_days = 1
weekly_fetch_days = 21
daily_fetch_days = 5
smoke_suite_match = smoke
# smoke_suites =
sqlite_path = mail-state.sqlite
dashboard_base_url = http://localhost:8501
```

Optional sections (not listed in `config.ini.template`):
* `[hardware]`: Supports `min_runs = 2` (parsed by `get_hardware_config()`).
* `CEPH_TEST_DASHBOARD_BASE_URL`: Environment variable override for `[digest] dashboard_base_url` when empty in INI.

### Background Catalog Caching

To keep dashboard pages responsive across large volumes of Paddles records, [`libs/refresh.py`](libs/refresh.py) implements a process-wide background catalog worker:
* The catalog retains a rolling **30-day window** (`DEFAULT_CATALOG_DAYS = 30`).
* A background thread fetches updates on each clock boundary (default: every hour at `:00` UTC).
* UI pages access published immutable `CatalogSnapshot` instances to ensure zero UI blanking during background syncs. Always treat `CatalogSnapshot.runs` and `CatalogSnapshot.jobs` as immutable.

---

## Coding Guidelines & Conventions

Agents making changes to this codebase must adhere to the following principles:

### 1. Python Style & Typing
* Target modern Python (3.14+). Use native union syntax (`str | None`, `int | float`), parameterized builtins (`list[dict]`, `tuple[str, ...]`), and `@dataclass`.
* Use `from __future__ import annotations` at the top of library modules.
* Follow PEP 8 conventions for naming and code layout.
* Provide Google/Sphinx style docstrings (`Args:`, `Returns:`) for public functions and classes.
* Preserve existing comments and docstrings unless explicitly asked to modify them.

### 2. Streamlit Multi-Page Architecture
* Navigation is defined declaratively in `app.py` using `st.navigation` and `st.Page`.
* Do not call `st.set_page_config()` inside individual page files; page configuration is managed centrally in `app.py`.
* Page scripts should be modular and delegate data aggregation and business logic to `libs/reports/` or `libs/views.py`.

### 3. Semantic UI Colors & Styling
* **Never hardcode status colors** (e.g. `green`, `red`, `#ff0000`).
* Always import semantic color definitions from [`libs/defaults.py`](libs/defaults.py):
  * `STATUS_RGB`: Base RGB tuples for each status (`pass`, `fail`, `dead`, `running`, `queued`, `waiting`, `unknown`).
  * `STATUS_COLOR_MAP`: Pre-formatted CSS `rgba(...)` strings for Plotly charts.
  * `STATUS_ROW_COLORS`: CSS styles for table row tinting.
  * `status_rgba(status, alpha)`: Helper to generate CSS rgba values with custom opacity.
  * `status_row_styles(row)`: Pandas dataframe Styler callback.

### 4. Data Access & Error Handling
* Do not make raw unmanaged HTTP calls to Paddles. Use `libs.paddle.Paddles` or `libs.reports.*` which handle timeouts, TLS verification, and path encoding.
* Pulpito links should be built using [`libs/pulpito.py`](libs/pulpito.py) helpers (`run_link_column`, `job_link_column`, `run_url`, `job_url`).
* Use exceptions defined in [`libs/exceptions.py`](libs/exceptions.py) (`ConfigError`, `PaddlesAPIError`).
* Avoid crashes on missing optional configs; provide graceful fallbacks using defaults in [`libs/defaults.py`](libs/defaults.py).

### 5. Commits
* Keep the commit subject under 79 characters.
* Keep the description short, with each line under 79 characters.
* Sign off every commit (`git commit -s`) so it carries a `Signed-off-by` line.

---

## Agent Operational Rules

1. **Inspect Before Editing**: Always read existing implementations and imports before editing files. Match the style and abstractions already present.
2. **Preserve Configuration Fallbacks**: Maintain backwards compatibility when updating configuration keys (e.g. fallback from `refresh_minutes` to legacy `refresh_hours`).
3. **No Secrets in Code**: Never commit real API URLs, internal hostnames, or certificates to git. Always use configuration files or templates (`templates/config.ini.template`).
4. **Environment Isolation**: Execute Python commands using `uv run ...` inside the workspace virtual environment. There is currently no automated test suite or linter configured; verify changes with `uv run python -m py_compile ...` or by running the dashboard/digest CLI.
