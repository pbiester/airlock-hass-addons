# Lift the two static binaries out of the published Airlock connector image
# (multi-arch amd64+arm64, cosign-signed + Trivy-scanned by Airlock CI). A native
# per-arch build pulls the matching platform automatically. Pinned by digest for
# reproducible builds; the connector-bump workflow repins + releases on updates.
FROM ghcr.io/pbiester/airlock-connector@sha256:437c441d8a720ef706f9ad7526eae33a32a1013b60ad246aab93ebf7e61a7b4e AS connector

# Community add-on base (Alpine + s6-overlay v3 + bashio), one index for both
# architectures. Pinned by digest, so a repointed tag can't swap the runtime that
# becomes PID 1 on the home network without review; Renovate proposes new versions.
# The pin belongs here, not in a build.yaml: the Supervisor's schema for build_from
# takes no digest, and it then builds on its own unpinned default base with only a
# warning in its log (so it was from 2026-07-05 until 1.0.38).
FROM ghcr.io/hassio-addons/base:22.0.0@sha256:126144576d12ebb4482d79095dd04065d506a51e35059237d01d6ce76991575b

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
