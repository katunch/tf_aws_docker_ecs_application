# Pinned to a patched stable release (>= 1.30.7 fixes CVE-2026-123007 "NGINX2Root").
# Multi-arch index digest, includes linux/amd64 and linux/arm64.
FROM nginx:1.30.8-alpine@sha256:8eb04fe3b385090e9aa02961f77398ad09b6bf33ab07f6669a5bb7acce22c0d3
ADD ./etc/nginx/nginx.conf /etc/nginx/nginx.conf
ADD ./etc/nginx/templates /etc/nginx/templates
COPY ./etc/nginx/docker-entrypoint.d/100-extended-config.sh /docker-entrypoint.d/100-extended-config.sh
RUN rm /etc/nginx/conf.d/default.conf && \
    chmod +x /docker-entrypoint.d/100-extended-config.sh
