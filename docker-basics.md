# Docker Basics (Complete Notes)

---

## What is Docker?

Docker is a platform that allows you to package applications and their dependencies into containers so they run consistently anywhere.

---

## Docker Architecture

### 1. Docker Engine
The core system that runs Docker containers.

It includes:
- Docker Daemon (background service)
- REST API
- CLI (commands you run)

---

### 2. Docker Image
A read-only template used to create containers.

Example:
- nginx image
- ubuntu image
- mongo image

👉 Think of it as a blueprint

---

### 3. Docker Container
A running instance of an image.

👉 If image = class  
👉 container = object

---

### 4. Docker Registry
A storage system for Docker images.

Example:
- Docker Hub (public registry)
- Private registries (AWS ECR, etc.)

---

### 5. Docker Hub
A public registry where images are stored and shared.

Example images:
- nginx
- ubuntu
- mongo

---

## Docker Workflow

1. Pull image from registry
2. Create container from image
3. Run container
4. Manage lifecycle (start/stop/remove)

---

## Basic Docker Commands

### Check version
```bash
docker --version
```
### Pull image
```
docker pull nginx
```
### Run container
```docker run -d -p 8080:80 nginx```
### List running containers
```docker ps```
### List all containers (including stopped)
```docker ps -a```
### List images
```docker images```
### Stop container
```docker stop <container_id>```
