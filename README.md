# Microservices – Dockerization and Deployment

## Project Overview

This project demonstrates the containerization and deployment of four Node.js microservices using Docker and Docker Compose.

The application consists of:

- User Service
- Product Service
- Order Service
- Gateway Service

Each service runs independently in its own Docker container. Docker Compose manages all four containers through a shared Docker bridge network.

## Technologies Used

- Node.js 20 Alpine
- Express.js
- Docker
- Docker Compose
- Docker Bridge Network
- Axios
- npm

## Service Configuration

| Service | Port | Main Endpoints |
|---|---:|---|
| User Service | 3000 | `/health`, `/users` |
| Product Service | 3001 | `/health`, `/products` |
| Order Service | 3002 | `/health`, `/orders` |
| Gateway Service | 3003 | `/health`, `/api/users`, `/api/products`, `/api/orders` |

## Project Structure

```text
Microservices-Task-Praveen_Reddy/
│
├── Microservices/
│   ├── user-service/
│   │   ├── Dockerfile
│   │   ├── package.json
│   │   └── app.js
│   │
│   ├── product-service/
│   │   ├── Dockerfile
│   │   ├── package.json
│   │   └── app.js
│   │
│   ├── order-service/
│   │   ├── Dockerfile
│   │   ├── package.json
│   │   └── app.js
│   │
│   ├── gateway-service/
│   │   ├── Dockerfile
│   │   ├── package.json
│   │   └── app.js
│   │
│   └── docker-compose.yml
│
├── screenshots/
│   ├── create-order-post.png
│   ├── docker-containers.png
│   ├── docker-desktop-containers.png
│   ├── docker-network.png
│   ├── gateway-get-apis.png
│   ├── health-checks.png
│   ├── order-details.png
│   └── verify-order.png
│
├── .gitignore
├── LICENSE
└── README.md
```

## Docker Implementation

Each microservice has its own Dockerfile.

The Dockerfiles perform the following operations:

1. Use Node.js 20 Alpine as the base image.
2. Set `/app` as the working directory.
3. Copy `package.json`.
4. Install dependencies using `npm install`.
5. Copy application source code.
6. Expose the respective service port.
7. Start the application using `npm start`.

## Docker Network

All four containers are connected through a shared Docker bridge network.

**Network:** `microservices-network`

Services communicate internally using Docker Compose service names rather than container IP addresses.

For example, the Gateway Service communicates with:
- `http://user-service:3000`
- `http://product-service:3001`
- `http://order-service:3002`

## Build and Start Services

Open PowerShell in the project directory and execute:

```powershell
cd Microservices
docker compose up --build
```

This builds the Docker images and starts all four containers.

## Verify Running Containers

```powershell
docker ps
```

## Health Check Testing

```powershell
curl.exe http://localhost:3000/health
curl.exe http://localhost:3001/health
curl.exe http://localhost:3002/health
curl.exe http://localhost:3003/health
```

Each service returns its respective healthy status.

## API Endpoint Testing

### 1. User Service

```powershell
curl.exe http://localhost:3000/users
```

### 2. Product Service

```powershell
curl.exe http://localhost:3001/products
```

### 3. Order Service

```powershell
curl.exe http://localhost:3002/orders
```

### 4. Gateway Service

**Get Users**

```powershell
curl.exe http://localhost:3003/api/users
```

**Get Products**

```powershell
curl.exe http://localhost:3003/api/products
```

**Get Orders**

```powershell
curl.exe http://localhost:3003/api/orders
```

### 5. Create an Order (POST)

The Gateway Service forwards the order creation request to the Order Service.

```powershell
$body = '{"userId":1,"productId":1}'

Invoke-RestMethod -Uri "http://localhost:3003/api/orders" -Method Post -ContentType "application/json" -Body $body
```

Verify the created order:

```powershell
curl.exe http://localhost:3003/api/orders
```

**Note:** Order data is maintained in memory. It resets when the Order Service restarts.

## View Container Logs

View logs for all services:

```powershell
docker compose logs
```

Follow logs continuously:

```powershell
docker compose logs -f
```

## Stop Services

```powershell
docker compose down
```

This stops and removes the containers and the Compose-created network.

## Screenshots

### Docker Containers

![Docker Containers](screenshots/docker-containers.png)

### Docker Desktop – Running Containers

![Docker Desktop Containers](screenshots/docker-desktop-containers.png)

### Health Checks – All Four Services

![Health Checks](screenshots/health-checks.png)

### Gateway API Testing

![Gateway GET APIs](screenshots/gateway-get-apis.png)

### Create Order – POST Request

![Create Order POST](screenshots/create-order-post.png)

### Order Details

![Order Details](screenshots/order-details.png)

### Verify Created Orders

![Verify Order](screenshots/verify-order.png)

### Docker Network

![Docker Network](screenshots/docker-network.png)

## Conclusion

Successfully containerized four Node.js microservices using Docker and configured Docker Compose for multi-container application management.

Verified the health status of all services, tested individual service APIs, validated Gateway routing, created orders through POST requests, and verified inter-container communication through the shared Docker bridge network.

This project demonstrates practical knowledge of Dockerfile creation, Docker image building, container deployment, Docker Compose, Docker networking, and microservices communication.
