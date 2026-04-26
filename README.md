# 🚀 DocuStreamX Enterprise Platform

<div align="center">

# 📄 DocuStreamX Enterprise Platform

### Cloud-Native Distributed Document Transformation Platform

<p align="center">
  <b>Enterprise-grade, event-driven document processing platform built for high-volume, large-scale file transformation into optimized PDF using Spring Boot, AWS, Kafka, React, Kubernetes, and DevOps.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.x-brightgreen?style=for-the-badge&logo=springboot" />
  <img src="https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react" />
  <img src="https://img.shields.io/badge/Kafka-Event_Driven-black?style=for-the-badge&logo=apachekafka" />
  <img src="https://img.shields.io/badge/AWS-Cloud_Native-232F3E?style=for-the-badge&logo=amazonaws" />
  <img src="https://img.shields.io/badge/Kubernetes-Orchestrated-326CE5?style=for-the-badge&logo=kubernetes" />
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker" />
  <img src="https://img.shields.io/badge/Jenkins-CI/CD-D24939?style=for-the-badge&logo=jenkins" />
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/Paraselli/docustreamx-enterprise-platform?style=social" />
  <img src="https://img.shields.io/github/forks/Paraselli/docustreamx-enterprise-platform?style=social" />
  <img src="https://img.shields.io/github/watchers/Paraselli/docustreamx-enterprise-platform?style=social" />
</p>

</div>

---

# 🌍 Overview

**DocuStreamX Enterprise Platform** is a production-grade, cloud-native, distributed document transformation platform designed to process **large-scale files (100MB–2GB+)** and convert them into optimized PDF without crashing the application.

Built with **Spring Boot Microservices**, **AWS Cloud Services**, **Kafka Event Streaming**, **React 19**, **Redis**, **Docker**, **Kubernetes**, and **Jenkins CI/CD**, this platform demonstrates architect-level enterprise engineering with production-ready scalability, resilience, and observability.

This project is designed as a **flagship GitHub portfolio repository** to showcase:

* Enterprise Architecture
* Distributed Systems Design
* Cloud-Native Engineering
* Event-Driven Microservices
* Large File Safe Processing
* Production Observability
* DevOps & CI/CD Maturity

---

# ✨ Key Highlights

* 📂 Convert any supported input format into PDF
* ⚡ Asynchronous distributed processing
* 📦 Large file safe handling (100MB–2GB+)
* ☁️ Cloud-native AWS architecture
* 🔁 Event-driven Kafka pipeline
* 🧠 Smart workflow orchestration
* 🛡️ Secure JWT + OAuth2 + RBAC
* 📈 Observability with Prometheus, Grafana, CloudWatch
* 🐳 Fully containerized with Docker
* ☸️ Kubernetes-ready deployment
* 🚀 Enterprise CI/CD with Jenkins
* 📊 Admin analytics and SLA monitoring

---

# 🏗️ Enterprise Architecture

```text
React Frontend
      │
      ▼
API Gateway (Spring Cloud Gateway / AWS API Gateway)
      │
      ├── Auth Service
      ├── Document Ingestion Service
      ├── Admin Analytics Service
      │
      ▼
Amazon S3 (Raw Uploads)
      │
      ▼
Kafka Event Bus
      │
      ▼
Document Orchestrator Service
      │
      ├── Document Conversion Service
      ├── PDF Optimization Service
      ├── Notification Service
      └── Audit Tracking Service
      │
      ▼
Amazon S3 (Processed PDFs)
```

---

# 🧩 Microservices

| Service                       | Responsibility                                 |
| ----------------------------- | ---------------------------------------------- |
| API Gateway Service           | Routing, rate limiting, JWT validation         |
| Auth Service                  | Authentication, authorization, RBAC            |
| Document Ingestion Service    | Upload session, metadata, S3 presigned upload  |
| Document Orchestrator Service | Workflow orchestration, state machine, retries |
| Document Conversion Service   | File conversion engine                         |
| PDF Optimization Service      | Compression, watermark, metadata               |
| Notification Service          | SNS, email, WebSocket updates                  |
| Audit Tracking Service        | Lifecycle audit, compliance logs               |
| Admin Analytics Service       | Metrics, SLA, throughput dashboards            |

---

# ⚙️ Tech Stack

## Backend

* Java 21
* Spring Boot 3
* Spring Cloud
* Spring Security
* Spring Data JPA
* Spring Batch
* Spring WebFlux
* Resilience4j
* Apache Kafka
* Redis
* MySQL
* Flyway

## Frontend

* React 19
* TypeScript
* Redux Toolkit
* Tailwind CSS
* Material UI
* Recharts
* WebSocket

## Cloud / Infra

* AWS S3
* AWS API Gateway
* AWS Lambda
* AWS SNS
* AWS SQS
* AWS ECS
* AWS RDS
* AWS CloudWatch
* AWS Parameter Store
* AWS CloudFormation

## DevOps

* Docker
* Kubernetes
* Jenkins
* Helm
* GitHub Actions
* SonarQube
* NGINX

## Observability

* Prometheus
* Grafana
* ELK Stack
* OpenTelemetry
* Zipkin
* CloudWatch

---

# 🔄 End-to-End Workflow

1. User uploads file via React UI
2. Ingestion Service creates upload session
3. File uploaded directly to S3 using presigned URL
4. Upload completion event sent to Kafka
5. Orchestrator consumes event
6. File routed to correct conversion strategy
7. Conversion worker transforms file into PDF
8. PDF Optimization Service compresses and enhances output
9. Final PDF stored in S3
10. Notification Service alerts user
11. Audit events logged
12. Admin dashboard tracks metrics and SLA

---

# 🛡️ Security

* JWT Authentication
* OAuth2 Authorization
* Role-Based Access Control (RBAC)
* S3 Presigned Upload URLs
* API Rate Limiting
* Encrypted Secrets
* Audit Logging
* Request Validation
* Secure Headers

---

# 📊 Observability

* Distributed Tracing
* Correlation IDs
* Structured Logging
* Prometheus Metrics
* Grafana Dashboards
* CloudWatch Monitoring
* SLA Tracking
* Failure Analytics

---

# 📁 Project Structure

```bash
docustreamx-enterprise-platform/
├── backend/
│   ├── api-gateway-service/
│   ├── auth-service/
│   ├── document-ingestion-service/
│   ├── document-orchestrator-service/
│   ├── document-conversion-service/
│   ├── pdf-optimization-service/
│   ├── notification-service/
│   ├── audit-tracking-service/
│   ├── admin-analytics-service/
│   ├── common-lib/
│   └── pom.xml
│
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── docker/
├── k8s/
├── jenkins/
├── infra/
├── scripts/
├── docs/
└── README.md
```

---

# 🚀 Getting Started

## Prerequisites

* Java 21
* Maven 3.9+
* Node.js 20+
* Docker
* Kubernetes
* MySQL
* Redis
* Kafka
* AWS CLI

## Run Locally

```bash
git clone https://github.com/Paraselli/docustreamx-enterprise-platform.git
cd docustreamx-enterprise-platform
docker-compose up -d
mvn clean install
cd frontend
npm install
npm run dev
```

---

# 📈 Enterprise Features

* Multi-format document conversion
* Distributed async processing
* Large file streaming
* Kafka event orchestration
* Retry + DLQ
* Circuit breaker
* PDF optimization
* Real-time progress tracking
* Audit compliance
* SLA dashboards

---

# 🧠 Design Patterns Used

* API Gateway Pattern
* Saga Pattern
* Strategy Pattern
* Factory Pattern
* Circuit Breaker Pattern
* Retry Pattern
* Bulkhead Pattern
* Observer Pattern
* CQRS Pattern
* Hexagonal Architecture

---

# 📌 Why This Project Stands Out

This is not a CRUD demo.

This is a **production-inspired enterprise platform** designed to showcase:

* Senior / Lead engineering capability
* Distributed systems design
* Enterprise cloud architecture
* Event-driven workflows
* High-throughput backend engineering
* DevOps and production readiness

This repository is intentionally built as a **flagship architect-level portfolio project**.

---

# 👨‍💻 Author

<div align="left">

## Ram Paraselli

### Senior Java Full Stack Developer | Spring Boot | Microservices | AWS | React | Kafka

<br>

<a href="https://www.linkedin.com/in/ram-paraselli" target="_blank">
  <img src="https://img.shields.io/badge/LINKEDIN-PROFILE-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

<br><br>

<a href="https://github.com/Paraselli" target="_blank">
  <img src="https://img.shields.io/badge/GITHUB-PROFILE-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br><br>

<a href="mailto:ramjavadev18@gmail.com"><b>[ramjavadev18@gmail.com](mailto:ramjavadev18@gmail.com)</b></a>

</div>

---

# ⭐ Support

If this project helped you or inspired you:

* Star this repository
* Fork this project
* Share with your network
* Connect on LinkedIn

---

# 📜 License

This project is licensed under the MIT License.

---

<div align="center">

### ⭐ Built for Enterprise Scale | Designed for Architect-Level Engineering | Crafted for GitHub Portfolio Impact

</div>
