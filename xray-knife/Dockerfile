#
# Dockerfile for xray-knife
#

FROM alpine:3.25
MAINTAINER EasyPi Software Foundation

ARG TARGETPLATFORM
ARG XRAY_KNIFE_VERSION

RUN set -xe \
    && XK_ARCH=$(echo $TARGETPLATFORM | sed -e 's@linux/@@') \
    && case "${XK_ARCH}" in \
         amd64) XK_ASSET_ARCH=amd64 ;; \
         arm64) XK_ASSET_ARCH=arm64 ;; \
         arm/v7) XK_ASSET_ARCH=armv7 ;; \
         *) echo "Unsupported platform: ${TARGETPLATFORM}" >&2; exit 1 ;; \
       esac \
    && XK_FILE=xray-knife_${XRAY_KNIFE_VERSION}_linux_${XK_ASSET_ARCH}.tar.gz \
    && XK_URL=https://github.com/lilendian0x00/xray-knife/releases/download/v${XRAY_KNIFE_VERSION}/${XK_FILE} \
    && apk add --no-cache curl tar ca-certificates \
    && mkdir -p bin \
    && curl -fsSL "${XK_URL}" | tar xz --strip 1 -C /usr/local/bin \
    && xray-knife --version \
    && apk del curl tar

ENTRYPOINT ["xray-knife"]
CMD ["--help"]
