# 🏪 Online Store - Microservices Architecture

A learning project demonstrating a complete microservices-based e-commerce platform built with modern cloud-native technologies. This repository organization contains all services, infrastructure, and deployment configurations for the Online Store application.

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Architecture](#architecture)
- [Repository Structure](#-repository-structure)
- [Technology Stack](#technology-stack)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Local Development](#local-development)
  - [Kubernetes Deployment](#kubernetes-deployment)
- [Services](#-services)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Project Overview

This is a **learning project** designed to explore and implement best practices in:
- **Microservices Architecture**: Independent, scalable services communicating via APIs and message queues
- **Cloud-Native Development**: Containerized services deployed on Kubernetes
- **Infrastructure as Code**: Terraform for cloud resource management, Helm for Kubernetes deployments
- **CI/CD Pipelines**: GitHub Actions for automated testing and deployments
- **Event-Driven Architecture**: Kafka for asynchronous communication between services

The platform simulates a complete online store with authentication, product management, order processing, and administrative functions.

---

## Architecture

```
┌──────────────────────────────────────────────────┐
│          Online Store UI (React)                 │
└────────────────────┬─────────────────────────────┘
                     │ GraphQL
                     ▼
┌──────────────────────────────────────────────────┐
│    GraphQL Gateway (HotChocolate Stitching)      │
└──────┬──────────────┬──────────────┬─────────────┘
       │              │              │
       │       ┌──────┴──────┐       │
       ▼       ▼             ▼       ▼
   ┌────────┐┌────────┐┌────────┐┌────────┐
   │ Auth   ││Product ││ Order  ││Manager │
   │Service ││Service ││Service ││Service │
   └────────┘└────────┘└────────┘└────────┘
       │       │        │        │
       │   ┌───┘        │        │
       │   │            │        │
       │   ▼            │        │
       │  ┌──────────────┐       │
       │  │    Redis     │       │
       │  │ (Product     │       │
       │  │  Image Cache)│       │
       │  └──────────────┘       │
       │                         │
       └──────────┬──────────────┘
                  │
                  ▼
     ┌────────────────────────────────┐
     │     PostgreSQL (All Services)  │
     │  - Auth Database               │
     │  - Product Database            │
     │  - Order Database              │
     │  - Manager Database            │
     └────────────────────────────────┘
     (Persistence layer)


       ┌────────────────────────────────┐
       │    Kafka (Event Streaming)     │
       │  - Publishers:                 │
       │    • Auth Service              │
       │    • Order Service             │
       │    • Manager Service           │
       │  - Subscribers:                │
       │    • All Services              │
       └────────────────────────────────┘
       (Independent message broker)
         ▲        │
         └────────┘
       (Event-driven communication)
```

**Dependency Summary:**
- 🔵 **All Services** → PostgreSQL (data persistence, each service has own database)
- 📨 **Auth, Order, Manager** → Kafka (publish events)
- 📨 **All Services** ← Kafka (subscribe to events)
- 🔴 **Product Service Only** → Redis (cache product images)

---

## 📦 Repository Structure

### Core Services

| Repository | Purpose | Tech Stack |
|-----------|---------|-----------|
| **[OnlineStore.AuthService](../../../../OnlineStore.AuthService)** | User authentication & authorization | .NET 8, PostgreSQL, GraphQL, JWT, Kafka |
| **[OnlineStore.ProductService](../../../../OnlineStore.ProductService)** | Product catalog management | .NET 8, PostgreSQL, GraphQL, gRPC, Redis |
| **[OnlineStore.OrderService](../../../../OnlineStore.OrderService)** | Order processing & management | .NET 8, PostgreSQL, GraphQL, Kafka |
| **[OnlineStore.ManagerService](../../../../OnlineStore.ManagerService)** | Admin/Management operations | .NET 8, PostgreSQL, GraphQL, Kafka |
| **[OnlineStore.Gateway](../../../../OnlineStore.Gateway)** | GraphQL Gateway & schema stitching | .NET 8, HotChocolate, Schema Stitching |

### Infrastructure & DevOps

| Repository | Purpose |
|-----------|---------|
| **[OnlineStore.Infrastructure](../../../../OnlineStore.Infrastructure)** | Kubernetes manifests, Helm charts, Strimzi Kafka setup |
| **[OnlineStore.Terraform](../../../../OnlineStore.Terraform)** | Infrastructure as Code for Azure cloud resources |
| **[OnlineStore.DevOps](../../../../OnlineStore.DevOps)** | CI/CD workflows and deployment scripts |
| **[OnlineStore.LocalEnvironment](../../../../OnlineStore.LocalEnvironment)** | Docker Compose for local development |

### Shared Components

| Repository | Purpose |
|-----------|---------|
| **[OnlineStore.CommonComponent](../../../../OnlineStore.CommonComponent)** | Shared libraries (gRPC definitions, Kafka utilities, common models) |
| **[OnlineStore.UI](../../../../OnlineStore.UI)** | Frontend React application |

---

## Technology Stack

### Backend
- **Runtime**: .NET 8
- **Language**: C#
- **API**: GraphQL (via HotChocolate) + internal gRPC for service-to-service
- **Gateway Pattern**: HotChocolate Schema Stitching for unified GraphQL endpoint
- **Authentication**: JWT tokens, OAuth2 ready
- **Data Access**: Entity Framework Core with Code-First migrations
- **Testing**: xUnit, Testcontainers

### Data & Messaging
- **Relational DB**: PostgreSQL 15+
- **Cache**: Redis
- **Message Queue**: Apache Kafka (via Strimzi in Kubernetes)
- **Event Streaming**: Kafka topics for asynchronous communication

### DevOps & Infrastructure
- **Containerization**: Docker
- **Container Registry**: GitHub Container Registry (GHCR), Azure Container Registry (ACR)
- **Orchestration**: Kubernetes 1.24+
- **IaC**: Terraform, Helm
- **CI/CD**: GitHub Actions
- **Cloud**: Microsoft Azure (AKS, PostgreSQL Flexible Server, Redis Cache)

### Frontend
- **Framework**: React
- **Build**: Node.js toolchain
- **Styling**: Modern CSS/CSS-in-JS

---

## 🚀 Getting Started

### Prerequisites

**Global Requirements:**
- Docker Desktop (for local container development)
- .NET 8 SDK
- kubectl 1.24+
- Helm 3.x
- Azure CLI (for Azure deployment)
- Node.js 18+ (for UI development)

**For Kubernetes:**
- Access to an AKS cluster or local Kubernetes (Docker Desktop / Minikube)
- Private GHCR read token (for pulling images from GitHub Container Registry)

### Local Development

#### Option 1: Docker Compose (Recommended for Beginners)

The [OnlineStore.LocalEnvironment](../../../../OnlineStore.LocalEnvironment) provides a complete local setup with all services, databases, and infrastructure:

```bash
cd OnlineStore.LocalEnvironment

# Start all services
./run_all.ps1

# Or start with specific registries
./start-with-ghcr.ps1  # Use GitHub Container Registry images
./start-with-acr.ps1   # Use Azure Container Registry images
```

This brings up:
- All microservices (.NET APIs)
- PostgreSQL and Redis
- Kafka (Zookeeper + Broker)
- Kafdrop (Kafka UI)
- Frontend (React UI)

**Access Points:**
- Frontend UI: http://localhost:3000
- API Gateway: http://localhost:5000
- Kafdrop (Kafka UI): http://localhost:9000
- Local services run on ports 5001-5005

#### Option 2: Individual Service Development

Develop and run services locally:

```bash
# Auth Service
cd OnlineStore.AuthService
dotnet restore
dotnet build
dotnet run --project app/OnlineStore.AuthService.Api

# Product Service
cd OnlineStore.ProductService
dotnet restore
dotnet build
dotnet run

# Tests
dotnet test
```

#### Database Migrations

Services use Entity Framework Core migrations:

```bash
cd OnlineStore.ProductService/OnlineStore.ProductService.DataAccess

# Create a new migration
Add-Migration InitialCreate -Context ProductDbContext -o Migrations

# Apply migrations (automatic on app startup, or manual):
Update-Database -Context ProductDbContext
```

### Kubernetes Deployment

#### Prerequisites
1. Access to an AKS cluster or local Kubernetes
2. kubectl configured to access your cluster
3. Helm 3.x installed
4. GitHub Container Registry read token stored as `ghcr-secret`

#### Deploy

```bash
cd OnlineStore.Infrastructure/helm

# Update dependencies
helm dependency update

# Deploy the application
helm upgrade --install onlinestore . \
  --namespace onlinestore \
  --set image.registry=ghcr.io/store-engine \
  -f image-tags.yaml \
  -f values-stable-infra.yaml \
  --create-namespace \
  --wait --timeout 15m

# Verify deployment
kubectl get pods -n onlinestore
```

**Setup Private Registry Access:**

```bash
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=<github-username> \
  --docker-password=<github-pat> \
  -n onlinestore
```

#### Troubleshooting

- **Strimzi Kafka**: See [OnlineStore.Infrastructure/STRIMZI-SETUP.md](../../../../OnlineStore.Infrastructure/blob/main/STRIMZI-SETUP.md)
- **Deployment issues**: Check [OnlineStore.Infrastructure/DEPLOYMENT_INTERNAL_REFERENCE.md](../../../../OnlineStore.Infrastructure/blob/main/DEPLOYMENT_INTERNAL_REFERENCE.md)

---

## 📚 Services

### 1. **Auth Service** - `OnlineStore.AuthService`
Handles user authentication, JWT token generation, and authorization.

**Key Features:**
- User registration and login
- JWT token generation and validation
- Role-based access control (RBAC)
- Password hashing and security
- Event publishing (user registration, role changes)

**API Endpoints:**
- `POST /auth/register` - Register new user
- `POST /auth/login` - Authenticate and get token
- `POST /auth/refresh` - Refresh JWT token
- `GET /auth/validate` - Validate token

**Database:** PostgreSQL with custom `auth_users` schema  
**Messaging:** Kafka (publishes user events)  
**Documentation:** [OnlineStore.AuthService/README.md](../../../../OnlineStore.AuthService/blob/main/README.md)

---

### 2. **Product Service** - `OnlineStore.ProductService`
Manages product catalog, inventory, and product information.

**Key Features:**
- Product CRUD operations
- Category management
- Inventory tracking
- Product search and filtering
- Product image caching via Redis
- gRPC interface for internal communication

**API Endpoints:**
- `GET /products` - List all products
- `GET /products/{id}` - Get product details
- `POST /products` - Create product
- `PUT /products/{id}` - Update product
- `DELETE /products/{id}` - Delete product

**Database:** PostgreSQL with dedicated product schema  
**Cache:** Redis (product images)  
**Communication:** GraphQL (external), gRPC (internal services)  
**Documentation:** [OnlineStore.ProductService/README.md](../../../../OnlineStore.ProductService/blob/main/README.md)

---

### 3. **Order Service** - `OnlineStore.OrderService`
Processes and manages customer orders.

**Key Features:**
- Order creation and management
- Order status tracking
- Payment integration ready
- Event publishing for order events
- Kafka integration for asynchronous processing

**API Endpoints:**
- `GET /orders` - List user's orders
- `POST /orders` - Create new order
- `GET /orders/{id}` - Get order details
- `PUT /orders/{id}` - Update order status

**Database:** PostgreSQL with order schema  
**Messaging:** Kafka (publishes order events)  
**Documentation:** [OnlineStore.OrderService/README.md](../../../../OnlineStore.OrderService/blob/main/README.md)

---

### 4. **Manager Service** - `OnlineStore.ManagerService`
Administrative operations and management tasks.

**Key Features:**
- Admin dashboard operations
- User management
- System monitoring
- Reporting and analytics
- Event publishing and consumption for admin operations

**Database:** PostgreSQL with manager/admin schema  
**Messaging:** Kafka (publishes/subscribes to admin events)  
**Documentation:** [OnlineStore.ManagerService/README.md](../../../../OnlineStore.ManagerService/blob/main/README.md)

---

### 5. **GraphQL Gateway** - `OnlineStore.Gateway`
Single entry point providing a unified GraphQL schema by stitching schemas from all backend services.

**Key Features:**
- Schema stitching via HotChocolate
- Unified GraphQL endpoint (`/gateway/graphql`)
- Transparent remote schema integration from microservices
- Authorization header pass-through to backend services
- CORS support with environment-based configuration
- WebSocket support for GraphQL subscriptions

**Implementation:**
- **Framework**: HotChocolate.AspNetCore + HotChocolate.Stitching
- **Pattern**: GraphQL Gateway pattern
- **Service Integration**: Each microservice exposes its own GraphQL schema
- **Configuration**: `service-configs.json` defines remote services and their schemas
- **Authentication**: Passes JWT tokens from client to backend services

**How it works:**
1. Gateway loads service configuration from `service-configs.json`
2. Each service URI is resolved from environment variables (Auth, Product, Order, Manager)
3. Remote GraphQL schemas are fetched from each service
4. Schemas are stitched together into a single unified schema
5. Frontend queries against unified `/gateway/graphql` endpoint
6. Gateway resolves fields to appropriate backend services

**Example Schema Extension:**
```graphql
# Stitching configuration from service-configs.json
{
  "name": "productservice",
  "uri": "http://product-service:5002/graphql",
  "schemaFileName": "Schemas/Stitching_products.graphql"
}
```

**Documentation:** [OnlineStore.Gateway/README.md](../../../../OnlineStore.Gateway/blob/main/README.md)

---

### 6. **Frontend UI** - `OnlineStore.UI`
React-based user interface for the online store.

**Key Features:**
- Product browsing
- Shopping cart
- User authentication flow
- Order management
- Responsive design

**Technology:** React, Node.js, modern CSS  
**Deployment:** As containerized Node.js app or static site  
**Documentation:** [OnlineStore.UI/README.md](../../../../OnlineStore.UI/blob/main/README.md)

---

### 7. **Common Components** - `OnlineStore.CommonComponent`
Shared libraries used across services.

**Contents:**
- **gRPC Definitions**: Proto files for inter-service communication
- **Kafka Utilities**: Message producers, consumers, event serialization
- **Common Models**: Shared DTOs and domain models
- **Base Abstractions**: Common interfaces and abstract classes

**Package Distribution:** NuGet packages  
**Documentation:** [OnlineStore.CommonComponent/README.md](../../../../OnlineStore.CommonComponent/blob/main/README.md)

---

## 🏭 Infrastructure & Deployment

### Local Development Environment
**Repository:** [OnlineStore.LocalEnvironment](../../../../OnlineStore.LocalEnvironment)

Provides complete Docker Compose stack for local development with all required services pre-configured.

```bash
./run_all.ps1 # Start everything
docker-compose down # Stop everything
```

### Kubernetes Infrastructure
**Repository:** [OnlineStore.Infrastructure](../../../../OnlineStore.Infrastructure)

Helm charts and Kubernetes manifests for production-grade deployment:
- **Application Chart**: Helm chart for the entire OnlineStore application
- **Strimzi Kafka**: KRaft-mode Kafka cluster with operator
- **Dependencies**: PostgreSQL, Redis via Bitnami Helm repos
- **Monitoring**: Kafdrop for Kafka visualization

### Infrastructure as Code
**Repository:** [OnlineStore.Terraform](../../../../OnlineStore.Terraform)

Terraform configuration for Azure cloud resources:
- **AKS Cluster**: Kubernetes cluster provisioning
- **Networking**: VNets, subnets, NSGs
- **Data Services**: PostgreSQL Flexible Server, Redis Cache
- **Container Registry**: ACR for image storage
- **Monitoring**: Application Insights, Log Analytics

**Files:**
- `main.tf` - Main infrastructure
- `variables.tf` - Input variables
- `terraform.tfvars` - Environment-specific values
- `k8s-manifests/` - Kubernetes resource templates

**Documentation:** [OnlineStore.Terraform/README.md](../../../../OnlineStore.Terraform/blob/main/README.md)

### CI/CD Pipelines
**Repository:** [OnlineStore.DevOps](../../../../OnlineStore.DevOps)

GitHub Actions workflows for:
- **Build & Test**: Compile services, run unit/integration tests
- **Container Build**: Build Docker images and push to registries
- **Deployment**: Deploy to AKS via Helm
- **Manual Workflows**: On-demand build and deployment triggers

**Key Workflows:**
- Build on push to main
- Deploy to staging on release
- Deploy to production via manual trigger

---

## 🧪 Testing

### Unit Tests
Each service includes unit tests:

```bash
dotnet test OnlineStore.AuthService/tests/OnlineStore.AuthService.Core.UnitTests
dotnet test OnlineStore.ProductService/tests/OnlineStore.ProductService.UnitTests
```

### Integration Tests
Services include integration tests with Testcontainers (spins up real PostgreSQL/Kafka):

```bash
dotnet test OnlineStore.AuthService/tests/OnlineStore.AuthService.Core.IntegrationTests
dotnet test OnlineStore.ProductService/tests/OnlineStore.ProductService.IntegrationTests
```

### Run All Tests
```bash
dotnet test <ServiceName>/<ServiceName>.sln --configuration Release
```

---

## 🔐 Security Considerations

This is a **learning project**. Production deployments should include:

- ✅ **Secrets Management**: Azure Key Vault integration
- ✅ **TLS/HTTPS**: Proper certificate management
- ✅ **API Authentication**: JWT token validation on all endpoints
- ✅ **Network Policies**: Kubernetes network policies for service isolation
- ✅ **RBAC**: Kubernetes and application-level role-based access control
- ✅ **Image Scanning**: Container image vulnerability scanning
- ✅ **Audit Logging**: Comprehensive audit trails for compliance

---

## 📖 Documentation

Each repository contains detailed documentation:

| Repository | Key Documents |
|-----------|---|
| **Auth Service** | [README.md](../../../../OnlineStore.AuthService/blob/main/README.md), [AGENTS.md](../../../../OnlineStore.AuthService/blob/main/AGENTS.md) |
| **Product Service** | [README.md](../../../../OnlineStore.ProductService/blob/main/README.md), [AGENTS.md](../../../../OnlineStore.ProductService/blob/main/AGENTS.md) |
| **Order Service** | [README.md](../../../../OnlineStore.OrderService/blob/main/README.md), [AGENTS.md](../../../../OnlineStore.OrderService/blob/main/AGENTS.md) |
| **Gateway** | [README.md](../../../../OnlineStore.Gateway/blob/main/README.md), [AGENTS.md](../../../../OnlineStore.Gateway/blob/main/AGENTS.md) |
| **Infrastructure** | [README.md](../../../../OnlineStore.Infrastructure/blob/main/README.md), [STRIMZI-SETUP.md](../../../../OnlineStore.Infrastructure/blob/main/STRIMZI-SETUP.md), [DEPLOYMENT_INTERNAL_REFERENCE.md](../../../../OnlineStore.Infrastructure/blob/main/DEPLOYMENT_INTERNAL_REFERENCE.md) |
| **Terraform** | [README.md](../../../../OnlineStore.Terraform/blob/main/README.md), [ARCHITECTURE.md](../../../../OnlineStore.Terraform/blob/main/ARCHITECTURE.md), [DEPLOYMENT_SUMMARY.md](../../../../OnlineStore.Terraform/blob/main/DEPLOYMENT_SUMMARY.md) |
| **Local Environment** | [README.md](../../../../OnlineStore.LocalEnvironment/blob/main/README.md) |

---

## 🤝 Contributing

This is a learning project. Feel free to:

1. **Learn** from the code and architecture
2. **Experiment** with different technologies and patterns
3. **Contribute** improvements and fixes
4. **Share** knowledge with the community

### Development Workflow

1. Create a feature branch: `git checkout -b feature/my-feature`
2. Make changes and commit: `git commit -am 'Add feature'`
3. Push to branch: `git push origin feature/my-feature`
4. Submit pull request with clear description

### Code Standards

- **Language**: C# for .NET services
- **Linting**: Follow .NET naming conventions
- **Testing**: Write tests for new features
- **Commits**: Use clear, descriptive commit messages
- **Documentation**: Update relevant README files

---

## 📋 System Architecture Decision Records

**Key Architectural Patterns:**
- **Microservices**: Independent, deployable service units
- **Database Per Service**: Each service owns its data storage
- **API Gateway Pattern**: Single entry point for client requests
- **Event-Driven Communication**: Kafka for asynchronous, decoupled messaging
- **Container-Native**: Docker containers with Kubernetes orchestration
- **Infrastructure as Code**: Terraform for reproducible infrastructure

**Technology Choices:**
- **.NET 8**: Modern, performant runtime with strong ecosystem
- **PostgreSQL**: Reliable RDBMS with JSONB support
- **Kafka**: Distributed event streaming platform for scalability
- **Kubernetes**: Industry-standard container orchestration
- **Helm**: Package manager for Kubernetes deployments

---

## 📝 License

This project is provided as-is for learning purposes. See individual repository LICENSE files for details.

---

## 🚦 Getting Help

**For specific service issues:**
- Check the relevant service's README and AGENTS.md
- Review inline code documentation
- Check infrastructure setup guides

**Common Issues:**
- **Port conflicts**: Ensure required ports (3000, 5000, 5001-5005, 9000) are available
- **Database connection**: Verify PostgreSQL is running and accessible
- **Kafka issues**: See [STRIMZI-SETUP.md](../../../../OnlineStore.Infrastructure/blob/main/STRIMZI-SETUP.md)
- **Kubernetes errors**: Check [DEPLOYMENT_INTERNAL_REFERENCE.md](../../../../OnlineStore.Infrastructure/blob/main/DEPLOYMENT_INTERNAL_REFERENCE.md)

---

## 🎓 Learning Resources

This project demonstrates:
- Microservices architecture patterns
- Event-driven system design
- Cloud-native development (Azure, Kubernetes)
- Infrastructure automation (Terraform, Helm)
- Containerization best practices
- CI/CD pipeline design
- API design and documentation
- Database design and migrations
- Testing strategies (unit, integration, E2E)
- Security best practices

Perfect for learning modern cloud-native development practices!

---

**Happy Learning! 🚀**

For questions or suggestions about this learning project, feel free to contribute or open discussions in the respective repositories.
