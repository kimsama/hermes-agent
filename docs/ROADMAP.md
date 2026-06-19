# Hermes Agent Project Roadmap

_Last updated: 2026-06-19_

This document is the project-level roadmap for Hermes Agent. It is intended to
make the major workstreams visible in one place without replacing release notes,
GitHub issues, or the public documentation site.

## Scope and status

Hermes Agent is a self-improving, provider-agnostic AI agent runtime with:

- a terminal-first CLI and Ink TUI;
- a messaging gateway for Slack, Telegram, Discord, WhatsApp, Signal, Teams, and
  other platforms;
- model/provider routing across hosted APIs, OAuth-backed subscriptions, local
  proxies, and custom endpoints;
- first-class tools, toolsets, skills, memory, session search, cron jobs,
  subagents, and plugin/MCP extension points;
- distribution paths through PyPI, installers, Docker, Nix, Termux, Windows, and
  cloud/remote terminal backends.

The current baseline is the v0.14 generation: install/dependency footprint has
been reduced, PyPI distribution exists, native Windows support is in early beta,
provider and platform coverage has broadened, and the agent loop has stronger
verification, handoff, caching, and tool-safety behavior.

## Roadmap principles

1. **Remote-first agent operation** — Hermes should work well from chat, CLI,
   cloud hosts, and long-lived remote machines, not only from a developer laptop.
2. **Provider neutrality** — users should be able to switch models and providers
   without changing their workflows or source code.
3. **Closed learning loop** — skills, memory, session search, and task history
   should reduce repeated setup and make future work measurably better.
4. **Small core, lazy integrations** — optional providers, platforms, media
   tools, and heavy dependencies should load only when needed.
5. **Verifiable side effects** — file writes, shell commands, approvals,
   background jobs, and remote actions should be observable and auditable.
6. **Composable extension model** — tools, plugins, MCP servers, skills, cron
   jobs, and subagents should compose without requiring forks of the core agent.

## Planning horizons

### Horizon 0 — Baseline documentation and release hygiene

- Keep project-level docs discoverable from the repository root and public docs.
- Maintain release notes that accurately summarize user-visible changes.
- Keep installation, contribution, security, and architecture docs aligned with
  the current repository structure.
- Track known platform-specific gaps instead of hiding them in implementation
  details.

### Horizon 1 — Installation, setup, and update reliability

- Continue reducing cold-start and first-install friction.
- Harden `pip install hermes-agent && hermes`, shell installers, Windows native
  setup, Termux, Docker, Nix, and cloud-hosted paths.
- Keep heavy integrations behind lazy install boundaries.
- Improve `hermes doctor`, setup diagnostics, and recovery paths for failed
  provider/tool/platform configuration.

### Horizon 2 — Core agent runtime, safety, and observability

- Improve interruption, retry, handoff, budgeting, and long-running task control.
- Expand verification around file edits, tool execution, approvals, and command
  safety.
- Make logs, traces, session records, and error reports easier for operators to
  inspect without exposing secrets.
- Keep prompt caching, context compression, and session search predictable across
  providers and platforms.

### Horizon 3 — Messaging gateway and remote operations

- Keep platform adapters consistent in behavior while respecting each platform's
  capabilities and constraints.
- Strengthen channel/thread/session routing, home-channel configuration, command
  handling, and approval flows.
- Improve platform-native UX where it materially helps, such as buttons,
  attachments, voice, images, and progress notifications.
- Maintain a clear boundary between gateway transport logic and core agent logic.

### Horizon 4 — Tools, toolsets, plugins, and MCP

- Keep built-in tools focused, safe, and well documented.
- Improve plugin APIs so external integrations can add or override tools without
  patching core files.
- Make MCP server configuration, authentication, discovery, and troubleshooting
  easier to operate.
- Preserve toolset scoping so users can run smaller, cheaper, safer sessions when
  a task does not need every tool.

### Horizon 5 — Skills, memory, and reusable workflows

- Make skill creation, installation, versioning, and curation easier to audit.
- Keep memory compact, durable, and user-controlled.
- Improve skill and memory interactions so reusable procedures live in skills and
  stable preferences/facts live in memory.
- Support high-quality optional skills without making the default installation
  heavy or fragile.

### Horizon 6 — Automation and multi-agent workflows

- Strengthen cron jobs, script-only jobs, chained jobs, and platform delivery.
- Improve subagent delegation and multi-agent orchestration for coding,
  research, operations, and document workflows.
- Keep workdir/profile isolation explicit for background and scheduled work.
- Add guardrails for recursive scheduling, runaway jobs, and unclear ownership of
  side effects.

### Horizon 7 — Research, evaluation, and trajectory data

- Maintain batch trajectory generation and compression as research-facing
  capabilities.
- Add evaluation hooks that help compare model/provider/tooling choices in real
  workflows.
- Improve privacy controls and redaction around stored sessions, trajectories,
  logs, and training artifacts.

## Workstream ownership map

| Workstream | Main areas in the repository | Roadmap focus |
| --- | --- | --- |
| Core agent loop | `run_agent.py`, `agent/`, `model_tools.py`, `toolsets.py` | Reliability, safety, budgeting, provider behavior |
| CLI and TUI | `cli.py`, `hermes_cli/`, `ui-tui/`, `tui_gateway/` | Fast startup, command parity, operator ergonomics |
| Messaging gateway | `gateway/` | Platform consistency, routing, attachments, approvals |
| Tools and terminal backends | `tools/`, `tools/environments/` | Safer execution, clearer toolsets, backend portability |
| Skills and memory | `skills/`, `optional-skills/`, `agent/`, `hermes_state.py` | Reusable workflows, compact memory, session recall |
| Plugins and MCP | `plugins/`, `mcp_serve.py`, `optional-mcps/` | Extension stability, auth, discovery, overrides |
| Scheduling and delegation | `cron/`, delegation tooling, script execution | Durable automation, isolation, progress visibility |
| Packaging and deployment | `pyproject.toml`, `scripts/`, `docker/`, `nix/`, `packaging/` | Reproducible installs, lazy dependencies, platform support |
| Public docs and website | `README.md`, `docs/`, `website/docs/` | Discoverability, setup accuracy, contributor guidance |
| Tests and quality gates | `tests/`, CI configuration | Regression coverage, platform-specific smoke tests |

## Milestone outline

The roadmap is intentionally expressed as milestones rather than fixed dates.
Release timing should be driven by issue readiness, CI signal, platform testing,
and documentation completeness.

| Milestone | Outcome | Typical completion signal |
| --- | --- | --- |
| M0 — Roadmap baseline | A project-level roadmap exists and is linked from the repository root. | `docs/ROADMAP.md` exists and README points to it. |
| M1 — Install and update reliability | Supported install paths are small, repeatable, and recoverable. | Installer, PyPI, Windows, Termux, Docker, and Nix smoke checks pass. |
| M2 — Runtime safety and verification | Agent side effects are easier to inspect and approve. | File mutation, terminal, background process, and approval flows have tests and docs. |
| M3 — Gateway operations maturity | Chat-based operation is predictable across major platforms. | Thread/session routing, home channels, attachments, and command handling are consistent. |
| M4 — Extensibility maturity | Plugins, MCP, tools, and skills are easy to add without forking core. | Extension APIs are documented and covered by representative tests. |
| M5 — Automation and multi-agent maturity | Cron, subagents, and profile/workdir isolation support durable workflows. | Scheduled and delegated workflows have clear failure and progress reporting. |
| M6 — Evaluation and research loop | Real workflow data can guide model/tool/runtime improvements. | Trajectory capture, compression, evaluation, and privacy controls are documented and tested. |

## Non-goals and deferred items

- Do not move optional heavyweight integrations back into the default install
  path unless there is a strong packaging and security reason.
- Do not make provider-specific behavior leak into the generic agent interface
  unless the behavior is explicitly modeled and documented.
- Do not treat this roadmap as a promise of dates or exact release contents.
  GitHub issues, PRs, CI status, and release notes remain the source of truth for
  committed release scope.
- Do not duplicate every public documentation page here. This file should stay a
  concise project-level map.

## How to update this roadmap

When a major release lands or a workstream changes direction:

1. Update the current baseline in this document.
2. Move completed items out of the planning horizons or rephrase them as ongoing
   maintenance responsibilities.
3. Add new milestones only when they are broad enough to matter across multiple
   issues or PRs.
4. Keep detailed implementation plans in `docs/plans/` or the issue tracker, and
   link them here only when they affect the project-level direction.
