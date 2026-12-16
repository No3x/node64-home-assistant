FROM x64gmbh/node64:1.7.29

USER 0:0
ENV NODE64_DATA_DIR=/data NODE64_HTTP_PORT=8080 NODE64_HTTPS_PORT=0
ARG BUILD_VERSION=1.7.29-7
ARG BUILD_ARCH=amd64
LABEL io.hass.name="Node64"
LABEL io.hass.description="Node64 with PROXY64, DNS64 and DynDNS64"
LABEL io.hass.type="app"
LABEL io.hass.arch="${BUILD_ARCH}"
LABEL io.hass.version="${BUILD_VERSION}"
LABEL org.opencontainers.image.source="https://github.com/No3x/node64-home-assistant"
ENTRYPOINT ["/node64"]
