# Docker Essential Commands Cheat Sheet

> Essential Docker commands for daily usage, troubleshooting, image management, containers, BuildKit, Buildx, Compose, and basic inspection.

---

# 1. Docker Information

## Check Docker version

```bash
docker version
```

Client و Server/Engine را نمایش می‌دهد.

```bash
docker --version
```

فقط نسخه Docker CLI را نمایش می‌دهد.

---

## Docker system information

```bash
docker info
```

اطلاعات Docker Engine شامل:

* Storage Driver
* Container Runtime
* Cgroup Driver
* تعداد Images
* تعداد Containers
* Docker Root Directory
* Plugins
* Architecture

---

# 2. Image Management

## List images

```bash
docker image ls
```

یا:

```bash
docker images
```

---

## Pull an image

```bash
docker pull nginx
```

نسخه مشخص:

```bash
docker pull nginx:1.27
```

---

## Inspect an image

```bash
docker image inspect nginx
```

یا:

```bash
docker inspect nginx
```

خروجی JSON شامل مواردی مثل:

* Image ID
* Config
* Environment variables
* User
* Entrypoint
* CMD
* Working directory
* RootFS layers
* Architecture
* OS

---

## Inspect specific image fields

```bash
docker inspect nginx --format '{{.Config.User}}'
```

```bash
docker inspect nginx --format '{{json .Config.Env}}'
```

```bash
docker inspect nginx --format '{{json .Config.Cmd}}'
```

```bash
docker inspect nginx --format '{{json .Config.Entrypoint}}'
```

برای خوانایی JSON:

```bash
docker inspect nginx | jq
```

---

## Image history

```bash
docker history nginx
```

بدون truncate:

```bash
docker history --no-trunc nginx
```

برای بررسی Layerها و دستورهای Build بسیار کاربردی است.

---

## Remove image

```bash
docker image rm IMAGE
```

یا:

```bash
docker rmi IMAGE
```

Force:

```bash
docker image rm -f IMAGE
```

---

## Tag an image

```bash
docker tag SOURCE_IMAGE TARGET_IMAGE
```

مثال:

```bash
docker tag myapp:v1 myapp:latest
```

برای Registry:

```bash
docker tag myapp:v1 registry.example.com/myapp:v1
```

---

## Push image

```bash
docker push registry.example.com/myapp:v1
```

---

## Save image

Image را همراه Metadata و Layers به archive تبدیل می‌کند:

```bash
docker save -o nginx.tar nginx:latest
```

---

## Load image

```bash
docker load -i nginx.tar
```

---

# 3. Building Images

## Build an image

```bash
docker build -t myapp:v1 .
```

`-t`:

```text
repository:tag
```

`.`:

```text
Build Context
```

---

## Build using another Dockerfile

```bash
docker build \
  -f Dockerfile.prod \
  -t myapp:prod \
  .
```

---

## Build without cache

```bash
docker build --no-cache -t myapp:v1 .
```

برای Debug کردن Build Cache مفید است.

---

## Pass build arguments

Dockerfile:

```dockerfile
ARG VERSION
```

Build:

```bash
docker build \
  --build-arg VERSION=1.0 \
  -t myapp:v1 \
  .
```

---

## Show detailed build output

```bash
docker build --progress=plain -t myapp:v1 .
```

برای Troubleshooting مراحل Build بسیار مفید است.

---

# 4. Buildx / BuildKit

## List builders

```bash
docker buildx ls
```

---

## Create docker-container builder

```bash
docker buildx create \
  --driver docker-container \
  --name my-builder
```

---

## Inspect builder

```bash
docker buildx inspect my-builder
```

---

## Bootstrap builder

```bash
docker buildx inspect my-builder --bootstrap
```

باعث آماده شدن BuildKit backend می‌شود.

---

## Select builder

```bash
docker buildx use my-builder
```

---

## Build using specific builder

```bash
docker buildx build \
  --builder my-builder \
  -t myapp:v1 \
  .
```

---

## Build and load into local Docker image store

```bash
docker buildx build \
  --builder my-builder \
  --load \
  -t myapp:v1 \
  .
```

`docker-container` driver به‌صورت پیش‌فرض Image را وارد Local Image Store نمی‌کند.

---

## Build and push directly

```bash
docker buildx build \
  --builder my-builder \
  --push \
  -t registry.example.com/myapp:v1 \
  .
```

---

## Multi-platform build

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --push \
  -t registry.example.com/myapp:v1 \
  .
```

---

## Remove builder

```bash
docker buildx rm my-builder
```

---

# 5. Running Containers

## Run container

```bash
docker run nginx
```

---

## Run detached

```bash
docker run -d nginx
```

---

## Assign container name

```bash
docker run \
  --name web \
  -d nginx
```

---

## Automatically remove container

```bash
docker run --rm nginx
```

بیشتر برای Containerهای موقت مناسب است.

---

## Interactive container

```bash
docker run -it ubuntu bash
```

* `-i` → Keep STDIN open
* `-t` → Allocate pseudo-TTY

---

## Publish port

```bash
docker run \
  -p 8080:80 \
  nginx
```

فرمت:

```text
HOST_PORT:CONTAINER_PORT
```

---

## Environment variable

```bash
docker run \
  -e NODE_ENV=production \
  myapp
```

---

## Environment file

```bash
docker run \
  --env-file .env \
  myapp
```

---

## Override default command

```bash
docker run nginx nginx -v
```

Command پیش‌فرض Image را Override می‌کند.

---

## Override ENTRYPOINT

```bash
docker run \
  --entrypoint /bin/sh \
  nginx
```

---

## Run as specific user

```bash
docker run \
  --user 1000:1000 \
  myapp
```

---

# 6. Container Management

## List running containers

```bash
docker ps
```

---

## List all containers

```bash
docker ps -a
```

یا:

```bash
docker container ls -a
```

---

## Stop container

```bash
docker stop CONTAINER
```

---

## Start container

```bash
docker start CONTAINER
```

---

## Restart container

```bash
docker restart CONTAINER
```

---

## Remove container

```bash
docker rm CONTAINER
```

---

## Force remove running container

```bash
docker rm -f CONTAINER
```

---

## Rename container

```bash
docker rename OLD_NAME NEW_NAME
```

---

# 7. Container Inspection & Troubleshooting

## Inspect container

```bash
docker inspect CONTAINER
```

با `jq`:

```bash
docker inspect CONTAINER | jq
```

---

## Container logs

```bash
docker logs CONTAINER
```

Follow:

```bash
docker logs -f CONTAINER
```

Last 100 lines:

```bash
docker logs --tail 100 CONTAINER
```

با timestamp:

```bash
docker logs -t CONTAINER
```

---

## Execute command inside running container

```bash
docker exec CONTAINER COMMAND
```

مثال:

```bash
docker exec web nginx -v
```

Interactive shell:

```bash
docker exec -it CONTAINER sh
```

یا اگر Bash وجود داشته باشد:

```bash
docker exec -it CONTAINER bash
```

---

## Show container processes

```bash
docker top CONTAINER
```

---

## Show container resource usage

```bash
docker stats
```

Container مشخص:

```bash
docker stats CONTAINER
```

---

## Show filesystem changes

```bash
docker diff CONTAINER
```

خروجی:

```text
A = Added
C = Changed
D = Deleted
```

برای فهم Writable Container Layer بسیار مفید است.

---

## Show container port mappings

```bash
docker port CONTAINER
```

---

## Container exit code

```bash
docker inspect CONTAINER \
  --format '{{.State.ExitCode}}'
```

---

## Container PID

```bash
docker inspect CONTAINER \
  --format '{{.State.Pid}}'
```

---

# 8. Docker Events

مشاهده Eventهای Docker Engine:

```bash
docker events
```

مثلاً می‌توانی در Terminal دیگری:

```bash
docker run --rm nginx
```

اجرا کنی و Eventهایی مثل:

```text
create
start
die
destroy
```

را مشاهده کنی.

برای فهم Docker Engine و troubleshooting دستور ارزشمندی است.

---

# 9. Docker Networking

## List networks

```bash
docker network ls
```

---

## Inspect network

```bash
docker network inspect NETWORK
```

---

## Create bridge network

```bash
docker network create my-network
```

---

## Run container on network

```bash
docker run \
  --network my-network \
  --name web \
  nginx
```

---

## Connect existing container to network

```bash
docker network connect my-network CONTAINER
```

---

## Disconnect container

```bash
docker network disconnect my-network CONTAINER
```

---

## Remove network

```bash
docker network rm my-network
```

---

# 10. Docker Volumes

## List volumes

```bash
docker volume ls
```

---

## Create volume

```bash
docker volume create app-data
```

---

## Inspect volume

```bash
docker volume inspect app-data
```

---

## Use named volume

```bash
docker run \
  -v app-data:/data \
  myapp
```

Modern `--mount` syntax:

```bash
docker run \
  --mount type=volume,source=app-data,target=/data \
  myapp
```

---

## Bind mount

```bash
docker run \
  -v "$(pwd)":/app \
  myapp
```

Preferred explicit syntax:

```bash
docker run \
  --mount type=bind,source="$(pwd)",target=/app \
  myapp
```

---

## Remove volume

```bash
docker volume rm app-data
```

---

# 11. Docker Compose

## Start stack

```bash
docker compose up
```

Detached:

```bash
docker compose up -d
```

---

## Build and start

```bash
docker compose up -d --build
```

---

## List services/containers

```bash
docker compose ps
```

---

## Logs

```bash
docker compose logs
```

Service مشخص:

```bash
docker compose logs nginx
```

Follow:

```bash
docker compose logs -f nginx
```

---

## Execute command

```bash
docker compose exec SERVICE COMMAND
```

مثال:

```bash
docker compose exec redis redis-cli
```

---

## Stop services

```bash
docker compose stop
```

---

## Start stopped services

```bash
docker compose start
```

---

## Restart service

```bash
docker compose restart nginx
```

---

## Remove stack

```bash
docker compose down
```

---

## Remove stack and volumes

```bash
docker compose down -v
```

> `-v` می‌تواند persistent data را حذف کند. کورکورانه اجرا نشود.

---

## View resolved Compose configuration

```bash
docker compose config
```

برای بررسی:

* Environment interpolation
* YAML configuration
* merged configuration

بسیار کاربردی است.

---

## List Compose services

```bash
docker compose config --services
```

---

# 12. Registry Authentication

## Login

```bash
docker login
```

Registry مشخص:

```bash
docker login registry.example.com
```

---

## Logout

```bash
docker logout
```

---

# 13. Copy Files Between Host and Container

Container → Host:

```bash
docker cp CONTAINER:/path/file .
```

Host → Container:

```bash
docker cp ./file CONTAINER:/path/file
```

برای Debug مفید است، ولی برای Deployment نباید جای Dockerfile یا Volume را بگیرد.

---

# 14. Export vs Save

## Export container filesystem

```bash
docker export CONTAINER > container.tar
```

Import:

```bash
docker import container.tar myimage:v1
```

`export` فقط Filesystem Container را Export می‌کند و Image history/layers را حفظ نمی‌کند.

---

## Save image

```bash
docker save -o image.tar myimage:v1
```

Load:

```bash
docker load -i image.tar
```

`save/load` ساختار Image و Layers را حفظ می‌کند.

---

# 15. Docker System Management

## Disk usage

```bash
docker system df
```

Detailed:

```bash
docker system df -v
```

---

## Remove unused containers

```bash
docker container prune
```

---

## Remove unused images

```bash
docker image prune
```

تمام Imageهای unused:

```bash
docker image prune -a
```

---

## Remove unused volumes

```bash
docker volume prune
```

---

## Remove unused networks

```bash
docker network prune
```

---

## Remove unused Docker resources

```bash
docker system prune
```

Aggressive cleanup:

```bash
docker system prune -a
```

> `prune` را قبل از اجرا بفهم. Docker دقیقاً همان چیزی را پاک می‌کند که خواسته‌ای، حتی اگر پنج ثانیه بعد متوجه شوی منظورت چیز دیگری بوده.

---

# 16. Useful Runtime Security Commands

## Check container user

```bash
docker inspect CONTAINER \
  --format '{{.Config.User}}'
```

داخل Container:

```bash
docker exec CONTAINER id
```

---

## Check privileged mode

```bash
docker inspect CONTAINER \
  --format '{{.HostConfig.Privileged}}'
```

---

## Check capabilities

```bash
docker inspect CONTAINER \
  --format '{{json .HostConfig.CapAdd}}'
```

```bash
docker inspect CONTAINER \
  --format '{{json .HostConfig.CapDrop}}'
```

---

## Check read-only root filesystem

```bash
docker inspect CONTAINER \
  --format '{{.HostConfig.ReadonlyRootfs}}'
```

---

## Check mounts

```bash
docker inspect CONTAINER \
  --format '{{json .Mounts}}' | jq
```

---

## Check network configuration

```bash
docker inspect CONTAINER \
  --format '{{json .NetworkSettings.Networks}}' | jq
```

---

# 17. High-Value Troubleshooting Flow

When a container does not work:

```bash
docker ps -a
```

↓

```bash
docker logs CONTAINER
```

↓

```bash
docker inspect CONTAINER
```

↓

```bash
docker top CONTAINER
```

↓

```bash
docker exec -it CONTAINER sh
```

↓

```bash
docker network inspect NETWORK
```

↓

```bash
docker volume inspect VOLUME
```

Do not immediately delete and recreate the container. First find the root cause.

---

# Commands Worth Memorizing Naturally

These commands are used frequently enough that they should eventually become automatic:

```bash
docker ps
docker ps -a

docker images
docker pull
docker build
docker run

docker stop
docker start
docker restart
docker rm
docker rmi

docker logs
docker exec
docker inspect
docker stats

docker network ls
docker network inspect

docker volume ls
docker volume inspect

docker compose up -d
docker compose ps
docker compose logs
docker compose exec
docker compose down

docker buildx ls
docker buildx build

docker system df
```

Everything else can be looked up when needed.

---

# Mental Model

```text
Dockerfile
    │
    ▼
BuildKit
    │
    ▼
Image
├── RootFS / Layers
└── Config
    │
    ▼
docker run
    │
    ▼
Container
├── Process
├── Writable Layer
├── Network
├── Mounts / Volumes
└── Runtime Config
```

The goal is not to memorize every Docker command.

The goal is to understand which Docker object you are manipulating:

```text
Image
Container
Network
Volume
Builder
Compose Project
```

and then choose the appropriate command for that object.
