# Stage 1: Compilazione
FROM node:20-alpine AS builder
WORKDIR /app

RUN apk add --no-cache git
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git /repo

WORKDIR /repo/frontend
RUN if [ -f package-lock.json ]; then npm ci; else npm install; fi
RUN npm run build

# Trova la cartella esatta in cui Angular ha generato index.html e copia tutto in /repo/frontend/out
RUN mkdir -p /repo/frontend/out && \
    INDEX_FILE=$(find /repo/frontend/dist -name "index.html" | head -n 1) && \
    test -n "$INDEX_FILE" && \
    DIST_DIR=$(dirname "$INDEX_FILE") && \
    cp -a "$DIST_DIR"/. /repo/frontend/out/

# Configurazione Nginx per Single Page Application (Angular)
RUN printf 'server {\n\
    listen 80;\n\
    root /usr/share/nginx/html;\n\
    index index.html;\n\
    location / {\n\
        try_files $uri $uri/ /index.html;\n\
    }\n\
}\n' > /app/nginx-spa.conf

# Stage 2: Runtime
FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
COPY --from=builder /repo/frontend/out /usr/share/nginx/html
COPY --from=builder /app/nginx-spa.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]