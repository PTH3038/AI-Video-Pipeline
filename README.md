# AI Video Pipeline

AI Video Pipeline is an n8n-based project for turning natural-language requests into playable videos. The first release will demonstrate the full production path for a limited use case to be defined in Requirements Engineering. The long-term product will adapt its production steps to each request.

The planned deliverables are importable n8n workflow JSON, reusable sub-workflows, prompts, configuration templates, sample inputs, test cases, and documentation for configuration, import, execution, and maintenance. Local JSON is the implementation source of truth. The n8n editor is the primary environment for running, visualizing, testing, and debugging workflows.

## Stack and status

The development environment is native Windows 10 Pro 22H2 with Windows PowerShell 5.1 and Git for Windows. The existing runtime is self-hosted n8n via Docker Desktop. External inference and media services are candidates. Provider and rendering choices remain open.

Phase 0 was approved. Phase 1 established the workspace and documentation. Workflow implementation awaits later phases.

## Repository

| Path | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Agent instructions, permissions, and session procedure |
| [.gitignore](.gitignore) | Local secrets, dependencies, generated files, and temporary data |
| [docs/PROJECT.md](docs/PROJECT.md) | Approved product definition and open product questions |
| [docs/ENVIRONMENT.md](docs/ENVIRONMENT.md) | Verified tools, runtime access, and environment constraints |
| [docs/PROGRESS.md](docs/PROGRESS.md) | Phase status and verification evidence |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Approved and unresolved decisions |
| [docs/HANDOFF.md](docs/HANDOFF.md) | How to resume with a new session or coding agent |
| `workflows/` | Local n8n workflow JSON when implementation is approved |
| `tests/` | Test cases and sample inputs when needed |

Git omits empty directories, so `workflows/` and `tests/` appear in new checkouts after their first files are tracked.
