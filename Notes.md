# Docker In-Depth Notes for Developers

## Table of Contents

* [1. Introduction to Docker](#1-introduction-to-docker)
* [2. Docker Architecture](#2-docker-architecture)
* [3. Docker Installation](#3-docker-installation)
* [4. Docker CLI Essentials](#4-docker-cli-essentials)
* [5. Docker Images](#5-docker-images)
* [6. Docker Containers](#6-docker-containers)
* [7. Dockerfile](#7-dockerfile)
* [8. Docker Volumes](#8-docker-volumes)
* [9. Docker Networks](#9-docker-networks)
* [10. Docker Compose](#10-docker-compose)
* [11. Docker Registry](#11-docker-registry)
* [12. Best Practices](#12-best-practices)
* [13. Debugging & Logs](#13-debugging--logs)
* [14. Docker Security](#14-docker-security)
* [15. Docker in CI/CD](#15-docker-in-cicd)
* [16. Advanced Topics](#16-advanced-topics)

---

## 1. Introduction to Docker

* Platform for developing, shipping, and running applications in containers.
* Uses OS-level virtualization.
* Key Concepts:

  * **Images**: Blueprints for containers.
  * **Containers**: Running instances of images.
  * **Dockerfile**: Script to build images.

## 2. Docker Architecture

* **Docker Daemon**: Server that runs in the background.
* **Docker CLI**: Command-line interface to interact with Docker.
* **Docker Engine**: Combines daemon, CLI, and REST API.
* **Docker Registries**: Store and distribute images (e.g., Docker Hub).

## 3. Docker Installation

### Linux

```bash
sudo apt update
sudo apt install docker.io
sudo systemctl start docker
sudo systemctl enable docker
```

### Arch

```bash
sudo pacman -S docker
sudo systemctl start docker
sudo systemctl enable docker
```

## 4. Docker CLI Essentials

```bash
docker version
docker info
docker ps -a
docker images
docker run -it ubuntu bash
docker exec -it <container_id> bash
docker stop/start/restart <container_id>
docker rm <container_id>
docker rmi <image_id>
```

## 5. Docker Images

* Built using `Dockerfile`.
* Pulled from Docker Hub or custom registries.
* Layers reduce redundancy and speed up builds.

```bash
docker build -t myapp:1.0 .
docker pull ubuntu:latest
docker push myrepo/myapp:1.0
```

## 6. Docker Containers

* Isolated environments.
* Can be run, stopped, restarted.

```bash
docker run -d -p 8080:80 nginx
```

* Attach volume, set environment:

```bash
docker run -v /host:/container -e ENV=prod image
```

## 7. Dockerfile

Example:

```Dockerfile
FROM node:14
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
CMD ["node", "index.js"]
```

* `FROM`, `RUN`, `COPY`, `CMD` are common instructions.

## 8. Docker Volumes

* Persist data beyond container lifecycle.

```bash
docker volume create mydata
docker run -v mydata:/data ubuntu
```

* List volumes:

```bash
docker volume ls
docker volume inspect mydata
```

## 9. Docker Networks

* Bridge (default), Host, None, Custom.

```bash
docker network create mynet
docker run --network=mynet myapp
```

* Inspect networks:

```bash
docker network ls
docker network inspect mynet
```

## 10. Docker Compose

* Define multi-container applications.

```yaml
version: '3'
services:
  web:
    build: .
    ports:
      - "5000:5000"
  db:
    image: postgres
```

```bash
docker-compose up -d
docker-compose down
```

## 11. Docker Registry

* Private registry:

```bash
docker run -d -p 5000:5000 --name registry registry:2
```

* Tag and push:

```bash
docker tag myapp localhost:5000/myapp
docker push localhost:5000/myapp
```

## 12. Best Practices

* Keep images small.
* Use `.dockerignore`.
* Use multi-stage builds.
* Avoid root user.
* Minimize RUN layers.

## 13. Debugging & Logs

```bash
docker logs <container>
docker inspect <container>
docker exec -it <container> sh
```

* Check exit codes, memory limits, etc.

## 14. Docker Security

* Use Docker Bench for Security.
* Keep Docker updated.
* Use non-root users in containers.
* Sign and verify images.
* Apply AppArmor/SELinux.

## 15. Docker in CI/CD

* Use in GitHub Actions, GitLab CI, Jenkins.
* Build/test images as part of pipeline.
* Push to registry post-build.

## 16. Advanced Topics

* Swarm Mode (native orchestration).
* Kubernetes with Docker runtime.
* BuildKit for efficient builds.
* Content Trust and image signing.

---

> These notes are intended to make you production-ready with Docker as a developer. Continue exploring Docker Docs, contribute to open source, and build real-world apps for deeper learning.
