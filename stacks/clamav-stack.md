# clamav-stack

ClamAV download triage on **freya** (Kinoite). No Tailscale node, no UI, no containers — it watches `~/Downloads` and quarantines infected files.

## Role in the Fleet

The first **host-level** stack: instead of serving a service over the tailnet, it protects the operator's workstation by scanning every finished download with ClamAV and sorting it out of harm's way. Closest structural precedent is `server-stack` (operator-driven, `containers: false`, no dedicated stack user).

```
browser ──> ~/Downloads ──(downloads-scan.path)──> downloads-scan.service
                                                    └─ clamdscan ─┬─ clean    → ~/downloads-scanned
                                                                  ├─ infected → ~/downloads-quarantine
                                                                  └─ error    → stays put, journal
```

## Components

| Unit | Scope | Role |
|---|---|---|
| layered RPMs `clamav clamd clamav-update` | root | engine + daemon + DB updater — `rpm-ostree install`, one reboot |
| `freshclam.service` + `.timer` (system, from this repo) | `clamupdate` | twice-daily virus-DB update; **Fedora ships no freshclam unit** |
| `clamd@scan.service` (packaged) | `clamscan` | scan daemon, unix socket `/run/clamd.scan/clamd.sock`, no TCP |
| `downloads-scan.path` + `.service` (user) | operator | watches `~/Downloads` (`PathChanged`), runs the scanner oneshot |
| `~/bin/downloads-scan.sh` | operator | clamdscan + sort logic; skips in-flight browser temp files |
| ACLs + `clamd_read_user_content` SELinux bool | — | grants the `clamscan` daemon read access into the `0700` home |

## Data

| Data | Location | Notes |
|---|---|---|
| Virus DB | `/var/lib/clamav/` (~200 MB) | owned by `clamupdate`; **clamd refuses to start without it** |
| Clean files | `~/downloads-scanned/` | operator data, never touched by teardown |
| Quarantined files | `~/downloads-quarantine/` | kept on disk (not deleted); `make status` warns while non-empty |
| Scanner config | repo `.env` → rendered to `~/.config/clamav-stack/scan.env` | `DOWNLOAD_DIR` / `SCANNED_DIR` / `QUARANTINE_DIR` |

## Secrets

None exist. No `secrets/`, no `shared-deps`, nothing from `$STACK_ENV_DIR`. The EICAR URL is the only egress besides freshclam's DB pulls.

## Ops

`make status` (graded health check), `make logs`, `make update-db`, `make up`/`down`/`restart` (watcher), `make local-setup` (re-converge after pull), `make teardown` (keeps data; prints the `rpm-ostree uninstall` line).

**Acceptance test:** drop `https://secure.eicar.org/eicar.com.txt` into `~/Downloads` → it must reappear in `~/downloads-quarantine` within seconds.

## Gotchas

- Fedora's `/etc/freshclam.conf` and `/etc/clamd.d/scan.conf` ship with `Example` set — both binaries refuse to run until it is commented out (bootstrap does this).
- **clamd exits at startup when zero virus databases exist** — a failed `clamd@scan` on a fresh install, before the first freshclam run, is expected, not a bug.
- `TCPServer` enabled without `TCPPassword` = startup fatal. Bootstrap comments out `TCPServer` (socket-only).
- Scan daemon runs as `clamscan`: needs home traverse ACL (`--x`), `rX` ACL + **default ACL** on `~/Downloads`, and `setsebool -P clamd_read_user_content on` — missing any yields "Permission denied" scan errors that masquerade as ClamAV bugs.
- Fedora `clamav-update` ships **no** freshclam systemd units (Debian-only packaging nicety); without the repo's timer the DB rots silently and scans go stale — `make status` checks DB age for exactly this.
- `clamonacc` (fanotify on-access) deliberately rejected: can block opens but cannot move files to quarantine, and fires on partial downloads.
- Watcher is a **user** unit: active only during an operator login session (correct for a desktop; no linger).

## Verification status (as of repo creation, 2026-11-29)

Scripts syntax-clean; `status.sh` verified to fail correctly (exit 1, no crashes) on a ClamAV-less host. First real bootstrap on freya was in progress when this repo was cut — freshclam's first run had just failed (debug pending) and the EICAR acceptance test has **not yet passed**. Treat the first `make status` green + EICAR test as the go-live gate.
