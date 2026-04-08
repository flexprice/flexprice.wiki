Flexprice is an [open source billing platform](https://flexprice.io/product/open-source-billing-software) licensed under AGPLv3. You can [self-host Flexprice](https://docs.flexprice.io/docs/getting-started/self-hosting-guide) on your own infrastructure with full feature parity to the cloud version. This guide covers every step from local development with Docker Compose through production deployment on Kubernetes, including environment configuration, security hardening, monitoring, and scaling for high-volume metering.

The source code, Docker configurations, and all deployment files referenced in this guide are available in the [Flexprice GitHub repository](https://github.com/flexprice/flexprice).

## **1\. Prerequisites**

Before you begin, make sure your environment has the following installed:

* **Docker** (20.10+) and **Docker Compose** (v2.0+)  
* **Git** for cloning the repository  
* **Go 1.24** (only needed if building from source)  
* **Linux, macOS, or Windows with WSL** as the host operating system

Flexprice depends on four infrastructure components:

| Component | Version in Repo | Purpose |
| ----- | ----- | ----- |
| PostgreSQL | 17 | Primary database for customers, plans, subscriptions, invoices |
| Apache Kafka | 7.7.1 (KRaft mode) | Message broker for event ingestion and async processing |
| ClickHouse | 24.9 | Analytics database for usage events and metering aggregation |
| Temporal | 1.26.2 | Workflow orchestration for billing cycles, invoice generation, scheduled tasks |

All four are included in the provided docker-compose.yml and require no external setup for local development.

## **2\. Docker Compose Quickstart**

This is the fastest way to get Flexprice running locally. Clone the repository and start the stack:
```bash
git clone https://github.com/flexprice/flexprice.git  
cd flexprice  
make dev-setup
```
The make dev-setup command handles the complete setup: it starts the infrastructure containers, builds the Flexprice application image, initializes databases and Kafka topics, runs migrations, seeds default data, and then starts the Flexprice services. This is the recommended approach for first-time setup.

If you prefer more control over each step, you can run the components individually:
```bash
docker compose up \-d    \# Start infrastructure (Postgres, Kafka, ClickHouse, Temporal)  
make build-image        \# Build the Flexprice application image  
make init-db            \# Initialize databases  
make migrate-ent        \# Run database migrations  
make seed-db            \# Seed default data  
make start-flexprice    \# Start API, consumer, and worker services
```
Once complete, you will have the following services running:

| Service | Port | Description |
| ----- | ----- | ----- |
| Flexprice API | 8080 | REST API server |
| PostgreSQL | 5432 | Primary database |
| Kafka | 29092 (internal) | Event message broker |
| ClickHouse | 8123 (HTTP), 9000 (native) | Usage analytics database |
| Temporal | 7233 | Workflow engine |
| Temporal UI | 8088 | Workflow management dashboard |
| Kafka UI | 8084 | Message broker dashboard (dev profile) |

All services bind to 127.0.0.1 (localhost only) by default, which prevents unintended network exposure during development.

Once the services are running, apply database migrations and start the API:
```bash
make migrate-local  
make run-local-api
```
In a separate terminal, start the Kafka consumer for event processing:
```bash
make run-local-consumer
```
### **Verifying the Setup**

The repository includes a pre-configured API key for local development. Test the setup with a simple API call:
```bash
curl \-X POST http://localhost:8080/v1/events \\  
  \-H "x-api-key: sk\_local\_flexprice\_test\_key" \\  
  \-H "Content-Type: application/json" \\  
  \-d '{  
    "event\_name": "api\_request",  
    "external\_customer\_id": "test\_customer",  
    "properties": {  
      "tokens": "100"  
    }  
  }'
```
A successful response returns HTTP 202 with an event\_id, confirming that the API server, Kafka, and the event processing pipeline are all operational.

## **3\. Kubernetes Deployment with Docker**

For production deployments, Flexprice provides Docker images that can be deployed on any Kubernetes cluster. The repository contains a Dockerfile.ecs optimized for production use:
```bash
\# Builder stage  
FROM golang:1.24-alpine AS builder  
\# ... builds the Go binary

\# Runtime stage  
FROM public.ecr.aws/amazonlinux/amazonlinux:2023  
\# Includes CA certificates and Typst binary (v0.13.1) for PDF generation
```
The production image is based on Amazon Linux 2023 for compatibility with AWS ECS and EKS, but it runs on any container orchestration platform.

### **Deploying the Services**

Flexprice runs three application services, each using the same Docker image differentiated by the FLEXPRICE\_DEPLOYMENT\_MODE environment variable:

1. **API Server**: Handles all REST API requests (port 8080\) — mode: api  
2. **Kafka Consumer**: Processes ingested events from Kafka into ClickHouse — mode: consumer  
3. **Temporal Worker**: Executes billing workflows (invoice generation, subscription lifecycle) — mode: temporal\_worker

In your Kubernetes manifests, define three Deployments using the same image, differentiated by the FLEXPRICE\_DEPLOYMENT\_MODE environment variable:
```bash
\# API Deployment  
apiVersion: apps/v1  
kind: Deployment  
metadata:  
  name: flexprice-api  
spec:  
  replicas: 2  
  template:  
    spec:  
      containers:  
        \- name: api  
          image: flexprice/flexprice:latest  
          ports:  
            \- containerPort: 8080  
          env:  
            \- name: FLEXPRICE\_DEPLOYMENT\_MODE  
              value: "api"  
          envFrom:  
            \- secretRef:  
                name: flexprice-env  
          readinessProbe:  
            httpGet:  
              path: /health  
              port: 8080

\# Consumer Deployment  
apiVersion: apps/v1  
kind: Deployment  
metadata:  
  name: flexprice-consumer  
spec:  
  replicas: 2  
  template:  
    spec:  
      containers:  
        \- name: consumer  
          image: flexprice/flexprice:latest  
          env:  
            \- name: FLEXPRICE\_DEPLOYMENT\_MODE  
              value: "consumer"  
          envFrom:  
            \- secretRef:  
                name: flexprice-env

\# Worker Deployment  
apiVersion: apps/v1  
kind: Deployment  
metadata:  
  name: flexprice-worker  
spec:  
  replicas: 1  
  template:  
    spec:  
      containers:  
        \- name: worker  
          image: flexprice/flexprice:latest  
          env:  
            \- name: FLEXPRICE\_DEPLOYMENT\_MODE  
              value: "temporal\_worker"  
          envFrom:  
            \- secretRef:  
                name: flexprice-env
```
For AWS-based deployments, Flexprice includes a GitHub Actions workflow (deploy.yml) that builds the Docker image, pushes to ECR, and deploys to ECS with OIDC authentication and multi-region matrix support.

## **4\. Environment Variables Reference**

Flexprice is configured entirely through environment variables. The .env.local file in the repository shows the full set of configuration options. Below is a reference of every variable grouped by function.

### **Core Settings**

| Variable | Description | Example |
| ----- | ----- | ----- |
| FLEXPRICE\_DEPLOYMENT\_MODE | Deployment environment | local, api, consumer, temporal\_worker |
| FLEXPRICE\_SERVER\_ADDRESS | API server bind address | :8080 |

### **PostgreSQL**

| Variable | Description | Example |
| ----- | ----- | ----- |
| FLEXPRICE\_POSTGRES\_HOST | Database hostname | localhost |
| FLEXPRICE\_POSTGRES\_PORT | Database port | 5432 |
| FLEXPRICE\_POSTGRES\_USER | Database user | flexprice |
| FLEXPRICE\_POSTGRES\_PASSWORD | Database password | flexprice123 |
| FLEXPRICE\_POSTGRES\_DBNAME | Database name | flexprice |
| FLEXPRICE\_POSTGRES\_SSLMODE | SSL mode | disable, require, verify-full |
| FLEXPRICE\_POSTGRES\_READER\_HOST | Read replica hostname (optional) | pg-reader.internal |

### **ClickHouse**

| Variable | Description | Example |
| ----- | ----- | ----- |
| FLEXPRICE\_CLICKHOUSE\_ADDRESS | ClickHouse native protocol address | localhost:9000 |
| FLEXPRICE\_CLICKHOUSE\_USERNAME | ClickHouse user | flexprice |
| FLEXPRICE\_CLICKHOUSE\_PASSWORD | ClickHouse password | flexprice123 |
| FLEXPRICE\_CLICKHOUSE\_DATABASE | ClickHouse database name | flexprice |

### **Kafka**

| Variable | Description | Example |
| ----- | ----- | ----- |
| FLEXPRICE\_KAFKA\_BROKERS | Kafka broker addresses | localhost:29092 |
| FLEXPRICE\_KAFKA\_USE\_SASL | Enable SASL authentication | false |
| FLEXPRICE\_KAFKA\_SASL\_MECHANISM | SASL mechanism | SCRAM-SHA-256 |
| FLEXPRICE\_KAFKA\_SASL\_USER | SASL username | \`\` |
| FLEXPRICE\_KAFKA\_SASL\_PASSWORD | SASL password | \`\` |
| FLEXPRICE\_KAFKA\_TOPIC | Primary event topic | events |
| FLEXPRICE\_KAFKA\_TOPIC\_LAZY | Lazy processing topic | events\_lazy |
| FLEXPRICE\_KAFKA\_CONSUMER\_GROUP | Consumer group ID | events\_consumer |

### **Temporal**

| Variable | Description | Example |
| ----- | ----- | ----- |
| FLEXPRICE\_TEMPORAL\_ENABLED | Enable Temporal workflows | true |
| FLEXPRICE\_TEMPORAL\_ADDRESS | Temporal server address | localhost:7233 |

### **Authentication**

| Variable | Description | Example |
| ----- | ----- | ----- |
| FLEXPRICE\_AUTH\_PROVIDER | Auth method | api\_key |
| FLEXPRICE\_AUTH\_API\_KEY\_HEADER | Header name for API key | x-api-key |
| FLEXPRICE\_AUTH\_API\_KEY\_KEYS | JSON map of hashed API keys to tenant configs | {...} |
| FLEXPRICE\_ENCRYPTION\_KEY | Encryption key for secrets | 64-char hex string |

### **Optional Integrations**

| Variable | Description | Example |
| ----- | ----- | ----- |
| FLEXPRICE\_CACHE\_ENABLED | Enable caching layer | true |
| FLEXPRICE\_EMAIL\_ENABLED | Enable email notifications | true |
| FLEXPRICE\_EMAIL\_RESEND\_API\_KEY | Resend API key for emails | re\_xxx |
| FLEXPRICE\_SENTRY\_ENABLED | Enable Sentry error tracking | true |
| FLEXPRICE\_SENTRY\_DSN | Sentry DSN | https://xxx@sentry.io/xxx |
| FLEXPRICE\_SVIX\_API\_KEY | Svix API key for webhooks | svix\_xxx |

## **5\. Production Hardening**

### **TLS Termination**

In production, terminate TLS at your load balancer or ingress controller. Flexprice's API server listens on plain HTTP (port 8080), and your reverse proxy handles certificate management. If you are running on Kubernetes, use an Ingress resource with cert-manager or your cloud provider's managed certificate service.

### **Authentication**

For production, configure the FLEXPRICE\_AUTH\_API\_KEY\_KEYS variable with securely generated API key hashes. Each key maps to a tenant ID, user ID, and activation status. Store this value in a Kubernetes Secret or your cloud provider's secrets manager, not in plain text environment files.

The authentication header (x-api-key) is validated on every request. Flexprice returns HTTP 401 for missing or invalid keys.

### **Database Security**

Set FLEXPRICE\_POSTGRES\_SSLMODE to verify-full in production to enforce encrypted database connections with certificate verification. Use managed database services (AWS RDS, Google Cloud SQL, or equivalent) that handle automated backups, failover, and patching.

For ClickHouse, enable TLS on the native protocol port and restrict network access to only the Flexprice application services.

### **Backups**

PostgreSQL holds all critical billing data: customers, plans, subscriptions, invoices, and payment records. Set up automated daily backups with point-in-time recovery enabled. Managed services handle this automatically; for self-managed PostgreSQL, configure continuous WAL archiving.

ClickHouse stores usage events and metering data. While this data can be reprocessed from Kafka in many cases, regular ClickHouse backups ensure faster recovery without replaying the entire event stream.

## **6\. Monitoring and Alerting Setup**

Flexprice supports OpenTelemetry for distributed tracing and metrics collection. The key services to monitor are:

### **API Server Health**

The API server exposes a /health endpoint that returns the server status. Use this as your readiness and liveness probe in Kubernetes deployments.

### **Kafka Consumer Lag**

Monitor consumer group lag on the events and events\_lazy topics. High lag means events are being ingested faster than they are being processed, which affects billing accuracy and latency. The Kafka UI (available on port 8084 in development) provides a visual dashboard for lag monitoring.

### **Database Connections**

Track active connections and query latency for both PostgreSQL and ClickHouse. Connection pool exhaustion is one of the most common failure modes in high-throughput billing systems.

### **Temporal Workflows**

The Temporal UI (port 8088\) provides visibility into running, completed, and failed workflows. Monitor workflow failure rates and execution latency, especially for invoice generation and subscription lifecycle workflows.

### **Sentry Integration**

Set FLEXPRICE\_SENTRY\_ENABLED=true and provide a FLEXPRICE\_SENTRY\_DSN to capture application errors. This gives you stack traces, breadcrumbs, and error frequency tracking across all three services (API, consumer, worker).

## **7\. Scaling for High-Volume Metering**

Flexprice's architecture separates event ingestion from billing computation, which allows each layer to scale independently.

### **Event Ingestion (API Server)**

The API server accepts events via POST /v1/events and POST /v1/events/bulk and writes them to Kafka. It returns HTTP 202 immediately, so ingestion latency is bounded by the Kafka write and not by downstream processing. Scale the API server horizontally by adding replicas behind a load balancer.

### **Event Processing (Kafka Consumer)**

The consumer reads events from Kafka, processes them, and writes aggregated data to ClickHouse. Scale consumers by increasing the number of Kafka partitions on the events topic and adding consumer replicas. Kafka's consumer group protocol distributes partitions evenly across consumers.

### **Kafka Configuration**

For high-volume deployments, increase the partition count on the events topic. The repository's docker-compose.yml configures Kafka in KRaft mode (no ZooKeeper dependency) with a single broker for development. In production, run a multi-broker Kafka cluster with replication factor 3 for durability.

Key Kafka settings to tune for production:

* Increase num.partitions for the events topic to match your desired consumer parallelism  
* Set replication.factor to 3 for fault tolerance  
* Configure min.insync.replicas to 2 for write durability  
* Enable SASL authentication using FLEXPRICE\_KAFKA\_USE\_SASL=true

### **ClickHouse for Analytics**

ClickHouse handles the heavy lifting of usage aggregation. The migration files in migrations/clickhouse/ define the event tables:

* events table for processed events with expanded schema  
* raw\_events table for unprocessed event storage  
* feature\_usage table for aggregated feature-level usage

ClickHouse is designed for high-throughput inserts and fast analytical queries. For production, increase the ulimits for nofile (the docker-compose.yml sets this to 262144\) and allocate sufficient memory for merge operations.

### **PostgreSQL Read Replicas**

Use the FLEXPRICE\_POSTGRES\_READER\_HOST variable to point read-heavy queries (invoice lookups, customer searches, plan queries) to a read replica. This offloads the primary database and improves API response times under load.

### **Horizontal Scaling Summary**

| Component | How to Scale | Key Configuration |
| ----- | ----- | ----- |
| API Server | Add replicas behind load balancer | FLEXPRICE\_SERVER\_ADDRESS |
| Kafka Consumer | Add replicas, increase partitions | FLEXPRICE\_KAFKA\_CONSUMER\_GROUP, partition count |
| Temporal Worker | Add replicas | FLEXPRICE\_TEMPORAL\_ADDRESS |
| PostgreSQL | Read replicas, managed HA | FLEXPRICE\_POSTGRES\_READER\_HOST |
| ClickHouse | Sharding, increased memory/disk | FLEXPRICE\_CLICKHOUSE\_ADDRESS |
| Kafka | Multi-broker cluster, more partitions | FLEXPRICE\_KAFKA\_BROKERS |

Flexprice's open-source architecture means you have complete control over every component in the stack. You can run the entire platform on a single Docker Compose setup for small deployments, or distribute each service across a Kubernetes cluster for high-volume production workloads.

For architecture details on how the metering and billing pipeline works internally, see the [Usage-Based Billing Architecture Guide](https://github.com/flexprice/flexprice/wiki/Usage%E2%80%90Based-Billing-Architecture-Guide). For API endpoint documentation, check the API Reference.

Star us on [GitHub](https://github.com/flexprice/flexprice) and explore the full capabilities of the open source billing platform.

