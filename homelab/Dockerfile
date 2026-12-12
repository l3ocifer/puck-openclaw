# Added to the digest-verified release Dockerfile by homelab/image/prepare-release.sh.
# This stage requires the OpenClaw build and runtime stages above it.
FROM openclaw-runtime AS homelab
USER root

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates curl wget tini \
      jq ripgrep git unzip \
      postgresql-client \
      python3 python3-pip \
      gnupg lsb-release \
      # Creative tooling Puck uses for media work
      ffmpeg imagemagick \
      pandoc \
      fonts-dejavu fonts-liberation fonts-noto \
      libsndfile1 \
 && rm -rf /var/lib/apt/lists/*

ARG KUBECTL_VERSION=v1.34.0
RUN curl -fsSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl" \
      -o /usr/local/bin/kubectl \
 && echo 'cfda68cba5848bc3b6c6135ae2f20ba2c78de20059f68789c090166d6abc3e2cc  /usr/local/bin/kubectl' | sha256sum -c - \
 && chmod +x /usr/local/bin/kubectl

# Bitwarden CLI (`bw`) — credential lookups against the cluster's
# Vaultwarden (https://warden.leopaska.xyz). Persistent Puck creds
# arrive via SealedSecrets → envFrom; `bw` is here for ad-hoc lookups
# (e.g. fetching a project-specific publishing API key on demand).
ARG BW_VERSION=2026.4.1
RUN ARCH="$(dpkg --print-architecture)" \
 && case "$ARCH" in \
      amd64) BW_ARCH=linux; BW_SHA=eb450c053216d4f83861f2a8dc1221dee3a0dd7becf460839e974efc8aedba99 ;; \
      arm64) BW_ARCH=linux-arm64; BW_SHA=a63e8433b87c1ed3fd7c13e1ad929a5d10e78b25052d7922d6f85746fbdc5470 ;; \
      *) echo "unsupported arch: $ARCH" >&2; exit 1 ;; \
    esac \
 && curl -fsSL "https://github.com/bitwarden/clients/releases/download/cli-v${BW_VERSION}/bw-oss-${BW_ARCH}-${BW_VERSION}.zip" \
        -o /tmp/bw.zip \
 && echo "$BW_SHA  /tmp/bw.zip" | sha256sum -c - \
 && unzip -q /tmp/bw.zip -d /usr/local/bin \
 && chmod +x /usr/local/bin/bw \
 && rm -f /tmp/bw.zip

# yt-dlp for source-material research (read-only — never publishes)
RUN curl -fsSL https://github.com/yt-dlp/yt-dlp/releases/download/2026.12.06/yt-dlp \
      -o /usr/local/bin/yt-dlp \
 && echo '72dc239eb5d7706361f166198753981d5353ef2d44672d0a5034a57ce595b26d  /usr/local/bin/yt-dlp' | sha256sum -c - \
 && chmod +x /usr/local/bin/yt-dlp

# gh CLI (manuscript repos, video repos)
RUN curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
      -o /usr/share/keyrings/githubcli-archive-keyring.gpg \
 && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
      > /etc/apt/sources.list.d/github-cli.list \
 && apt-get update \
 && apt-get install -y --no-install-recommends gh \
 && rm -rf /var/lib/apt/lists/*

# The upstream runtime already includes docs/reference/templates, the release's
# workspace template source. Keep the gateway and migration container's paths.
WORKDIR /opt
RUN test -s /app/docs/reference/templates/AGENTS.md \
 && mv /app /opt/openclaw \
 && ln -s /opt/openclaw /app \
 && mkdir -p /root/.openclaw/workspace /root/.openclaw/skills /data

RUN --network=none --mount=type=bind,source=homelab-release-validation/openclaw.json,target=/tmp/openclaw.json \
    OPENCLAW_CONFIG_PATH=/tmp/openclaw.json OPENCLAW_STATE_DIR=/tmp/openclaw-validation \
    node /opt/openclaw/openclaw.mjs config validate

WORKDIR /opt/openclaw
EXPOSE 18789
HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
  CMD curl -fsS http://localhost:18789/healthz || exit 1

ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "/opt/openclaw/openclaw.mjs", "gateway", "--bind", "lan", "--port", "18789", "--allow-unconfigured"]
