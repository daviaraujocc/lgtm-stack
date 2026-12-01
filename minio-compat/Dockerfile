FROM docker.io/bitnamilegacy/minio@sha256:b3d51900e846b92f7503ca6be07d2e8c56ebb6a13a60bc71b8777c716c074bcf

USER 0
RUN ln -s /opt/bitnami/minio-client/bin/mc /usr/bin/mc \
    && printf '%s\n' '#!/bin/sh' 'exec "$@"' > /usr/bin/docker-entrypoint.sh \
    && chmod 0755 /usr/bin/docker-entrypoint.sh
USER 1001
