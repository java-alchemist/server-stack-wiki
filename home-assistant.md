# Home Assistant (dedicated HAOS box)

Home Assistant runs on a **dedicated HAOS box**, not in the Podman fleet. It was migrated off `ha-stack` on tva on **2026-11-23**; the [ha-stack page](stacks/ha-stack.md) is kept as reference knowledge (USB passthrough convention, rootless gotchas). This page documents where HA actually runs and how to reach it.

## Where it runs

| | |
|---|---|
| Host | Standalone box running **Home Assistant OS** (full install: Supervisor + add-on store) |
| LAN | `192.168.1.84` — HA web UI on **:80**. This IP appears in exactly one place in dns-stack: the `ha.home.arpa` backends in `caddy/Caddyfile` (both the `:443` and `:80` sites). FTL carries **no** record for it — `setup.sh` resolves `ha.home.arpa` to **tva's** LAN IP, so LAN clients reach Caddy, which proxies on to the box. The IP must therefore be pinned (DHCP reservation). If it ever changes: update the Caddyfile backends, then this page. |
| Tailscale | Node **`ha`** in tailnet `tail6a7569`, registered **by the box itself** (Tailscale on HAOS). Observed 2026-12-04: machine present as `ha` but **offline** — tailnet path dead while LAN was unaffected. The official **Tailscale integration** ("Tailscale Connect") does node **serve** for you — HTTPS at `https://ha.<tailnet-domain>` with a proper Tailscale cert, no home CA needed on remote devices. The community **add-on** may not expose serve (version-dependent); at minimum it gives node reachability, so plain `http://ha.<tailnet-domain>` (port 80, encrypted by the tailscale transport) works while it's connected. |
| Management | HAOS Supervisor UI (Settings → System: updates, backups, add-ons) — **not** `make upgrade`; no stack repo/user/sidecar. HA state lives on the box; backups are HA-native (Settings → System → Backups). |

## Access paths

| Path | URL | Depends on | Notes |
|---|---|---|---|
| LAN, HTTPS | `https://ha.home.arpa` | LAN only | FTL hosts record → tva Caddy → `192.168.1.84:80`. Home CA cert — devices install the root from `http://ca.home.arpa`. **Survives tailnet + internet outages**: every hop, cert renewal included, is LAN-local. |
| LAN, HTTP | `http://ha.home.arpa` | LAN only | Caddy `:80` site — plain HTTP, no cert involved. |
| LAN, direct | `http://192.168.1.84` | LAN only | Skips dns-stack entirely — use when Caddy/Pi-hole themselves are suspect. |
| Tailnet | `https://ha.tail6a7569.ts.net` (or `http://…`) | box's Tailscale connected | Served **by the box itself**. If the URL fails to *resolve*, the box's node is offline (admin console shows `ha` greyed) — that's the box, not dns-stack. |

"Site can't be reached" for `ha.home.arpa` on a **home-Wi-Fi** device means the device is bypassing Pi-hole DNS (Android Private DNS, iCloud Private Relay, browser DoH) — FTL answers the record for LAN clients; verify with `make stats` on dns-stack or by loading `http://jellyfin.home.arpa` on the same device.

## Routing rules that keep this true

- dns-stack proxies **only** `ha.home.arpa`, to the box's **LAN IP** — deliberately not a tailnet SERVE backend, so the LAN path never depends on tailnet/internet.
- dns-stack defines **no** `ha.<tailnet-domain>` site and carries **no** FTL record for it (removed 2026-12-04; vestigial from the ha-stack era). Rationale: MagicDNS always resolves ts.net names to the node itself, so Caddy could never receive that traffic — and a home-CA cert on a ts.net name is the wrong trust domain for tailnet clients anyway.
- The `ha` tailnet name belongs to the **box**. If a tva-side service ever registers as `ha`, tailnet clients would be pointed at tva instead of HA — don't.
