# NOTE: This file was generated via generate.sh. Don't edit it directly

FROM ghcr.io/sun-asterisk-research/php:8.1.34-nginx-alpine3.22@sha256:ea1389975fc932b595f6c18490aea21a77152553ad71740215b37264bd876815

COPY rootfs /

ENV APPLICATION_ROOT=/srv/app
ENV DOCUMENT_ROOT=

ENV S6_CMD_WAIT_FOR_SERVICES_MAXTIME=100000
ENV S6_BEHAVIOUR_IF_STAGE2_FAILS=2

ENV PHP_FPM.pm=ondemand
ENV PHP_FPM.pm.max_children=40
ENV PHP_FPM.pm.process_idle_timeout=300s

WORKDIR /srv/app

ENTRYPOINT [ "docker-entrypoint" ]
