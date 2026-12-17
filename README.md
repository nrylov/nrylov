# Hi, I'm Nikolai Rylov

Platform engineer working where infrastructure meets code: traffic management, containerized platforms, and agent tooling. Previously on Meta's Traffic Management team. Background in biochemistry and research.

[nikolairylov.dev](https://nikolairylov.dev) · [LinkedIn](https://www.linkedin.com/in/nikolairylov)

## Background

- **Meta, Traffic Management (2024 to 2026):** core features of a Go xDS control plane for Envoy serving hundreds of enterprise services; load balancer rollouts across datacenters in the US, Europe, and Asia (BGP, ECMP, mTLS, Chef); migrated hundreds of services to active-active ECMP, doubling capacity; built an AI oncall triage agent that cut troubleshooting time by about 87%.
- **MicroByre:** sole software engineer at an early-stage biotech startup (Flask/FastAPI, GKE, gRPC, Prometheus/Grafana).
- **Earlier:** Python data pipelines for mass-spectrometry research. B.S. in Biochemistry, Binghamton University.
- **Now:** building tools I need day to day, mostly about agents: where they run, how they use tools, and how people stay in control of them.

**Stack:** Python, Go, TypeScript, Ruby, Bash, SQL · Kubernetes, Helm, Docker, Terraform · Envoy, gRPC, xDS · Prometheus, Grafana · GCP, AWS · Claude, Codex, MCP

## Agent tooling

| Project | What it is |
|---|---|
| [Turnspan](https://github.com/nrylov/turnspan) | Native macOS dashboard and CLI for rotating coding-agent subscriptions, with quota-aware routing and session handoffs. |
| [Agentberth](https://github.com/nrylov/agentberth) | Self-hosted platform for tool-equipped AI agents, with queued tasks and isolated runs in Docker or Kubernetes Jobs. |
| [Grok RC](https://github.com/nrylov/grok_rc) | Browser remote for the Grok CLI from a phone or desktop. The agent and its tools stay on your machine. |
| [Hermes Workflows](https://github.com/nrylov/hermes-workflows) | Reusable agent skills paired with tested Python helpers: feed digests, evidence-graded audits, alert and PR triage. |
| Hermes CLI adapters ([Muse](https://github.com/nrylov/hermes-muse-cli), [Grok](https://github.com/nrylov/hermes-grok-cli)) | Helpers that let Hermes delegate coding tasks to Muse Code and the Grok CLI and report the resulting diffs. |
| [code_review](https://github.com/nrylov/code_review) | Reusable GitHub Actions workflows: lint, tests, and AI code review on every PR. |

## Other work

- [iVNC](https://github.com/nrylov/iVNC): Android client for macOS Screen Sharing, with clipboard sharing and an HEVC high-performance mode (preview).
- [rs2011-ts](https://github.com/nrylov/rs2011-ts): TypeScript game client and agent SDK for a revision 634 RuneScape server, with browser and headless modes.
- [rs2011-server](https://github.com/nrylov/rs2011-server): lightweight 2011 RuneScape multiplayer server (Kotlin).
- [2010scape-web](https://github.com/nrylov/2010scape-web): TypeScript/Bun app that brings an archived game website back as a working modern site.

I use [Hermes Agent](https://github.com/NousResearch/hermes-agent) daily for scheduled automations.
