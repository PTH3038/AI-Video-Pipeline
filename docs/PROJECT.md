# Project definition

## Approved objectives

AI Video Pipeline will produce high-quality AI videos from natural-language requests while reducing manual production effort, operating costs, and maintenance. Its priorities, in order, are video production quality, reliability, low maintenance, cost efficiency, extensibility, and development simplicity. Prefer the simplest solution that satisfies those priorities.

## Initial release

The initial product must demonstrate the full path from a natural-language request to a playable video file. It may restrict video type, duration, visual complexity, and available production capabilities. Short educational, storytelling, and documentary-style videos are candidates. Phase 2 will select the initial use case and define measurable acceptance criteria. Phase 0 set no numeric quality threshold or cinematic-quality requirement.

## Long-term vision

The production process should adapt to each request. Future capabilities include interpreting creative intent, asking clarifying questions, planning production, selecting and coordinating tools, researching and checking facts, writing and evaluating scripts, planning scenes and storyboards, generating or sourcing image and video assets, producing narration, music and sound effects, assembling and rendering video, evaluating quality, and revising individual components. These capabilities describe the product direction. Initial release requirements are set in Phase 2.

Quality goals include relevant and coherent content, well-structured scripts, scene-appropriate assets, consistent visual style, clear and natural narration, synchronized visuals and audio, valid playable output, and component-level revision.

## Deliverables and technical direction

- Importable n8n workflow JSON and modular, reusable sub-workflows. The local JSON files are the implementation source of truth.
- Necessary AI prompts and configuration templates.
- Test cases and sample inputs.
- Configuration, import, execution, and maintenance documentation, with enough workspace context to resume across sessions and coding agents.

n8n is the primary execution engine and its editor is the primary interface for running, visualizing, testing, and debugging workflows. Prefer native n8n features, AI reasoning for creative or contextual choices, and deterministic logic for reliability, predictability, and cost control. Reuse independently testable components where practical. A capability can be implemented without a dedicated agent. Add external services, dependencies, or custom code only where justified, and limit provider coupling where practical.

## Automation, human control, and costs

Prefer high automation with human input when essential creative information is missing or a plan, a potentially billable operation, or a significant revision or regeneration requires approval. Routine production steps can run automatically. Approval mechanisms and behavior will be defined in later phases.

External AI APIs and media services are acceptable. Prefer cloud inference given the development hardware. Evaluate local and cloud rendering during System Design. Use mock data, sample assets, and free testing methods where practical. Paid API requests require explicit approval. The budget, providers, and renderer are open.

## Boundaries

Follow the environment and approval policy in [AGENTS.md](../AGENTS.md). Keep dependencies and project files within the authorized workspace where practical. Preserve the existing n8n installation, workflows, credentials, and execution data. Workflow synchronization, credential portability, sub-workflow links, binary media, and API reliability require evaluation during later phases.

Outside the approved scope are a custom frontend or backend application, a separate workflow engine, custom multi-agent framework, dedicated management dashboard, custom n8n API client, complex deployment platform, and local AI model hosting infrastructure. Additional synchronization tools, deployment infrastructure, or custom services require a demonstrated need and approval. Reuse functionality already provided adequately by n8n.

## Open product questions

- Which first use case, audience, and output characteristics should Phase 2 select?
- Which sample requests, reference videos, and measurable criteria define acceptable output?
- Which decisions require human input for that use case, and how much revision must the first release support?
- What trial budget and per-video operating limits should apply?

Architecture, the agent hierarchy, workflow and module boundaries, provider and renderer choices, and implementation milestones are open.
