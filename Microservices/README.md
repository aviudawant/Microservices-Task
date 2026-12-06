# Microservices with Docker & Docker Compose

This project containerizes three Node.js (Express) microservices and runs them together with Docker Compose on a shared network.

| Service | Port | Description |
|---|---|---|
| **user-service** | 3000 | Returns a list of users |
| **product-service** | 3001 | Returns a list of products |
| **gateway-service** | 3003 | API gateway that forwards requests to the user and product services |

## Architecture

```
                 ┌──────────────────────────────┐
  Browser  ───►  │  gateway-service  :3003      │
                 └──────┬────────────────┬──────┘
                        │                │
         http://user-service:3000   http://product-service:3001
                        │                │
                 ┌──────▼──────┐  ┌──────▼─────────┐
                 │ user-service│  │ product-service│
                 │    :3000    │  │     :3001      │
                 └─────────────┘  └────────────────┘

        All containers share the "microservices-network" bridge network
```

Inside the network, the gateway reaches the other services by their **service names** (`user-service`, `product-service`). Docker's built-in DNS resolves these names, so `localhost` is only used from the host machine.

## Project Structure

```
.
├── user-service/
│   ├── app.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── product-service/
│   ├── app.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── gateway-service/
│   ├── app.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── screenshots/
├── docker-compose.yml
└── README.md
```

## Dockerfile Overview

All three services use the same Dockerfile pattern; only the exposed port differs.

```dockerfile
FROM node:18-alpine          # Lightweight official Node.js base image
WORKDIR /app                 # Working directory inside the container
COPY package*.json ./        # Copy dependency manifest first (layer caching)
RUN npm install              # Install dependencies (express, axios)
COPY . .                     # Copy application source
EXPOSE 3000                  # 3000 / 3001 / 3003 depending on the service
CMD ["node", "app.js"]       # Start the service
```

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose v2)
- Git
- Free ports: **3000**, **3001**, **3003**

Check the installation:

```bash
docker --version
docker compose version
```

## Setup Instructions

1. **Start Docker Desktop** and wait until it shows **"Engine running"**.

2. **Clone the repository**

   ```bash
   git clone <your-fork-url>
   cd Microservices-Task
   ```

3. **Build and start all services**

   ```bash
   docker compose up --build
   ```

   Expected output:

   ```
   user-service     | User service running on port 3000
   product-service  | Product service running on port 3001
   gateway-service  | Gateway service running on port 3003
   ```

   To run in the background instead, add `-d`:

   ```bash
   docker compose up --build -d
   ```

4. **Check the container status** (from the project folder)

   ```bash
   docker compose ps
   ```

5. **Stop all services**

   ```bash
   docker compose down
   ```

## How to Test Each Service

Open the URLs in a browser, or use `curl` (or `Invoke-RestMethod` in PowerShell).

### User Service (port 3000)

| Endpoint | Expected Response |
|---|---|
| `http://localhost:3000/health` | `{"status":"User Service is healthy"}` |
| `http://localhost:3000/users` | `[{"id":1,"name":"John Doe"},{"id":2,"name":"Jane Smith"}]` |

```bash
curl http://localhost:3000/health
curl http://localhost:3000/users
```

### Product Service (port 3001)

| Endpoint | Expected Response |
|---|---|
| `http://localhost:3001/health` | `{"status":"Product Service is healthy"}` |
| `http://localhost:3001/products` | `[{"id":1,"name":"Laptop","price":999},{"id":2,"name":"Phone","price":699}]` |

```bash
curl http://localhost:3001/health
curl http://localhost:3001/products
```

### Gateway Service (port 3003)

| Endpoint | Expected Response |
|---|---|
| `http://localhost:3003/health` | `{"status":"Gateway Service is healthy"}` |
| `http://localhost:3003/api/users` | User list, fetched from user-service through the gateway |
| `http://localhost:3003/api/products` | Product list, fetched from product-service through the gateway |

```bash
curl http://localhost:3003/health
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
```

If `/api/users` and `/api/products` return data, the services are communicating over the shared Docker network.

> **Note:** The gateway code also defines `/api/orders` routes that call an `order-service` on port 3002. That service is not part of this task, so those routes return `{"error":"Error fetching orders"}`.

### PowerShell Alternative

```powershell
Invoke-RestMethod http://localhost:3003/api/users
Invoke-RestMethod http://localhost:3003/api/products
```

## Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| `failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine` | Docker Desktop is not running | Start Docker Desktop and wait for "Engine running". Run `docker info` to confirm. |
| `Bind for 0.0.0.0:3001 failed: port is already allocated` | A previous container or local Node process is using the port | Run `docker ps` and `docker stop <id>`, or `docker compose down`. Outside Docker: `netstat -ano \| findstr :3001` then `taskkill /PID <PID> /F`. |
| `Conflict. The container name "/user-service" is already in use` | An old container with the same name exists | `docker rm -f user-service` or `docker container prune -f` |
| `no configuration file provided: not found` | Command run outside the folder containing `docker-compose.yml`, or file saved as `docker-compose.yml.txt` | `cd` into the project folder; check the file name with `dir` / `ls`. |
| Gateway returns `{"error":"Error fetching users"}` | Gateway started alone with `docker run`, so it cannot resolve `user-service` | Start everything with `docker compose up` so all services share the network. |
| `Cannot find module '/app/app.js'` | `CMD` points to the wrong entry file | Make sure the file name in `CMD` matches the service's main file. |
| Changes in code not reflected | Old image is cached | Rebuild: `docker compose up --build` (or `docker compose build --no-cache`). |
| WSL / virtualization error when starting Docker Desktop | WSL 2 out of date or virtualization disabled | Run `wsl --update` as Administrator, restart, and enable virtualization in BIOS if needed. |

Useful commands:

```bash
docker compose logs                   # View logs of all services
docker compose logs gateway-service   # View logs of one service
docker compose ps                     # Show container status
docker compose restart                # Restart all services
docker network ls                     # List networks
docker network inspect microservices-task_microservices-network   # Name prefix = project folder name
```

## Screenshots

### 1. All services started with `docker compose up`
![docker compose up](screenshots/compose-up.png)

### 2. Containers running in Docker Desktop
![Docker Desktop](screenshots/docker-desktop.png)

### 3. `docker compose ps` output
![docker compose ps](screenshots/compose-ps.png)

### 4. User Service – `localhost:3000`
![User Service](screenshots/user-service.png)

### 5. Product Service – `localhost:3001`
![Product Service](screenshots/product-service.png)

### 6. Gateway Service – `localhost:3003`
![Gateway Service](screenshots/gateway-service.png)
