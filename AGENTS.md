# AI Video Pipeline agent instructions

## Scope and working method

- Use n8n workflow JSON as the source of truth and n8n as the primary execution and debugging environment. Prefer native n8n nodes, reusable components, and independently testable inputs and outputs.
- Use AI reasoning where context and creative judgment matter. Use deterministic logic for predictable operations. Add dependencies or infrastructure only when a demonstrated need justifies them.
- Work on one approved milestone at a time. Verify the actual state, separate evidence from assumptions and proposals, and clarify essential gaps before changing requirements. Wait for explicit approval before advancing to another phase.

## Environment and permissions

- Work in native Windows PowerShell with Windows-native tools. Treat WSL2, Ubuntu, other WSL distributions, and MSYS2 at `C:\msys64` as protected. Never access or modify them or use their tools. Use the exact Windows Python path in [ENVIRONMENT.md](docs/ENVIRONMENT.md) if needed.
- Keep project files in the workspace. Prefer project-local virtual environments, dependencies, and portable tools. Do not change user or system PATH, environment or Windows settings, the Registry, global Git config, unrelated projects, or sandbox restrictions. Do not install global packages, request Administrator privileges, create broad approval rules, or bypass boundaries through scripts or Docker.
- Obtain explicit user approval before installing software or dependencies, downloading executables or large files, creating or modifying containers, changing Docker configuration, writing outside the workspace, performing destructive operations, accessing credentials, making paid API requests, or running outside the sandbox. State the exact purpose, scope, and expected effects of each request.

## n8n development and verification

- Preserve existing workflows, credentials, and execution data. Change existing n8n workflows or deploy project workflows only with approval. Use the `AVP_` prefix, descriptive workflow and node names, and readable node layouts for project workflows.
- Keep secrets out of JSON, fixtures, and documentation. Document credential types and bindings, workflow dependencies, and sub-workflow references. Keep deployed definitions consistent with local JSON when deployment is authorized.
- Use mocks, sample assets, and free tests where practical. Verify the normal execution path and relevant failure cases within the approved scope. Record the actual environment, inputs, expected and observed results, and any untested behavior.
- For workflow changes, report file paths, purpose, prerequisites and credentials, import steps, tests, and limitations. After an authorized deployment, include direct editor URLs and steps for inspecting workflows visually.

## Context recovery and handoff

1. Read this file, [PROJECT.md](docs/PROJECT.md), and [HANDOFF.md](docs/HANDOFF.md).
2. Inspect [PROGRESS.md](docs/PROGRESS.md), the relevant project files, and applicable guidance in [ENVIRONMENT.md](docs/ENVIRONMENT.md) and [DECISIONS.md](docs/DECISIONS.md).
3. Verify the actual implementation and flag discrepancies before changing it.

Record significant changes in the decision log. At each milestone update progress, handoff, and affected docs with verified results, known issues, unfinished work, and the next action. Keep each document focused on its role. Stop and wait for user approval.
