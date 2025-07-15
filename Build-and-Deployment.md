# Build and Deployment Guide

This guide provides comprehensive instructions for building and deploying the Bit&Beam system in different environments.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Development Environment](#development-environment)
3. [Production Deployment](#production-deployment)
4. [Docker Configuration](#docker-configuration)
5. [Environment Variables](#environment-variables)
6. [Database Configuration](#database-configuration)
7. [Monitoring and Operations](#monitoring-and-operations)
8. [Troubleshooting](#troubleshooting)

## Prerequisites

Before proceeding with any build or deployment, ensure you have:

- [Docker](https://www.docker.com/products/docker-desktop/) (v20.10 or newer) and Docker Compose
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) (for local backend development)
- [Node.js](https://nodejs.org/) v18.19.1+ and [Angular CLI](https://angular.io/cli) (for local frontend development)
- Access to GitHub repository (for CI/CD deployment)
- Server with appropriate resources:
  - 4+ CPU cores
  - 8+ GB RAM
  - 50+ GB storage
  - Optional: NVIDIA GPU for AI acceleration

## Development Environment

### Local Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/amosproj/amos2025ss02-building-documentation-management-system.git
   cd amos2025ss02-building-documentation-management-system/BitAndBeam
   ```

2. **Start all services in development mode**:
   ```bash
   docker compose up
   ```

3. **Access the development services**:
   - Frontend: http://localhost:8080
   - Backend API: http://localhost:5001
   - Swagger API docs: http://localhost:5001/swagger
   - Backend health check: http://localhost:5001/healthz
   - Tika service: http://localhost:9998
   - Ollama API: http://localhost:11434

### Component-Specific Development

#### Backend Development

```bash
cd BitAndBeam/backend/src
dotnet restore
dotnet run
```

#### Frontend Development

```bash
cd BitAndBeam/frontend
npm install
ng serve
```

#### Database Migrations

When making schema changes:

```bash
cd BitAndBeam/backend/src
dotnet ef migrations add <MigrationName>
dotnet ef database update
```

### Testing

Run the test suites:

```bash
# Backend tests
cd BitAndBeam/backend/tests
dotnet test

# Frontend tests
cd BitAndBeam/frontend
npm run test
```

## Production Deployment

### CI/CD Deployment

Bit&Beam uses GitHub Actions for continuous deployment:

1. **Configure deployment environment**:
   - Setup GitHub Secrets:
     - `PROJECT_SERVER_IP`: IP address of the target server
     - `SSH_USER`: SSH username for deployment
     - `SSH_PRIVATE_KEY`: SSH private key for authentication

2. **Push to main branch** to trigger automatic deployment

3. **Verify deployment**:
   - Check GitHub Actions workflow execution
   - Verify health endpoints are responding

### Manual Deployment

For manual deployment to a server:

1. **SSH into the server**:
   ```bash
   ssh user@server
   ```

2. **Clone or pull the repository**:
   ```bash
   git clone https://github.com/amosproj/amos2025ss02-building-documentation-management-system.git
   # or
   cd amos2025ss02-building-documentation-management-system
   git pull
   ```

3. **Deploy using docker compose**:
   ```bash
   cd BitAndBeam
   docker compose -f docker-compose-prod.yml up -d
   ```

4. **For GPU-accelerated Ollama**:
   ```bash
   docker compose -f docker-compose-prod-ollama-gpu.yml up -d
   ```

5. **Access production services**:
   - Web UI: http://amos.b-iq.net
   - Backend API: http://amos.b-iq.net:5000
   - Swagger API docs: http://amos.b-iq.net:5000/swagger
   - Ollama health check: http://amos-gpu.b-iq.net:11434/api/tags

## Docker Configuration

Bit&Beam uses multiple Docker Compose configurations for different scenarios:

### Development Configuration

**File**: `docker-compose.yml`

```yaml
services:
  frontend:
    build: ./frontend
    ports:
      - "8080:80"
    depends_on:
      - backend
      
  backend:
    build: ./backend
    ports:
      - "5001:5000"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
    depends_on:
      - postgres
      - tika
      
  postgres:
    image: postgres:17
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=bitandbeam
      - POSTGRES_PASSWORD=development
      - POSTGRES_DB=bitandbeam
    volumes:
      - postgres_data:/var/lib/postgresql/data
      
  tika:
    build: ./tika
    ports:
      - "9998:9998"
    volumes:
      - tika_tmp:/tmp
      
  ollama:
    image: ollama/ollama:latest
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
```

### Production Configuration

**File**: `docker-compose-prod.yml`

Optimized for production deployment with appropriate settings for security and stability.

### GPU-Accelerated Configuration

**File**: `docker-compose-prod-ollama-gpu.yml`

Includes NVIDIA GPU configuration for Ollama:

```yaml
ollama:
  image: ollama/ollama:latest
  ports:
    - "11434:11434"
  volumes:
    - ollama_data:/root/.ollama
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: 1
            capabilities: [gpu]
```

## Environment Variables

### Backend Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `ASPNETCORE_ENVIRONMENT` | Environment name | Production |
| `ConnectionStrings__DefaultConnection` | Database connection string | Host=postgres;Database=bitandbeam;Username=user;Password=pass |
| `Jwt__Key` | JWT signing key | (secure random string) |
| `Jwt__Issuer` | JWT issuer | bitandbeam.com |
| `Jwt__ExpiryMinutes` | JWT token expiry | 60 |
| `Tika__BaseUrl` | Tika server URL | http://tika:9998 |
| `Ollama__BaseUrl` | Ollama server URL | http://ollama:11434 |
| `Ollama__Model` | AI model name | llama2 |

### Frontend Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `API_URL` | Backend API URL | http://localhost:5001 |
| `ENVIRONMENT` | Environment name | production |

## Database Configuration

### Initial Setup

The database is automatically initialized on first startup with:

1. **Schema creation** - Tables for organizations, users, buildings, documents
2. **Default data** - Admin user and default categories
3. **Indexes** - For optimized document searching

### Backup and Restore

Regular database backups are recommended:

```bash
# Backup
docker exec -t postgres pg_dump -U bitandbeam bitandbeam > backup.sql

# Restore
cat backup.sql | docker exec -i postgres psql -U bitandbeam -d bitandbeam
```

## Monitoring and Operations

### Health Checks

Monitor system health using:

- **Backend API Health**: http://amos.b-iq.net:5000/healthz
- **Ollama LLM Status**: [http://amos-gpu.b-iq.net:11434/api/tags](http://amos-gpu.b-iq.net:11434/api/tags)
- **Tika OCR Service**: http://localhost:9998/version (in development)

### Logs

Access container logs for troubleshooting:

```bash
# View all container logs
docker compose -f docker-compose-prod.yml logs

# View specific service logs
docker compose -f docker-compose-prod.yml logs backend
docker compose -f docker-compose-prod.yml logs frontend

# Follow logs in real-time
docker compose -f docker-compose-prod.yml logs -f backend
```

### Resource Monitoring

Monitor container resource usage:

```bash
docker stats
```

### CI/CD Status

Check deployment status through GitHub Actions:

- [Docker CI Workflow](https://github.com/amosproj/amos2025ss02-building-documentation-management-system/actions/workflows/docker-ci.yml)
- [Frontend Linting](https://github.com/amosproj/amos2025ss02-building-documentation-management-system/actions/workflows/frontend-lint.yml)
- [Backend Linting](https://github.com/amosproj/amos2025ss02-building-documentation-management-system/actions/workflows/backend-lint.yml)
- [OpenAPI Client Generation](https://github.com/amosproj/amos2025ss02-building-documentation-management-system/actions/workflows/openapi-client.yml)

## Troubleshooting

### Common Issues and Solutions

| Issue | Symptoms | Solution |
|-------|----------|----------|
| Database Connection Failures | Backend logs show connection errors | Verify PostgreSQL container is running: `docker compose ps` |
| OCR Service Unavailable | Document uploads fail processing | Check Tika container: `docker compose logs tika` |
| AI Model Loading Issues | Classification not working | Verify Ollama status at health endpoint |
| Frontend Not Loading | Blank page in browser | Check CORS configuration and API URL settings |
| Backend API 500 Errors | Requests fail with internal server error | Check backend logs for exceptions: `docker compose logs backend` |

### Recreating Containers

If experiencing persistent issues, recreate the containers:

```bash
# Development
docker compose down
docker compose up -d

# Production
docker compose -f docker-compose-prod.yml down
docker compose -f docker-compose-prod.yml up -d
```

### Updating Components

To update individual components:

```bash
# Rebuild and update backend
docker compose build backend
docker compose up -d backend

# Rebuild and update frontend
docker compose build frontend
docker compose up -d frontend
```

## Security Considerations

- **JWT Token Security** - Secure signing keys, appropriate expiry
- **HTTPS Configuration** - TLS for production deployments
- **Multi-Tenant Isolation** - Organization-level data boundaries
- **Database Credentials** - Secure passwords for production
- **API Security** - Authentication and authorization

---

For additional assistance with deployment, please contact the development team or create an issue in the GitHub repository.
