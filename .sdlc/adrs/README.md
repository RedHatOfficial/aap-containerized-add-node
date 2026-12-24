# Architecture Decision Records

## Index

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [ADR-001](ADR-001-cli-first-approach.md) | Ansible Automation Only | Accepted | 2026-08-10 |
| [ADR-002](ADR-002-serial-registration.md) | Serial Registration | Accepted | 2026-08-10 |
| [ADR-003](ADR-003-outbound-first-topology.md) | Outbound-First Topology | Accepted | 2026-08-10 |
| [ADR-004](ADR-004-installer-role-reuse.md) | Installer Role Reuse | Accepted | 2026-08-10 |
| [ADR-005](ADR-005-preflight-opt-out.md) | Preflight as Opt-Out | Accepted | 2026-08-10 |
| [ADR-006](ADR-006-job-execution-path-match.md) | Node Install User Must Match the Controller's Job Execution Path | Accepted | 2026-12-23 |

## Creating a New ADR

1. Copy `../templates/adr.md`
2. Number sequentially: `ADR-006-title.md`
3. Fill in context, decision, alternatives, consequences
4. Set status to `Proposed`
5. After review, update to `Accepted`

## ADR Lifecycle

```
Proposed → Accepted → [Deprecated | Superseded]
```
