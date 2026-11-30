# clamav-stack

ClamAV directory watch-and-triage on **freya** (Kinoite). No Tailscale node,
no UI, no exposed ports — a containerized `clamd` scans finished files in
**operator-chosen watched directories** and quarantines infected ones.
**v3 two-user model:** engine as dedicated `clamav` user, watcher as operator.

## Role in the Fleet

Protects the operator's workstation rather than serving the tailnet. Watches
are opt-in per directory (`make add-watch DIR=...`, `make setup` configures
none); every file in a watched dir, at ANY DEPTH, is scanned. **Clean files stay
put** (verdict cached per mtime+size, `scan-cache`); only infected files move
→ a hidden **`.quarantine/` subfolder inside that watched dir** + journal
alert; scan errors stay put, uncached. History: native host-stack → v1
container (single Downloads mount) → v2 ephemeral clients (2026-11-29,
EICAR-verified 11-30) → v3 user split → in-place-clean + per-dir
`.quarantine/` (2026-11-30).
Branch `host-stack` preserves the native design.

```
OPERATOR (bfrey)                              STACK USER (clamav)
watches ──> downloads-scan.service ──> per-dir throwaway clients
              (mount dir ro, --network host, clamdscan --stream
               with generated --config-file) ──TCP 127.0.0.1:3310──> [clamd]
              clean: stays (cached); infected moves as     owns ONLY
              operator → <watched dir>/.quarantine/        clamav-db/
```

## Services

| Container | Image | User | Role |
|---|---|---|---|
| `clamav-clamd` | `clamav/clamav:1.4` (`CLAMAV_TAG`) | `clamav` | scan daemon + DB updater. Mounts only `clamav-db/`; TCP published `127.0.0.1:3310` only. |
| *(ephemeral client)* | same, `--rm` | `bfrey` | one per watched dir per pass; dir mounted ro, `label=disable`, `--pull never`; `clamdscan --stream --config-file=<generated>` — daemon never opens user paths, clamdscan has no TCP CLI flags. |

Units: engine trio (`clamav-stack.service`,
`clamav-stack-freshclam.{service,timer}`) renders into
`/var/lib/clamav-stack/.config/systemd/user` (linger on); watcher units
(`downloads-scan.service` + `downloads-scan-<label>.path` ×N) into the
operator's unit dir, plus `downloads-scan.timer` (6h recursive sweep — path
units only react to the watched dir's own top level).
`/etc/sudoers.d/clamav-stack-ops` = jellyfin pattern:
`bfrey ALL=(clamav) CWD=<repo> NOPASSWD:` + explicit `make` verb list
(`stack-setup stack-teardown up down restart upgrade update-db logs
engine-report`); Makefile guard recipes self-escalate via `sudo -n -H -u
`make scan PATHS=...` (operator-side, not escalated) = on-demand recursive scan
of any path; shares the verdict cache; exit 2 when infections were found.
clamav` (the `-H` matters: engine podman needs HOME=/var/lib/clamav-stack and
a clean XDG_RUNTIME_DIR).

## Watch-dir doctrine (freya, 2026-11-30)

Watch **landing zones** — where untrusted bytes actually arrive — not
warehouses. Per user:

- **bfrey**: `~/Downloads`, `~/Pictures`, `~/Documents` (+ `~/Desktop`
  optional; skip `~/Videos`/`~/Music`/`~/Public` until something lands there —
  adding later is one command, recursion covers subfolders from day one).
- **`clamav` (stack user)**: NOTHING, deliberately — its home holds only
  engine state; files landing there would mean the isolation boundary already
  broke (daemon mounts zero user data; the mover never runs as it).
- **root**: nothing — rootless watchers can't see `/root`, and scanning `/tmp`
  means moving files out from under other programs.

**Never-watch:** `~/.local/share/containers` (podman storage — contains the
engine's own image layers), any dot-dir/app-data (`~/.thunderbird`,
`~/.cache`, browser profiles — attachments are scanned where SAVED, not where
journaled), game libraries / VM images / source checkouts (`~/IdeaProjects` —
high churn, signature scans give little; ad-hoc `make scan PATHS=<clone>`
instead, cache makes repeats free).

Watches are **per-user by construction** (path units + movers run in each
human's own session): a second human account = that user runs their own
`make local-setup` + `add-watch` (with their own sudoers line — bootstrap
generates it for `SUDO_USER`). Single-operator is a design property, not
happenstance.

## Data

| Data | Location | Notes |
|---|---|---|
| Virus DB | `./clamav-db/` bind → `/var/lib/clamav` | owned `clamav:clamav` (bootstrap enforces); engine's ONLY mount; survives recreate |
| Watch registry | `~/.config/clamav-stack/watches.list` (`label|/abs/dir`) | managed ONLY via add-watch/remove-watch (awk exact match) |
| Quarantined | `<watched dir>/.quarantine/` | the ONLY moved files; hidden, never re-scanned, kept by teardown |
| Clean verdict cache | `~/.config/clamav-stack/scan-cache` (`mtime\|size\|path`) | unchanged files never re-streamed |
| Config | repo `.env` → `~/.config/clamav-stack/scan.env` | group-readable (no secrets); seam fixed 127.0.0.1:3310 |
| Client conf | `~/.config/clamav-stack/client.conf` | regenerated per pass; forces TCP past stock LocalSocket |

## Secrets

None. No `secrets/`, no `shared-deps` reads; egress is freshclam's DB pulls
only.

## Deliberate deviations

- Watcher half stays operator-scoped — moves/path-watches live in the `0700`
  home; a service user would need standing ACLs into it (defeats the split).
  Doctrine's container-runtime rule is satisfied: the ENGINE runs as `clamav`.
- No tailscale/serve (no network surface); no dozzle-agent (freya lacks the
  mTLS pair — radiance precedent); no watchtower (desktop; timer keeps the
  DB fresh twice daily).

## Gotchas

- **Stack user is NOT `--system`** — system accounts get no subuid/subgid
  range and rootless podman refuses; regular nologin user with
  `--home-dir /var/lib/clamav-stack --create-home`.
- **Escalation must use `sudo -H`** (HOME + XDG_RUNTIME_DIR notes above);
  sudoers rule is CWD-pinned, so run `make` from the repo. **Sudoers matches
  make's EXACT argv** — `make --no-print-directory X` ≠ `/usr/bin/make X`
  (falls through to password prompt; the jellyfin "no overrides forwarded"
  trap, hit live 2026-11-30).
- **The image runs a RESIDENT freshclamd** that flocks
  `/var/log/clamav/freshclam.log` — manual/timer `freshclam` execs must pass
  `--logfile=<other file>` or they die with "Failed to lock the log file"
  (update-db.sh does; do not "fix" by killing the daemon, it IS the updater).
- **Streaming model**: client reads + ships bytes; daemon opens no user paths.
  Same-path mount kept for result-line/move consistency only. Scans are
  RECURSIVE (`.quarantine` pruned; chunks of 400 files per client); moves
  into `.quarantine/` preserve relative path.
- **ClamAV CLI hard facts (source + live verified, cost three debug cycles):**
  clamdscan has NO `--tcphost`/`--tcpport`; `--config-file` REPLACES stock
  conf; `LocalSocket` set ⇒ unix-only, no TCP fallback; `--ping` requires
  `=N`. Image stock clamd.conf already serves TCP 3310; `CLAMD_CONF_*` env
  overrides are CASE-SENSITIVE — wrong case appends verbatim, clamd exits on
  the unknown directive while freshclamd keeps the container "Up (starting)"
  (silent failure: trust `make logs`, not `make status` alone).
- **Watch units are many-to-one path→service**; systemd serializes passes;
  trigger-limited 30/min per watch.
- **`label=disable`** on daemon AND clients (`user_home_t` unreadable by
  confined containers; `:z` is one-shot). Rootless userns kept.
- First boot slow (freshclam ~200 MB gates first ping); DB reload ~1-2 min
  after every recreate — scan script's readiness loop absorbs both.
- **On-access scanning (clamonacc) considered & declined (2026-11-30):** Fedora's
  `clamav` RPM ships clamonacc + units BY DEFAULT (`%bcond_without clamonacc`),
  so packaging is a non-issue (`rpm-ostree install clamav` + reboot). The real
  costs: it must run as a root system daemon (fanotify FAN_OPEN_PERM — can't be
  confined to the stack user or container), it reads a HOST clamd.conf that
  would have to point at our container's 127.0.0.1:3310, its preferred
  FD-passing transport needs a shared unix socket (impossible over our TCP
  seam — must verify streaming mode works), and PERM-event watching blocks
  every opener on the watched trees. Model C rejected; sweep timer stays.
- One-time verify after first timer fire: DB hot-reload without restart.
- The watcher runs the INSTALLED script copy (`~/bin`) — `make local-setup`
  after pulls touching `scripts/downloads-scan.sh`.

## Fleet-convention practices demonstrated (adopt elsewhere)

Jellyfin-pattern two-tier ownership (`bfrey:clamav` 2775; operator owns code,
stack user owns runtime state); CWD-pinned sudoers verb allowlist + Makefile
guard escalation; `@bash ./setup.sh <verb>` targets; bootstrap self-heals
ownership.

## Verification status

**v2 VERIFIED on freya 2026-11-30** (`instream(10.89.1.3):
Eicar-Test-Signature FOUND` + file in `downloads-quarantine/downloads/`):
watches, ephemeral clients, streamed TCP scans, parsing, moves — all live.
**v3 (user split) pending first-run checks:** bootstrap (user/linger/sudoers),
engine as `clamav` w/ published loopback port, clients via `--network host`,
escalated `make status/logs`. Open: DB hot-reload after first timer fire
(expected fine — entrypoint freshclamd hot-swaps DBs).
