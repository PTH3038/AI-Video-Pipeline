# Handoff

AI Video Pipeline will use n8n to turn natural-language requests into playable video. The first release will prove the full path for a limited use case. The long-term system should select production steps appropriate to each request.

## Required reading

1. Read [AGENTS.md](../AGENTS.md), [PROJECT.md](PROJECT.md), and this handoff.
2. Inspect [PROGRESS.md](PROGRESS.md) and relevant files. Consult [ENVIRONMENT.md](ENVIRONMENT.md) for tool and permission evidence and [DECISIONS.md](DECISIONS.md) for approved and unresolved decisions.
3. Verify the actual workspace state and flag any discrepancy with the docs before making changes.

## Current state

Phase 0 is approved. Phase 1 initialized the documentation and empty workflow and test directories in an existing local Git repository. The local n8n health checks responded successfully. Its exact version remains unverified because the unauthenticated settings response did not expose a usable version and Docker Engine access was denied. No production workflows have been implemented. There is no blocker to Requirements Engineering after user authorization.

Use native Windows PowerShell and the documented Windows Python path if needed. Protect WSL2, Ubuntu, MSYS2, existing Docker and n8n resources, and unrelated projects. Keep JSON as the source of truth and keep secrets out of project artifacts. Follow the explicit approval policy for dependencies, credentials, Docker changes, paid requests, and out-of-sandbox operations.

The initial use case, measurable quality criteria, approval points, budget, providers, rendering strategy, module boundaries, architecture, and milestones remain open. Workflow portability, media storage, and duplicate API requests are tracked in the decision log.

## Next action

Wait for explicit authorization to start Phase 2. Then conduct Requirements Engineering for one initial video use case. Confirm representative inputs, scope limits, the required playable output, measurable acceptance criteria, and any required human approval behavior. Record decisions and update progress and handoff before seeking approval to advance.
