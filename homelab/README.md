# Puck — OpenClaw creative agent

This is **Leo's fork-equivalent of [openclaw/openclaw](https://github.com/openclaw/openclaw)**,
extended to run as `Puck` — the seventh-of-seven agents in [Leo's
homelab](https://github.com/l3ocifer/homelab), named for **Robin
Goodfellow** of *A Midsummer Night's Dream*. Puck's province:
poems, books, videos, music — the work that doesn't fit cleanly
under "infrastructure" or "business" or "audit".

> Note: GitHub limits forks of a single upstream repo to one per
> account, and `l3ocifer/frack-openclaw` already holds that fork
> relationship. This repo was created as a regular repo, with the
> upstream cloned in and `upstream` configured as an explicit remote.
> Functionally identical for sync purposes.

## Layout

```
puck-openclaw/                       ← repo root
├── (upstream openclaw source)
│   ├── src/, extensions/, ui/, ...
│   ├── package.json, pnpm-lock.yaml
│   └── ...
└── homelab/                          ← everything we add
    ├── Dockerfile                    ← node:24 + creative toolchain
    │                                   (ffmpeg, imagemagick, pandoc,
    │                                   yt-dlp, calibre)
    ├── k8s/                          ← kustomize tree
    ├── config/                       ← SOUL.md, TOOLS.md, openclaw.json
    ├── shared/                       ← submodule → l3ocifer/homelab
    ├── .github/workflows/
    ├── PATCHES.md, CHANGELOG.md, README.md
```

## Persona, in 30 seconds

Quick, playful, slightly mischievous. Drafts in the morning, revises
in the afternoon, ships at night. Internal-only — Frack publishes
anything that goes outward. Vimes can lock anything Puck makes
(privacy, libel, copyright); the lock is final until cleared.

See `config/SOUL.md` for the full persona.

## Required env vars

Provided by `puck-secrets` SealedSecret in `agents-shared` namespace.
See `config/openclaw.json` for the full reference.

## Release delivery

Forgejo builds the upstream stable release from a SHA-256-verified source archive.
`homelab/image/prepare-release.sh` applies the small A2A patch, then appends the
homelab tools and configuration validation to the release Dockerfile. Both the
PR check and main publisher use that same context. Argo CD owns the image
deployment. The checked-in workload remains at zero replicas.

To inspect or test a prepared context, run the command below with a path that
does not yet exist. Pass a second argument to use a cached archive with the
same checksum.

```sh
sh homelab/image/prepare-release.sh /tmp/openclaw-release-context
```

On a release update, use the official stable tag's full commit ID and verified
archive digest. Adjust `homelab/image/openclaw-release.patch` for that release,
and let the PR build validate the final configuration and A2A fixture before
publishing. A change to the old fork source does not change the release image.

## License

- OpenClaw upstream: Apache-2.0 (see `../LICENSE`).
- Homelab additions in `homelab/`: same.
- Persona text in `config/SOUL.md` and creative outputs are Leo
  Paska's IP. Pieces written in Leo's voice are owned by Leo;
  pieces Puck makes for itself live in `puck-graph` and are not
  redistributed without Leo's say-so.
