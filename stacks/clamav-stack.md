# clamav-stack

ClamAV download triage on **freya** (Kinoite). No Tailscale node, no UI, no ports —
a containerized `clamd` scans finished downloads and quarantines infected ones.

## Role in the Fleet

Protects the operator's workstation rather than serving the tailnet: every finished
file in `~/Downloads` is scanned by `clamd` (official `clamav/clamav` image, rootless
podman) and sorted — clean → `~/downloads-scanned`, infected → `~/downloads-quarantine`,
scan error → stays put and hits the journal. A **host-stack rebuilt as a container
stack** (2026-11-29): the original native/rpm-ostree design is preserved on branch
`host-stack` and its README carries the migration/cleanup notes.

```
browser ──> ~/Downloads ──(downloads-scan.path, host user unit)──> scan script
             │  (ro bind mount, same path)                              │ podman exec
             ▼                                                          ▼
        [clamav-clamd: clamd + freshclam]  <──────────────────── clamdscan
                                     clean ──> ~/downloads-scanned (host-side mv)
                                  infected ──> ~/downloads-quarantine
```

## Services

| Container | Image | Role |
|---|---|---|
| `clamav-clamd` | `clamav/clamav:1.4` (floating minor via `CLAMAV_TAG`) | scan daemon + DB updater; **no published ports**, reached only via `podman exec`. Downloads mounted read-only — the engine cannot write to user data. |

Host-side (user-scope systemd + linger, rendered from `systemd/` templates by `local-setup`):
`clamav-stack.service` (compose autostart), `clamav-stack-freshclam.timer` (twice-daily
`exec freshclam`), `downloads-scan.path`/`.service` (watcher), `~/bin/downloads-scan.sh`.

## Data

| Data | Location | Notes |
|---|---|---|
| Virus DB | `./clamav-db/` bind mount → `/var/lib/clamav` (~200 MB) | entrypoint chowns in-userns; survives recreate |
| Clean / quarantined files | `~/downloads-scanned/`, `~/downloads-quarantine/` | operator data; never removed by teardown; `make status` warns while quarantine non-empty |
| Config | repo `.env` → rendered `~/.config/clamav-stack/scan.env` | paths, `CLAMAV_TAG`, container name |

## Secrets

None. No `secrets/`, no `shared-deps` reads; egress is freshclam's DB pulls and
the docs' EICAR URL only.

## Deliberate deviations

Operator session instead of stack user (must move files inside a `0700` operator
home — foreign-user + rootless mounts can't); no tailscale/serve (no network
surface); no dozzle-agent (freya lacks the shared mTLS pair — radiance precedent);
no watchtower (desktop — `make upgrade` is deliberate; DB freshness is handled by
the timer, which is the security-relevant half).

## Gotchas

- **Same-path bind mount is the contract**: clamd opens pathnames as supplied by the
  client; compose mounts `DOWNLOAD_DIR` identically inside and out.
- **SELinux `label=disable`** on this container only: freshly downloaded files inherit
  `user_home_t`, which a confined container can't read, and `:z` relabeling is a
  one-shot that misses files created after boot. Rootless userns containment stays.
- First boot is slow: entrypoint freshclam (~200 MB) gates the first ping; watcher
  waits ~7 min, `make status` narrates.
- Ping probe tries unix socket then TCP `127.0.0.1:3310` — image behavior varies by
  version, so the design doesn't assume.
- One-time verify after first timer fire: does the loaded DB hot-reload
  (`clamdscan --version` advances)? If not, `NotifyClamd` is unset in the image →
  add a `podman restart` to `scripts/update-db.sh`.
- First-deploy bugs fixed 2026-11-29 before cutover: `make setup` ran only
  bootstrap (an `exec` swallowed the local-setup half — same class of bug any stack
  must avoid: never `exec` a sudo'd sub-phase that has steps following it), and a
  root-owned clone under `/opt/data` broke `.env` writing. bootstrap now self-heals
  repo ownership to the operator, jellyfin-prerequisite-check style.

## Verification status (2026-11-29)

Scripts clean; `status.sh` verified to fail correctly on a podman-less host. **No
end-to-end run on freya yet** — first run must confirm image pull (`1.4`), socket vs
TCP, and DB hot-reload. Go-live gate: first green `make status` + EICAR acceptance
test. The earlier native bootstrap on freya (freshclam failing, unresolved) is
abandoned by this design — run the README's migration cleanup, then `make setup`.
