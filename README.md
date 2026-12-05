# Microservices – Dockerization and Deployment

## Project Overview

This project demonstrates the containerization and deployment of four Node.js microservices using Docker and Docker Compose.

The application consists of the following services:

- User Service
- Product Service
- Order Service
- Gateway Service

Each microservice runs independently in its own Docker container. Docker Compose is used to manage all containers through a shared Docker bridge network.

## Technologies Used

- Node.js 20 Alpine
- Docker
- Docker Compose
- Docker Bridge Network
- npm

## Service Configuration

| Service | Port | Endpoint |
|---|---:|---|
| User Service | 3000 | `/users` |
| Product Service | 3001 | `/products` |
| Order Service | 3002 | `/orders` |
| Gateway Service | 3003 | `/api` |

## Project Structure

```text
Microservices/
│
├── user-service/
│   ├── Dockerfile
│   ├── package.json
│   └── source files
│
├── product-service/
│   ├── Dockerfile
│   ├── package.json
│   └── source files
│
├── order-service/
│   ├── Dockerfile
│   ├── package.json
│   └── source files
│
├── gateway-service/
│   ├── Dockerfile
│   ├── package.json
│   └── source files
│
└── docker-compose.yml
```

## Docker Implementation

Each microservice has a separate Dockerfile.

The Dockerfiles use Node.js 20 Alpine as the base image and perform the following operations:

1. Set `/app` as the working directory.
2. Copy `package.json`.
3. Install dependencies using `npm install`.
4. Copy application source code.
5. Expose the respective service port.
6. Start the application using `npm start`.

## Docker Network

All four containers are connected through a shared Docker bridge network:

`microservices-network`

This network allows the microservices to communicate with each other using their Docker Compose service names.

## Build and Start Services

Open a terminal in the Microservices project directory and execute:

```bash
docker compose up --build
```

This command builds the Docker images and starts all four containers.

## Verify Running Containers

To check the container status:

```bash
docker ps
```

## API Endpoint Testing

### 1. User Service

```bash
curl http://localhost:3000/users
```

### 2. Product Service

```bash
curl http://localhost:3001/products
```

### 3. Order Service

```bash
curl http://localhost:3002/orders
```

### 4. Gateway Service

**Users**

```bash
curl http://localhost:3003/api/users
```

**Products**

```bash
curl http://localhost:3003/api/products
```

**Orders**

```bash
curl http://localhost:3003/api/orders
```

You can also access these endpoints directly through your web browser.

## View Container Logs

To check logs for all services:

```bash
docker compose logs
```

To follow logs continuously:

```bash
docker compose logs -f
```

## Stop Services

To stop all running services and remove the Compose network:

```bash
docker compose down
```

## Conclusion

Successfully containerized four Node.js microservices using Docker and configured Docker Compose for centralized container orchestration.

Verified container status and tested individual microservice endpoints along with Gateway API routes.

This project demonstrates practical knowledge of Dockerfile creation, image building, container deployment, Docker networking, and multi-container application management.