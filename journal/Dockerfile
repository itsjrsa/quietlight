FROM node:22-bookworm-slim@sha256:c3de60bf2f9dd0ac6370e6117950ff62d6e339527e7472301c9c78a017978392 AS assets
WORKDIR /build
COPY package*.json ./
RUN npm ci --ignore-scripts
COPY web ./web
RUN npm run build

FROM python:3.13-slim-bookworm@sha256:f0fa218d5b06f9b9235024fa061cde2cb141f726de52134471053d2d9b5324a3
WORKDIR /app
COPY server.py ./
COPY static ./static
COPY --from=assets /build/static/assets ./static/assets
RUN chmod -R a+rX /app
ENV PYTHONUNBUFFERED=1 RESEARCH_ROOT=/data PORT=8097
EXPOSE 8097
CMD ["python", "server.py"]
