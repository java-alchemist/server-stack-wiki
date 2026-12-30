# Server Stack Wiki

Living documentation for the container fleet — how each stack repo works, how they share state, and how to set up a new one.

## Fleet Overview

The conventions below apply to any host running this fleet pattern. Two hosts are currently deployed.

### tva

| Stack | Repo | Host Path (on tva) | User | Tailscale Node | Purpose |
|-------|------|--------------------|------|----------------|---------|
| DNS | `dns-stack` | `/opt/data/home/dns-stack` | `dns` | `dns` | Pi-hole + Caddy (DNS/HTTPS infra) |
| Dozzle | `dozzle-stack` | `/opt/data/dozzle-stack` | `dozzle` | `dozzle` | Central log viewer hub |
| Jellyfin | `jellyfin-stack` | `/opt/data/jellyfin-stack` | `jellyfin` | `jellyfin` | Media streaming server |
| Immich | `immich-stack` | `/opt/data/immich-stack` | `immich` | `immich` | Self-hosted photo library |
| Synapse | `synapse-stack` | `/opt/data/synapse-stack` | `synapse` | `synapse` | Matrix homeserver + Element Web (chat/federation) |
| Authentik | `authentik-stack` | `/opt/data/authentik-stack` | `authentik` | `authentik` | Identity provider — users, groups, SSO/OIDC |
| CA | `ca-stack` | `/opt/data/ca-stack` | `ca` | `ca` | Home certificate authority (step-ca) + cert-install page |
| Server env | `server-stack` | `/opt/data/server-stack` | — (operator-driven) | — | Owns the shared `/opt/data/stack-env`; no containers |

> **Home Assistant is not in this table.** Since 2026-11-23 it runs on a
> dedicated HAOS box with its own `ha` Tailscale node — LAN `192.168.1.84`,
> URLs and routing rules in [home-assistant.md](home-assistant.md). The
> `ha-stack` repo/stack is retired reference material.

### freya (Kinoite 45 — Ryzen 9800X3D, Radeon AI PRO R9700)

| Stack | Repo | Host Path (on freya) | User | Tailscale Node | Purpose |
|-------|------|----------------------|------|----------------|---------|
| Radiance | `radiance-stack` | `/opt/data/radiance-stack` | `radiance` | `radiance` | Qwen LLM inference (OpenAI-compatible API) on the R9700 — five profiles, one resident |
| Server env | `server-stack` | `/opt/data/server-stack` | — (operator-driven) | — | Owns the shared `/opt/data/stack-env`; no containers |
| ClamAV | `clamav-stack` | `/opt/data/clamav-stack` | — (operator session) | — | Downloads AV triage: containerized clamd scans `~/Downloads`, sorts scanned/quarantine; no ports, no secrets |

freya is a live tailnet node: `https://radiance.tail6a7569.ts.net` serves (the sidecar's SERVE route and `make test` health checks pass).

All repos live under `java-alchemist` on GitHub. No host ports — everything is tailnet-only via Tailscale SERVE (loopback bindings for operator tooling excepted).

## Per-Stack Documentation

Deep dives into how each stack works, its services, data layout, secrets, and gotchas:

- **[clamav-stack](stacks/clamav-stack.md)** — ClamAV download triage on freya (host-level; systemd units only)
- **[dns-stack](stacks/dns-stack.md)** — Pi-hole DNS resolver + Caddy HTTPS reverse proxy
- **[dozzle-stack](stacks/dozzle-stack.md)** — Central container log viewer hub (mTLS gRPC)
- **[home-assistant.md](home-assistant.md)** — where HA really runs: dedicated HAOS box, LAN + tailnet access paths, routing rules
- **[ha-stack](stacks/ha-stack.md)** — *(retired 2026-11-23, HA moved to the HAOS box)* HA Core + ZHA on tva; USB device passthrough via `make add-device` convention — kept as reference
- **[jellyfin-stack](stacks/jellyfin-stack.md)** — Media streaming server with VA-API transcoding
- **[immich-stack](stacks/immich-stack.md)** — Self-hosted photo library (PostgreSQL + Valkey)
- **[radiance-stack](stacks/radiance-stack.md)** — Qwen LLM inference (AMD ROCm), five profiles one resident, tailnet SERVE access
- **[daedalus-stack](stacks/daedalus-stack.md)** — Agent service (file/web tools, no code execution) behind Authentik OIDC; the one stack whose image is built from a GitHub release jar rather than pulled — watchtower cannot manage it
- **[synapse-stack](stacks/synapse-stack.md)** — Matrix homeserver (Synapse) + Element Web, federation over SERVE :8448

## Conventions and Guides

- **[conventions.md](conventions.md)** — Shared patterns every stack follows
- **[deployment.md](deployment.md)** — How setup and teardown provision/deprovision stacks (user/group creation, ownership, sudoers, secrets)
- **[new-stack-guide.md](new-stack-guide.md)** — Step-by-step to create a new container stack from scratch
- **[review-2026-11.md](review-2026-11.md)** — Full-fleet review, 2026-11-27 (per-stack findings + cross-cutting items; supersedes [audit.md](audit.md))
- **[kanban.md](kanban.md)** — Tracking projects with Hermes' built-in kanban board (CLI, boards, dependencies, agent-dispatched tasks)
- **[Daedalus design](.plans/daedalus.md)** — Historical: the 2026-11-06 fleet control-plane concept, never built. Reconciled 2026-12-30 — the ambition (daedalus understanding stack management) survives as secondary scope; the four-frontend/native-binary architecture does not. The daedalus that exists is an agent service with a narrow tool surface, designed in [`ki/docs/daedalus-plan.md`](../ki/docs/daedalus-plan.md). Machine-readable fleet definition in [fleet.yaml](fleet.yaml)

## 3rd-Party Documentation

Backed-up vendor docs for each stack's services live under `docs/<stack>-name/` in this wiki repo. Stack repos themselves stay lean (compose, Makefile, setup script only).
