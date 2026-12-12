# radiance-stack

Qwen LLM inference on freya's Radeon AI PRO R9700 (AMD ROCm), served by [Radiance](https://codeberg.org/StillDeadCode/radiance) — an OpenAI-compatible API. Five model profiles (Qwen3.8-Flash-Next + four Qwen4-35B-A3B rungs/contexts), behind one port, **one resident at a time**. Own Tailscale node **`radiance`**; the API is at `https://radiance.<tailnet>.ts.net`.

## Role in the Fleet

The radiance stack provides LLM inference for the fleet: one container serves **five profiles**
from three `.rad` containers on a single RDNA4 card — `flashnext` (Qwen3.8-Flash-Next, 113 GiB) and
four Qwen4-35B-A3B entries: three share the `iq4r` container at three ceilings (`q4-32k`, `q4-64k`,
`q4-1m`), the fourth (`q5-128k`) rides the larger `iq5r` container. Aliases are `q4-32k`, `q4-64k`,
`q5-128k`, `q4-1m`, and `qwen4` (an alias of `q4-32k`, not a router — the engine has no
route-to-whichever-is-warm key). Requests are OpenAI-compatible
(`/v1/chat/completions`, `model: "<profile id>"`), so any client that speaks the OpenAI API can point
at the tailnet URL with an API key and pick a profile per request. The card holds exactly one
profile at a time — see the gotcha below before routing a harness across profiles.

Unlike the other stacks, this one is compute-bound rather than data-bound: the model file lives on a
dedicated XFS NVMe volume and is read directly (direct I/O) by the server; the routed-expert pool
(42 GiB) is pinned in host RAM so experts never leave the card.

## Architecture

```
tailnet client ──→ https://radiance.<tailnet>.ts.net   (SERVE :443 → radiance-server:8000)
                      │
                 radiance-tailscale  (userspace sidecar; node identity in ./ts_state/)
                      │  bridge network radiance-net
                 radiance-server     (ROCm on /dev/kfd + /dev/dri, GPU index 0 = R9700)
                      │  bind mount ro
                 /var/mnt/models/rad/*.rad   (3 containers, ~198 GiB; XFS NVMe, direct I/O)

operator on freya ──→ http://127.0.0.1:8000   (loopback-only binding; make status/test)
```

- Both containers are created by **`stack.sh`**, the stack's lifecycle script (raw `podman run/stop/restart`,
  config-hash recreate semantics like `up -d`). There is deliberately **no compose file**: podman-compose
  1.x never applied the compose `devices:` key, so `/dev/kfd` + `/dev/dri` could not reach the server and
  GPU mode was impossible through it (settled 2026-11-26). `make up|down|restart|upgrade|cpu|gpu|serve|
  logs|validate` all shell out to it, and the autostart unit runs `stack.sh up gpu` / `stack.sh down`.
- The server runs off upstream's `network_mode: host`, on the shared bridge instead, so the sidecar
  can proxy by container name — inference traffic is small JSON, and model I/O / KV cache never cross a socket.
- A loopback-only port binding (`127.0.0.1:8000`) keeps operator tooling working on the box itself;
  nothing is exposed to the LAN (fleet rule: no host ports).

## Services

| Container | Image | Role |
|---|---|---|
| `radiance-tailscale` | `tailscale/tailscale:latest` | Userspace tailscaled + SERVE (:443 → server:8000). Standard sidecar env block (conventions §5); serve config in `serve-config/serve.json`. |
| `radiance-server` | `stilldeadcode/radiance:latest` | Radiance engine; loads the profile a request names (`models:` in `radiance.yaml`), one resident at a time, evicting/parking as the card needs. GPU via `/dev/kfd` + `/dev/dri` device mounts, `ROCR_VISIBLE_DEVICES=0`, and — load-bearing — `--security-opt label=disable` (see the SELinux gotcha below). API key enters through the environment (`api-key-env`), never the config file — see the deviation note below. |

## Data & Secrets

| Path | What |
|---|---|
| `/var/mnt/models/rad/` | `.rad` model containers on a dedicated XFS NVMe volume (3.7 TB), mounted ro at `/models`. Operator-owned (`bfrey:ai-models`); `make download` fetches all three (flashnext 113 GiB, qwen4 iq4r 41 GiB, qwen4 iq5r 44 GiB — resumable, each labeled `container_file_t`). |
| `./radiance.yaml` | Server config: five profiles — three sharing one `.rad` at three ceilings (`q4-32k`/`q4-64k`/`q4-1m`), one on the `iq5r` file (`q5-128k`) — with `priority`, `park` mappings, `ttl`, `groups.exclusive`, port 8000, expert-pool sizing. Committed, mounted ro. Deliberately **no `defaults:` block**: every entry states `kv-cache-dtype: i8` on its own line, so editing one entry can never silently change another's per-token KV cost. `make check` validates it against the installed engine — always a throwaway container, never `podman exec` (see the gotcha below); `make check-cpu` does the same for `radiance-cpu.yaml`. |
| `./.env` | `RADIANCE_API_KEY`, GPU index, image tag, TS node vars (`TS_HOSTNAME`, `TAILNET_DOMAIN`). 640 user:group. |
| `./secrets/.tailscale-authkey` | Per-stack copy of the shared key (copy-or-fail from `$STACK_ENV_DIR`; only server-stack provisions it). |
| `./ts_state/` | Tailscale node identity (`tailscaled.state`, the default filename — no `TS_STATE_FILENAME` set) — never delete or the node gets a new hostname. |

**API-key deviation:** `RADIANCE_API_KEY` lives in `.env`, not under `secrets/`. Upstream radiance
reads the key from an environment variable named by the config's `api-key-env`; it has no file-based
secret path, so the fleet's "all credentials are files" rule is relaxed for this one value (group-readable 640, never committed).
"`never the config file`" is this stack's rule, not the engine's: `server.api-key` is a valid config
key and `--api-key` a valid flag (readable in `/proc/<pid>/cmdline`), so a config that appears
key-free is not proof that none was set. `/health` + `/ping` are keyless; `/admin/*` answers loopback
or a valid key (no separate admin token exists in the engine).

**Lifecycle deviation:** this is the one container stack with **no `podman-compose.yml`** (conventions
§layout). `stack.sh` creates both containers on the raw podman CLI, because podman-compose 1.x never
applied the compose `devices:` key — through it the R9700 is unreachable and GPU mode is impossible.
Everything the Makefile would shell out to compose for goes to `stack.sh` instead, so when comparing
this stack to the others, read `stack.sh` where the convention says `podman-compose.yml`: the flags
there are the real service definition (devices, `--security-opt`, ulimits, the loopback binding, the
config-hash recreate logic), and `stack.sh validate` replaces `compose config`.

## Operations

Standard Makefile targets apply. Radiance-specific:

| Target | Description |
|--------|-------------|
| `download` | Fetch the three model containers (~198 GiB) into `RADIANCE_MODELS` (resumable, labels each for SELinux, skips what exists; runs as operator — owns `/var/mnt/models`) |
| `check` | `radiance --check` — parse `radiance.yaml` against the installed engine and every `.rad` it names, serving nothing. Always a throwaway container with no GPU devices, never `podman exec` (after `make cpu` the running server has `radiance-cpu.yaml` at that path). Run after any config edit or `make upgrade` |
| `check-cpu` | the same engine gate for `radiance-cpu.yaml`, the config `make cpu` mounts — `check` cannot stand in for it |
| `diag` | Post-failure GPU forensics in one pasteable block: VRAM holders, container state, and the server's last startup report — reads the container's json-file log directly (`overlay-containers/<id>/userdata/ctr.log`), because `podman logs` races conmon and can come back empty |
| `rotate-key` | Generate a new `RADIANCE_API_KEY` in `.env` (shown once) and recreate the server to apply it |
| `serve` | Re-apply the tailscale serve config (restarts the sidecar) |
| `test` | Full test suite (`tests/run-tests.sh`) — first fleet stack with one: config/secrets/runtime/tailnet/autostart checks. SKIP is acceptable (e.g. model still loading); any FAIL exits non-zero. The chat-completion check takes its model from `/health`'s **resident** set and SKIPs when nothing is resident: it never cold-loads a GPU profile just to have something to ask (CPU test mode is the deliberate exception — one small profile, cold load is the smoke test) |

Model load takes minutes after every container start — the healthcheck allows a 15-minute
`start_period`, so `make status` will report "not answering yet" for a while. That is normal, not an error.

## Gotchas

- **Kinoite host:** no dnf — host tools are layered with `rpm-ostree ex <pkg>` (e.g., `sudo rpm-ostree ex make`, effective after reboot).
- **GPU index 0 only.** The R9700 is `pci-03:00.0` → `renderD128`; the Granite Ridge iGPU (index 1) must not be used (`ROCR_VISIBLE_DEVICES=0`).
- **Model generation:** the engine (radiance 2.x, what `latest` ships) refuses block-FP8/E4M3 containers at startup — the old `qwen3.8-next-flash-fp8-iq4r-moe.rad` (a 1.x container) will not load. The working file is `qwen3.8-next-flash-iqr-v4.rad`.
- **Five profiles, ONE resident — the routing gotcha.** Every profile takes more of the 31.86 GiB card than remains once another is up (flashnext 31.05 GiB measured, `q4-32k` ~25, `q4-64k`/`q4-1m` ~26, `q5-128k` ~27 GiB), so a request for an idle profile evicts the resident one: seconds when it is parked in host RAM, ~17-19 s when it is re-read from its container. **Since 2026-12-12 every qwen4 profile is `park: { ram: never }`** — an evicted qwen4 releases its host copy, so switching to one always pays the container read; only flashnext keeps a RAM park copy (its 42 GiB `host-pool-mib` expert pool is serving config, not parking, and stays). Rationale: keep the fleet's pinned host total near ~70 GiB instead of ~110. Eviction order is `pin` → lowest `priority` → reload cost × recency (`MULTIMODEL.md` §8.3), and **no profile in `radiance.yaml` sets `priority`** — an earlier revision ranked them 60/50/40/10, which would have broken the fleet it was meant to protect: §6.4 says a model never displaces one of equal or higher priority and waits out `load-timeout` instead, so a cold `q4-1m` behind a warm `q4-32k` could never load at all (upstream: "A fleet in which every model should be reachable gives its entries no `priority`, and the least recently used gives way"). Nothing needs a ranking to stop thrashing: a model that just served holds its card for a *quantum* — 4× its restore cost, 5-30 s (§8.3) — so a second profile's demand waits once instead of ping-ponging. `groups.one-r9700.exclusive` is what makes two concurrent requests for different profiles serialize instead of both reaching for the card mid-load (a load that loses that race dies with a bare "device error" and crash-loops). **There is no swap-hold timer** — that key does not exist in the engine; `ttl` is the only timer and it points the other way (idle → park), set on `q4-1m` alone. **A harness that alternates profiles per call pays a swap per call** — batch subtasks per profile, and route to a warm one first: `GET /health` (no key) names the resident set, `GET /v1/models/<id>` reports one profile's state *without loading it*, `GET /admin/fleet` shows the card ledger. The engine never picks a quant or a context ceiling for you; the request's `model` field does.
- **`q4-1m` failed "startup failed with unsupported" until `max-num-batched-tokens` dropped to 2048 (2026-12-12).** Not RAM, not a missing kernel, not effort: the QSA score plane is `--max-num-batched-tokens` rows × (`max-model-len` ÷ compress ratio 4) × 4 B and must stay **under 4 GiB** (uint32 indexing). At 1M ctx the fleet default of 4096 rows made it exactly 4 GiB — the arch plugin's declare returned `RAD_E_UNSUPPORTED`, which the fleet surface prints as the generic "unsupported (see the log)"; the actual line is `the QSA score plane would be 4096 MiB … Lower either`, in the container log directly above the `rad_arch_declare` error (visible via `make diag`). The fix lowers rows, keeping the full 1M: plane = 2048 × 262144 × 4 B = 2 GiB. The other four profiles are nowhere near the ceiling (≤ 781 MiB) and keep 4096. Rule of thumb for any future long-context entry: `max-num-batched-tokens ≤ 4 GiB ÷ (max-model-len/4 × 4 B)`.
- **Profile edits reload in place; `server:` edits do not.** `POST /admin/reload` (or `SIGHUP`) re-reads `radiance.yaml`, validates it whole, then per entry: unchanged → untouched, limit-only change → applied in place, anything else → drained and re-registered cold, added → cold, removed → 404 (`MULTIMODEL.md` §10). `defaults:` and `groups:` reload too. The one refusal is any `server:` key other than `log` — it answers with that reason, so a port change is a `make restart`. Admin routes need no separate credential: `/admin/*` answers loopback or a valid API key, and `/health` is keyless.
- **Three entries, one file, three engines:** `q4-32k`/`q4-64k`/`q4-1m` all point at `qwen4-35b-a3b-iq4r-v4-df2.rad`. Each entry is its own engine with its own weight copy (upstream `MULTIMODEL.md`'s component list: "Engine: one per *loaded* model entry. It owns its TP ranks, pools, scheduler and step loop"), so the entries differ only in `max-model-len`/`max-num-seqs`/KV mode — never in weights. Memory scales with `max-num-seqs × max-model-len` (7.4 KiB per token at i8 KV resident, or 6.0 KiB host + 1.33 KiB VRAM when `kv-resident` streams it: `KV-STREAMING.md` §2). That product, not the context length, is the number to check — and the per-profile GiB figures are **floors, not footprints**: `memory.gpu-headroom-mib` lets the engine spend everything left on pools/graph capture/checkpoint staging, so each profile fills toward the ceiling (flashnext: estimated ~20, measured 31.05 GiB). What a profile really got is in its own load log — the `kv:` line names the SHARE of `max-num-seqs × max-model-len` the KV pool backs (`GUIDE.md` §7.3); below 100 % lower one of the two on that entry. Profiles load on demand, so that line appears when a profile is first requested, not only at startup.
- **Qwen4 needs radiance ≥ 2.6.0** (tagged 2026-12-05, the same release that added the `qwen4_moe`/`qwen4exp` arch). `make upgrade` pulls `:latest`; confirm the running engine via `GET /version` before blaming a config edit.
- **The engine's parser, not the docs' prose, is the key authority.** `core/fleet/config.cpp` refuses any unknown key and any key at the wrong level, and a config written from memory of the docs can carry keys that exist nowhere: `scheduler.swap-hold`, a per-model `kv-host-tokens` and a `pool:` virtual-id entry all looked plausible, appeared in this stack's `radiance.yaml`, and none of them exist — as does the scalar form `park: ram` (`park` is a mapping of `vram:`/`ram:`/`restore:`; `ram` takes `required`/`allowed`/`never`). Conversely `ngram-placement` and `checkpoint-slots` are real even though `GUIDE.md` §2's table omits them. The cheap checks: `make check` (engine `--check`, refuses unknown keys), and against the installed image `podman run --rm "${RADIANCE_IMAGE:-stilldeadcode/radiance:latest}" --help | grep -i <key>` — the image's `ENTRYPOINT` is `radiance` (`Dockerfile:310`), so pass the flag, not the binary (upstream's `DOCKER.md` snippet shows `docker run … radiance --config …`, which reads as the doubled form). `MULTIMODEL.md` §4.3 is the per-level key table; the local source checkout used while writing this page was 2026-11-24 (`1c104de`), older than the `:latest` image, so a key that *newer* engines added can only be settled on the box.
- **All 15 Qwen4 IQR-V4 rungs live in one HF repo** (`StillDeadcode/qwen4-35b-a3b-iqr-v4`); the *file* name picks the rung. A wrong repo name in a download URL comes back as **401**, not 404, so it reads like a credentials problem — check the repo path first.
- **No dozzle-agent yet:** freya is a live tailnet node (`radiance.<tailnet>.ts.net` serves), but this stack still does not run a dozzle agent — its containers are invisible to the central log viewer until freya's `$STACK_ENV_DIR` has the shared mTLS pair (generated by dozzle-stack's bootstrap).
- **Group model (freya variant):** a single `radiance-stack` group covers both repo management and `.env`/`secrets/` access for operator + stack user, instead of tva's split (`server-stack` shared for the repo, per-stack group for secrets). The stack user additionally joins the fleet-wide `server-stack` group so it can read shared secrets from `$STACK_ENV_DIR` (files are `root:server-stack` 640) — bootstrap adds this and re-bootstraps automatically if it is missing.
- **SELinux (Kinoite, enforcing):** confined containers cannot write to `usr_t`-labeled dirs even with correct ownership — the sidecar died with `mkdir /var/lib/tailscale/dns-cache: permission denied`. Bootstrap/local-setup apply the private container label (`chcon -Rt container_file_t ts_state/`, recursive so state files inside keep it); if a recreated dir loses it, re-run `make setup`.
- **GPU mode needs `--security-opt label=disable` (settled 2026-11-27).** Fedora's container SELinux policy denies KFD *virtual-memory ioctls* from the confined domain, and the HSA runtime reports that denial as a memory fault — so every symptom looked like a driver/VRAM problem: `Memory critical error ... Reason: Memory in use` on most models, `router_gemm_topk_scatter_bf16 ... device error` at kernel init on flashnext, both with the card 100% idle. Proof chain: `r4d_selftest` fails **351/351** rows confined, passes **351/351** with `label=disable`, passes on the host with the same binary and HIP libs — so it was never the card, driver, ROCm version or contention. `stack.sh` adds the flag to GPU-mode containers; if GPU mode breaks again on a fresh kernel/policy, re-run the self-test both ways before blaming the stack. Cost, stated plainly: this disables SELinux *labeling* (MCS/MLS) for that container — it stays confined as `container_t` and keeps whatever seccomp profile is set, but it is no longer level-bound, so it can reach the KFD node. Narrowing it (a policy module granting `container_t` the KFD ioctls, or `virt_use_devices`) is worthwhile follow-up, not a free win.
- **podman ≥ 6 inspect lies about devices:** `HostConfig.Devices` is always `[]` even when the container was created with `--device` (verified on podman 6.2 — the only trace is in `.Config.CreateCommand`). Device checks must run INSIDE a running container (`podman exec <c> busybox test -e /dev/kfd` — **`busybox`**, because the radiance image ships no standalone `test` binary and a bare `test` fails with 126 and stderr suppressed, which reads as "GPU mode broken" on a healthy container) and retry across crash-loop gaps; never trust the inspect JSON.
- **`make cpu` swaps the mounted config, not just the devices.** `stack.sh up cpu` mounts `radiance-cpu.yaml` at the *same* path (`/etc/radiance/radiance.yaml`) and serves only `minicpm5-2b` on CPU kernels — it exists so the test suite can run without unloading LM Studio. So anything that reads that path **inside the container** sees a different file than the repo's GPU config: `make check` sidesteps it by always starting its own container, and `tests/run-tests.sh` skips profile coverage (11b) and the GPU-profile checks (8b) when `/dev/kfd` is missing in the container — the mode cannot be read from `podman inspect` (see above). A "config validates" line from an exec-based check after `make cpu` proves nothing about `radiance.yaml`.
- **R9700 VRAM coexistence:** flashnext **measured 31.05 GiB** on a clean card (25.8 s to `ready`) — the `q4-*` profiles estimate ~25-26 GiB and `q5-128k` ~27 (weights + KV + graph capture; the engine prints its resolved ledger at load, and that number is the one to trust). Either way: + LM Studio's Qwen3.8-27B (~17+ GiB) > 31.86 GiB — one big tenant per card, and no two profiles share it. `make vram` and `make status` probe for 28 GiB free, which covers every profile by estimate; flashnext is the exception, since it takes nearly the whole card, so for it the only question is whether anything else holds any. Unload LM Studio before `make gpu` and keep it unloaded until `/health` is OK; VRAM grabbed mid-load kills the load with a bare "device error" (kernel init refuses the instance) and the container crash-loops until the card frees up. Note: any diagnostic run *during* a Bionic session necessarily sees LM Studio loaded — check `make vram` at the moment that matters.
- **ts_state/ CONTENTS must stay stack-user-owned.** The bootstrap's recursive repo chown re-owns everything — including runtime state. Older versions re-asserted only the *directory*, leaving `tailscaled.state` operator-owned; tailscaled then could not open it, fell back to an in-memory store, and lost the tailnet node identity on every restart (`store.New failed ... permission denied`, sidecar crash-looping). Bootstrap now re-asserts recursively (`chown -R`, `chcon -Rt`), SELFHEAL fails closed when any file under `ts_state/` is not owned by the stack user (printing the exact fix command), and test #4 verifies contents ownership + label. On an old install: `sudo chown -R radiance:radiance-stack ts_state/`, or delete the state file for a fresh tailnet identity.
