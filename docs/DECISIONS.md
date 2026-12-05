# Decision log

## Approved decisions

| ID | Status | Decision | Rationale | Alternatives and implications |
| --- | --- | --- | --- | --- |
| AVP-001 | Approved | Use n8n as the primary engine and editor. Use local workflow JSON as the implementation source of truth. | Make workflows portable and directly inspectable in the execution environment. | A separate engine and custom n8n client are outside scope unless approved. Editor changes must be reflected in local JSON. |
| AVP-002 | Approved | Use modular workflows, native features when practical, and AI reasoning selectively. | Balance flexibility, reliability, cost, and maintainability. | Use deterministic logic for predictable operations. Agent hierarchy and module boundaries are open. |
| AVP-003 | Approved | The first release demonstrates a natural-language request through to a playable video file. | Prove that the production path works end to end. | Short educational, storytelling, and documentary-style videos are candidates. Scope can limit duration and visual complexity. Phase 2 sets acceptance criteria. |
| AVP-004 | Approved | Prioritize video quality, reliability, low maintenance, cost efficiency, extensibility, and development simplicity, in that order. | Guide trade-offs while keeping the solution as simple as practical. | Quality goals will be translated into measurable criteria in Phase 2. |
| AVP-005 | Approved | Aim for high automation and support user input at important decisions. | Preserve creative and financial control without adding routine intervention. | Clarify essential requirements and support approval of plans, potentially billable operations, and significant revisions. The approval mechanism is open. |
| AVP-006 | Approved | Allow external AI and media services, prefer cloud inference, and require explicit approval for paid API requests. | The supplied hardware favors remote inference and the budget is undecided. | Prefer mocks, sample assets, and free test methods where practical. Local and cloud rendering are candidates. |
| AVP-007 | Approved | Use native Windows and preserve protected environments and the existing n8n installation. | Environment protection has priority over project completion. | Workspace-local dependencies are preferred if needed and approved. Follow the permissions in [AGENTS.md](../AGENTS.md). |
| AVP-008 | Approved | Proceed incrementally with explicit approval between phases and portable workspace context. | Allow continuity across sessions and prevent premature implementation choices. | Update progress and handoff at each milestone. |

## Unresolved decisions

| ID | Status | Decision needed | Rationale | Alternatives and implications |
| --- | --- | --- | --- | --- |
| AVP-009 | Unresolved | Workflow synchronization | Edits in the editor can diverge from the local JSON source of truth. | Define an import and export procedure. Additional tooling requires a demonstrated need and approval. |
| AVP-010 | Unresolved | Credential portability | Target instances may need their own credential bindings. Exports must be safe to share. | Evaluate documented binding and export procedures. Keep secret values out of JSON. |
| AVP-011 | Unresolved | Sub-workflow references | Parent workflows must resolve dependencies after import. | Verify import order and reference behavior on the target n8n version before selecting a convention. |
| AVP-012 | Unresolved | Binary media storage | Interim assets and video outputs may affect resource use and retention. | Evaluate what to pass as binary data or references, and where to retain media. Confirm the current runtime configuration first. |
| AVP-013 | Unresolved | External API reliability | Timeouts, rate limits, and asynchronous jobs can interrupt production. | Evaluate time limits, retry behavior, and recovery against provider capabilities. |
| AVP-014 | Unresolved | Duplicate paid requests | A lost response may hide a successfully submitted billable job. | Evaluate provider idempotency, status reconciliation, and escalation before resubmitting uncertain requests. |
| AVP-015 | Unresolved | Rendering strategy | The playable output depends on rendering within quality, resource, and cost constraints. | Compare local and cloud rendering in System Design. |
| AVP-016 | Unresolved | First use case and acceptance criteria | The end-to-end requirement leaves the supported request class and quality bar open. | Compare the candidate video types in Phase 2 and define measurable criteria. |
| AVP-017 | Unresolved | Architecture, providers, module boundaries, budget, and milestones | These choices depend on confirmed requirements and operating constraints. | Evaluate during the corresponding phases. Paid tests require explicit approval. |
