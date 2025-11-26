# docker-assign
# Docker Assign - Prachi

This repo contains a simple Dockerized static website.

## Files
- `Dockerfile` — uses `nginx:alpine` and copies site files
- `index.html` — webpage

## Run locally (using Docker)
```bash
docker build -t <your-dockerhub-username>/docker-assign:1.0 .
docker run -d -p 8080:80 <your-dockerhub-username>/docker-assign:1.0
# open http://localhost:8080
