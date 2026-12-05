# Development environment

## Verified environment

| Item | Result | Evidence |
| --- | --- | --- |
| Workspace | `E:\Desktop\AI-Video-Pipeline` | Earlier native PowerShell location check, confirmed by Git top-level check in Phase 1 |
| Operating system | Windows 10 Pro 22H2, build 19045.6466 | Earlier Windows environment verification |
| Shell and execution host | Native Windows PowerShell 5.1.19041.6456 | Earlier process path and PowerShell version check |
| Windows Python | 3.12.10 | Earlier version check using the absolute executable path |
| Git for Windows | 2.54.0.windows.1 | Earlier version check. Phase 1 confirmed the existing repository |
| Docker CLI | 29.10.1, build c48360f | Phase 1 Windows executable version check |
| Docker Desktop | Windows Desktop and backend processes observed | Phase 1 Windows process query |
| Local n8n health | HTTP 200 at `http://127.0.0.1:5678/healthz` and `/healthz/readiness` | Phase 1 unauthenticated, read-only loopback requests |
| Coding agent and permissions | Codex, `workspace-write`, restricted network | Session configuration |

The user supplied Intel Core i5-8350U, 8 GB RAM, integrated graphics, and a self-hosted n8n deployment through Docker Desktop as previously verified environment details. Phase 1 accepted the hardware inventory and deployment description without independently checking specifications or container ownership.

## Shell and tools

Use native Windows PowerShell. If Python is needed, invoke the verified Windows executable by absolute path:

```text
C:\Users\Admin\AppData\Local\Programs\Python\Python312\python.exe
```

The earlier environment check showed MSYS2 Python resolves first on PATH. Leave PATH unchanged and avoid unqualified Python commands. Windows system curl is present. Dedicated host Node.js, npm, and n8n executables were not found in the checked locations. The existing n8n service makes their host installation unnecessary for Phase 1.

## Runtime access and limitations

The local service was reachable for both health probes. The unauthenticated settings endpoint returned HTTP 200 without a usable version field. Access to the local Docker Engine named pipe was denied, so the exact n8n version, image, and container settings remain unverified. The Docker CLI version check also reported that its default user configuration file was inaccessible. No credential values were accessed. Access to the n8n editor, authenticated workflow inventory, and outbound connectivity from the container were not verified.

No missing dependency was established for Phase 1. Renderer requirements, provider access, and any test tooling depend on later decisions. Treat the supplied hardware profile as a constraint when evaluating local render workloads and binary media storage. No performance measurements were taken.

## Isolation

The managed sandbox grants write access to the workspace and temporary areas. It reserves read-only access to protected workspace paths including `.git`, `.agents`, `.codex`, and `.aws`. Project work stays within the workspace under [AGENTS.md](../AGENTS.md). Use project-local dependencies or portable tools if approved later. WSL2 distributions, Ubuntu, MSYS2, and unrelated projects are protected. Docker metadata checks use only the Windows interface and obey the same restrictions.
