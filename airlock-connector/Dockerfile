# Lift the two static binaries out of the published Airlock connector image
# (multi-arch amd64+arm64, cosign-signed + Trivy-scanned by Airlock CI). A native
# per-arch build pulls the matching platform automatically. Pinned by digest for
# reproducible builds; the connector-bump workflow repins + releases on updates.
FROM ghcr.io/pbiester/airlock-connector@sha256:805b5ca515b0bf486348cb198c2bbab688ff5b3c9b1aee46382423869e748677 AS connector

# Community add-on base (Alpine + s6-overlay v3 + bashio), one index for both
# architectures. Pinned by digest, so a repointed tag can't swap the runtime that
# becomes PID 1 on the home network without review; Renovate proposes new versions.
# The pin belongs here, not in a build.yaml: the Supervisor's schema for build_from
# takes no digest, and it then builds on its own unpinned default base with only a
# warning in its log (so it was from 2026-07-05 until 1.0.38).
FROM ghcr.io/hassio-addons/base:21.1.1@sha256:862209aff748649e600fc995449849739edc9777e28ffd0b24cf37bc4f39e9fd

LABEL org.opencontainers.image.title="Airlock Connector" \
      org.opencontainers.image.description="Home/LAN end of an Airlock tunnel for Home Assistant" \
      org.opencontainers.image.source="https://github.com/pbiester/airlock-hass-addons"

# Both are CGO-free static Go binaries, so they run unchanged on the Alpine base.
COPY --from=connector /usr/local/bin/airlock-connector /usr/local/bin/airlock-connector
COPY --from=connector /usr/local/bin/frpc /usr/local/bin/frpc

COPY run.sh /
RUN chmod a+x /run.sh

# s6-overlay (from the base image) is PID 1 — see config.yaml `init: false`. run.sh is
# the long-running service that maps add-on options to the connector's environment.
CMD [ "/run.sh" ]
