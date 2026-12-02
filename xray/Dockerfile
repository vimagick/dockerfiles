#
# Dockerfile from xray
#

FROM alpine:3.24
MAINTAINER EasyPi Software Foundation

ARG TARGETPLATFORM
ARG XRAY_VERSION

ENV XRAY_LOCATION_ASSET=/usr/local/share/xray
ENV XRAY_LOCATION_CONFIG=/etc/xray

RUN set -xe \
 && XRAY_ARCH=$(echo $TARGETPLATFORM | sed -e 's@linux/amd64@64@' \
                                           -e 's@linux/arm64@arm64-v8a@') \
 && XRAY_URL=https://github.com/XTLS/Xray-core/releases/download/v${XRAY_VERSION}/xray-linux-${XRAY_ARCH}.zip \
 && apk add --no-cache curl unzip \
 && curl -sSL ${XRAY_URL} > xray.zip \
 && unzip -j xray.zip 'xray' -d /usr/local/bin \
 && unzip -j xray.zip '*.dat' -d $XRAY_LOCATION_ASSET \
 && unzip -j xray.zip '*.json' -d $XRAY_LOCATION_CONFIG \
 && xray version \
 && rm xray.zip \
 && apk del curl unzip

CMD ["xray", "run"]
