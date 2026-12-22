# :snake: PostgreSQL-Python-Automation

Modular **Python** and **Django REST Framework** automation framework complementing `PostgreSQL-Ansible-Automation`. It exposes PostgreSQL provisioning, backup, restore, and lifecycle operations via REST APIs and asynchronous workers (`Celery`, `Celery Beat`, `Redis`).

> **Status:** Active prototype — undergoing documentation review, CI setup, and refactoring as part of my Master's dissertation.

## What the Project Includes

- **Modular Python Packages:** Separated core libraries and CLI wrappers for OS-level operations, PostgreSQL commands, and database provisioning.
- **Django REST API & Async Execution:** Offloads long-running database tasks to distributed workers using `Celery`, `Celery Beat`, and `Redis` (including scheduled tasks like backups and benchmarks).
- **Architecture & Dev Journal:** Flow diagrams (`docs/diagrams/`), setup guides, and a 13-page development journal documenting design decisions and progress.

## Demo

See the [Demo Release](https://github.com/DraghiciAndrei1307/PostgreSQL-Python-Automation/releases/tag/demo) for an overview of the prototype.

## Documentation

### Individual Packages
- `os_runner` – OS command execution layer (`os_runner docs`)
- `os_runner_cli` – CLI wrapper for `os_runner` (`os_runner_cli docs`)
- `pg_runner` – PostgreSQL operations layer (`pg_runner docs`)
- `pg_runner_cli` – CLI wrapper for `pg_runner` (`pg_runner_cli docs`)
- `pg_provisioner` – PostgreSQL provisioning package (`pg_provisioner docs`)
- `pg_provisioner_cli` – CLI wrapper for `pg_provisioner` (`pg_provisioner_cli docs`)

*(Keep your existing relative links in place for each item above — just fix the label on `pg_provisioner`.)*

### General Documentation
- **Diagrams:** Flow and structural logic in `docs/diagrams/`
- **Django & Provisioning:** `docs/DJANGO_CONFIG_AND_REQUIREMENTS.md` and `docs/LINK_DJANGO_TO_PROVISIONING.md`
- **Monitoring:** `docs/MONITORING.md`
- **Dev Journal:** Development notes and architectural milestones (`PAGE_1.md` – `PAGE_13.md`)

## Roadmap & Next Steps

Planned improvements (CI pipeline, automated tests, docs audit, and local setup guide) are tracked in the [Issues](../../issues) tab.
