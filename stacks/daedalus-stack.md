# daedalus-stack

Rootless Podman deployment of **daedalus** — the agent service with a narrow tool
surface (file read/write and web access, *no* code execution). Owns Tailscale node
**`daedalus`**; UI at `https://daedalus.tail6a7569.ts.net`.

Application repo: [`java-alchemist/daedalus`](https://github.com/java-alchemist/daedalus)
· design: `ki/docs/daedalus-plan.md` · stack repo: `java-alchemist/daedalus-stack`

Added 2026-12-30 (plan step 8). **Not yet deployed** — authored, reviewed, and
committed, but never run: the authoring environment has no container tooling.

## Why this stack is not like the others

Every other stack pulls a published image and lets watchtower keep it current.
This one cannot, for one reason: **there is no fleet registry for self-built
images.** ghcr.io would need a `write:packages` token the fleet doesn't have;
Docker Hub would put fleet-internal code on a public registry. So the jar is
published to the daedalus repo's **GitHub releases** and the image is assembled on
tva from it.

Three consequences, all of which will surprise someone the first time:

1. **`make upgrade` is not a pull.** It fetches the release jar, rebuilds the
   image, and recreates. Reading its help text as "pull latest" will confuse you.
2. **Watchtower cannot manage `daedalus-app`.** It updates published images by
   pulling them; there is nothing to pull. The app is deliberately unlabelled for
   watchtower — updating is a deliberate act, not an hourly poll. Dozzle and
   watchtower themselves are still labelled and managed normally.
3. **No separate `update` target exists**, on purpose. The sudoers rule `make
   setup` installs enumerates the allowed make targets; a target outside that list
   cannot self-escalate. Reusing `upgrade` avoids touching that rule.

## The image

`Containerfile` packages a jar; it does not compile Kotlin.

```dockerfile
FROM docker.io/library/eclipse-temurin:25-jre-noble   # tag verified on Docker Hub, not guessed
COPY daedalus.jar /app/app.jar
COPY entrypoint.sh /app/entrypoint.sh
ENTRYPOINT ["/app/entrypoint.sh"]
```

The real build needs **six sibling repos** — daedalus does `includeBuild("../ki")`,
and ki chains `tui`/`quill`/`inkwell`/`dex`. A multi-stage build would copy all six
into the context and run Gradle inside a container: slower, a large context, and a
duplicate of a build that already works on freya. So the jar is built where the
sources are and published; this stack only packages the artifact.

Two deliberate choices inside it:

- **Runs as the container's uid 0**, not a dedicated user. Rootless podman maps
  that to the host stack user, which is what keeps the bind-mounted `workspaces/`
  writable. A non-root uid maps to a subuid and loses write access. Same reasoning
  as `PUID=0` in `.env.example`.
- **`entrypoint.sh` reads the OIDC client secret** from its mounted file into
  `SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_DAEDALUS_CLIENT_SECRET`. Environment
  rather than a `--spring...` argument, because arguments are world-readable
  through `/proc/<pid>/cmdline`. Still not invisible — that is the trade the
  secrets-as-files convention makes.

## Secrets

| File | Source |
|---|---|
| `.authentik-daedalus-client-secret` | copied from authentik-stack into `$STACK_ENV_DIR` |
| `.tailscale-authkey`, `.dozzle-cert.pem`, `.dozzle-key.pem` | shared (`$STACK_ENV_DIR`) |

The client secret originates in authentik-stack's `render-apps.sh`. Cross-stack
path reads are not a thing, so the operator copies it once — `make local-setup`
fails with the exact commands if it is missing:

```bash
sudo -u authentik cat /opt/data/authentik-stack/secrets/blueprints/.oidc_daedalus_client_secret \
  > /opt/data/stack-env/.authentik-daedalus-client-secret
sudo chown root:server-stack /opt/data/stack-env/.authentik-daedalus-client-secret
sudo chmod 640 /opt/data/stack-env/.authentik-daedalus-client-secret
```

## OIDC

The Authentik app is provisioned (2026-12-30) at
`https://authentik.tail6a7569.ts.net/application/o/daedalus/` — confidential
client, authorization code, redirect
`https://daedalus.tail6a7569.ts.net/login/oauth2/code/daedalus`
(`matching_mode: strict`, so a wrong host is a login failure).

**`sub` is the username.** `sub_mode: hashed_user_id` returns `user.uid` at
authentik 2026.8 — verified in `providers/oauth2/id_token.py`, not inferred from
the enum's name. So `DAEDALUS_ALLOWED_SUBJECTS` holds readable names. A uid
outside `[A-Za-z0-9][A-Za-z0-9._-]{0,63}` is refused with 403, not sanitised, and
renaming a user orphans their workspace.

daedalus **has no unauthenticated mode**: it refuses to start without
`DAEDALUS_OIDC_ISSUER`, `DAEDALUS_OIDC_CLIENT_ID`, and the secret file, and
refuses to start without `DAEDALUS_WORKSPACE_ROOT`. Neither has a default. A
failed start naming one of those is the app working as designed.

## Workspaces

`./workspaces/` mounts at `/workspaces`; each subject gets `workspaces/<subject>`.
Provisioning is **one step**: add them to `DAEDALUS_ALLOWED_SUBJECTS` and restart.

daedalus creates the per-subject directory on first use, and it has to be daedalus
that does it. The container writes as the stack user (rootless uid mapping,
conventions §9), so a directory an operator creates by hand is owned by *them* —
the agent can read it but not write it, which presents as a confinement failure
and is a permissions one. An unlisted subject is still refused and gets nothing
created; the creation is for granted users only.

An empty allowlist refuses everyone — the safe direction for a misconfiguration,
and not a working deployment. A misspelled entry yields an empty workspace rather
than an error.

## Unverified

Recorded rather than smoothed over:

- **Nothing has run.** No container tooling existed where this was authored, so
  the compose file, setup.sh, Containerfile, and entrypoint are reviewed and
  syntax-checked (`bash -n`, YAML/JSON parse) but never executed.
- **SSE through SERVE.** The transcript page streams `text/event-stream` through
  the tailscale sidecar's proxy. If deltas arrive batched or the stream closes
  early, suspect proxy buffering before suspecting the app.
- **`DAEDALUS_API_KEY` has no path yet.** The model endpoint may need one; it is
  a credential, so it must be a file, and the mount is not written.