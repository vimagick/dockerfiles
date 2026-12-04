#
# Dockerfile for Logstash-oss with OpenSearch output plugin
#
# - https://www.docker.elastic.co/r/logstash/logstash-oss
# - https://github.com/opensearch-project/logstash-output-opensearch
# - https://rubygems.org/gems/logstash-output-opensearch
#

ARG LOGSTASH_OSS_VERSION
FROM docker.elastic.co/logstash/logstash-oss:${LOGSTASH_OSS_VERSION}
ARG LOGSTASH_OUTPUT_OPENSEARCH_VERSION

USER logstash

RUN LS_JAVA_OPTS="-Xms512m -Xmx2g" \
    /usr/share/logstash/bin/logstash-plugin install \
    --version ${LOGSTASH_OUTPUT_OPENSEARCH_VERSION} \
    logstash-output-opensearch
