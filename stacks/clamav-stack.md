# clamav-stack

ClamAV directory watch-and-triage on **freya** (Kinoite). No Tailscale node,
no UI, no ports — a containerized `clamd` scans finished files in
**operator-chosen watched directories** and quarantines infected ones.

## Role in the Fleet

Protects the operator's workstation rather than serving the tailnet. v2
(2026-11-29): **ephemeral-client multi-watch**. Watches are opt-in per
directory (`make add-watch DIR=...`, `make setup` configures none); every
finished file in a watched dir is scanned and sorted —
clean → `~/downloads-scanned/<watch>/`, infected →
`~/downloads-quarantine/<watch>/`, scan error → stays put, journal alert.
History: native host-stack → v1 container (single Downloads mount) → v2.
Branch `host-stack` preserves the native design.

```
watched dirs (registry: ~/.config/clamav-stack/watches.list)
  └─ downloads-scan-<label>.path ×N ──trigger──> shared downloads-scan.service
        per pass: throwaway client container                    │ podman run --rm
        (mounts ONLY that dir, ro, same path) ──TCP (bridge)──> [clamav-clamd]
        host-side moves (operator): clean → downloads-scanned/<label>
                                    infected → downloads-quarantine/<label>
```

## Services

| Container | Image | Role |
|---|---|---|
| `clamav-clamd` | `clamav/clamav:1.4` (floating minor via `CLAMAV_TAG`) | scan daemon + DB updater. **Mounts nothing user-owned** — only `clamav-db/`. No published ports; reachable via `podman exec` (ping) and bridge-internal TCP from clients only. |
| *(ephemeral client)* | same image, `--rm` | one per watched dir per pass; mounts that dir read-only, `label=disable`, `--pull never`; scans with `clamdscan --stream --config-file=<generated TCPSocket/TCPAddr conf>` — the daemon never opens user paths and clamdscan has no TCP CLI flags. |

Host-side (user-scope systemd + linger, rendered from `systemd/` templates):
`clamav-stack.service`, `clamav-stack-freshclam.timer`, one
`downloads-scan-<label>.path` per watch → shared `downloads-scan.service`,
`~/bin/downloads-scan.sh`.

## Data

| Data | Location | Notes |
|---|---|---|
| Virus DB | `./clamav-db/` bind → `/var/lib/clamav` (~110 MB as deployed) | engine's ONLY mount; survives recreate |
| Watch registry | `~/.config/clamav-stack/watches.list` (`label|/abs/dir`) | managed ONLY via add-watch/remove-watch (exact-match awk lookups) |
| Clean / quarantined | `~/downloads-scanned/<label>/`, `~/downloads-quarantine/<label>/` | per-watch subfolders avoid cross-dir clashes; never removed by teardown |
| Config | repo `.env` → rendered `~/.config/clamav-stack/scan.env` | sort dirs, tag, container name |

## Secrets

None. No `secrets/`, no `shared-deps` reads; egress is freshclam's DB pulls
only (clients are local `podman run`s).

## Deliberate deviations

Operator session instead of stack user — moves must happen inside a `0700`
operator home, and v2 removes the original counterargument: the engine
container mounts no user data at all, so the split-engine/mover isolation a
stack user would buy is already achieved by construction (an escape sees
only the DB). No tailscale/serve (no network surface — clamd TCP is
bridge-internal); no dozzle-agent (freya lacks the mTLS pair — radiance
precedent); no watchtower (desktop; timer handles the security-relevant DB
freshness).

## Gotchas

- **Streaming model**: client reads + ships bytes (`--stream`); daemon opens no
  user paths. Same-path mount kept only for result-line/move consistency.
  Top-level files only.
- **Engine address discovery**: scan script resolves the daemon's bridge IP
  via `podman inspect` and the network name via `podman network ls | grep
  _clamav-net$` — project rename would still resolve.
- **Watch units are many-to-one path→service**; systemd serializes passes
  (oneshot), trigger-limited 30/min per watch.
- **`label=disable`** on daemon AND clients (home files are `user_home_t`;
  `:z` is one-shot and misses later files). Rootless userns kept.
- First boot slow (freshclam ~200 MB gates the first ping).
- One-time verify after first timer fire: DB hot-reload without restart
  (`clamdscan --version` advances); else add restart to `update-db.sh`.
- v1→v2 migration: `git pull && make local-setup && make down && make up`,
  then `make add-watch DIR=~/Downloads` (v2 watches nothing by default).
  legacy `downloads-scan.path` retired automatically by local-setup.

## First-deploy lessons (2026-11-29, v1 cycle)

`make setup` ran only bootstrap — an `exec` swallowed the local-setup half
(never `exec` a sudo'd sub-phase that has steps after it); root-owned clone
under `/opt/data` broke `.env` (bootstrap now self-heals ownership,
jellyfin-style); `clamdscan --ping` requires `=N`; Makefile recipes must
never be wrapped in `$$( ... )` (output gets executed); the watcher runs the
**installed copy** in `~/bin` — re-run `make local-setup` after pulls that
touch it.

## Verification status

**v2 VERIFIED on freya 2026-11-30** — `instream(10.89.1.3):
Eicar-Test-Signature FOUND` + file in `downloads-quarantine/downloads/`:
watches, ephemeral clients, streamed TCP scans, parsing, and moves all
proven live. v1 verified 2026-11-29 (unix-socket form). Open: DB hot-reload
after first timer fire (expected fine — entrypoint freshclamd hot-swaps DBs
at runtime). **Next: v3 = dedicated `clamav` user for the engine** (fleet
doctrine — the v2 design removed the last technical blocker; operator
explicitly requested the split 2026-11-29).

**ClamAV CLI hard facts (2026-11-29, from source + live, cost three debug
cycles):** clamdscan has NO `--tcphost`/`--tcpport` — connection params come
only from a parsed (clamd-style) config file, passed via `--config-file`
which REPLACES the stock conf. If `LocalSocket` is set (image default always
sets it; stock path is `/tmp/clamd.sock`) clamdscan uses the unix socket with
no TCP fallback. `--ping` requires `=N`. Server side: the image's stock
clamd.conf **already enables TCPSocket 3310 / INADDR_ANY** — no env override
needed; the entrypoint's `CLAMD_CONF_*` mechanism is CASE-SENSITIVE and a
mismatched name gets appended verbatim → clamd exits on the unknown
directive, but freshclamd keeps the container "Up (starting)" — silent
failure mode, check `make logs` not just `make status`.
