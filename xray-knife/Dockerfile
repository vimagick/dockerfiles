#
# Dockerfile for xray-knife
#

FROM alpine:3.25
MAINTAINER EasyPi Software Foundation

ARG TARGETPLATFORM
ARG XRAY_KNIFE_VERSION

RUN set -xe \
    && case "${TARGETPLATFORM}" in \
         linux/amd64) XK_FILE="Xray-knife-linux-64.zip" ;; \
         linux/arm64) XK_FILE="Xray-knife-linux-arm64-v8a.zip" ;; \
         *) echo "Unsupported platform: ${TARGETPLATFORM}" >&2; exit 1 ;; \
       esac \
    && XK_URL="https://github.com/lilendian0x00/xray-knife/releases/download/v${XRAY_KNIFE_VERSION}/${XK_FILE}" \
    && apk add --no-cache curl unzip ca-certificates \
    && mkdir -p /tmp/xk \
    && curl -fsSL "${XK_URL}" -o /tmp/xk/xk.zip \
    && unzip -q /tmp/xk/xk.zip -d /tmp/xk \
    && cp /tmp/xk/Xray-knife-linux*/xray-knife /usr/local/bin/ \
    && chmod +x /usr/local/bin/xray-knife \
    && xray-knife --version \
    && rm -rf /tmp/xk \
    && apk del curl unzip

ENTRYPOINT ["xray-knife"]
CMD ["--help"]
