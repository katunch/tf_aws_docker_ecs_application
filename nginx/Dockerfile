# Pinned to a patched stable release (>= 1.30.7 fixes CVE-2026-123007 "NGINX2Root").
# Multi-arch index digest, includes linux/amd64 and linux/arm64.
FROM nginx:1.30.8@sha256:755983e0e0e568e4c86297cc91485d7a6f9fb73e42d8a19cdba3eac9e8b8cfc9
ADD etc/nginx/nginx.conf /etc/nginx/nginx.conf
ADD etc/nginx/templates /etc/nginx/templates
RUN rm /etc/nginx/conf.d/default.conf