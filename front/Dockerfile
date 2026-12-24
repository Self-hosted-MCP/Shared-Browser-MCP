# front: your page (static files) and the routes to the live view and the admin API, served by nginx.
# Runs as nginx's default user setup (see AGENTS.md). Works on amd64 and arm64.
FROM nginx:1.31-alpine@sha256:25a0ee122bb000ec1286aa01f6dd34c8e01fb1a2c730e723398c513093cdc2c8
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY html /usr/share/nginx/html
HEALTHCHECK --interval=60s --timeout=5s CMD wget -q -O /dev/null http://127.0.0.1/index.html || exit 1
