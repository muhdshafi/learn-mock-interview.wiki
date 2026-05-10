# Supply Chain EDI Processing Platform – Architecture Explanation

---

# High-Level Overview

I worked on a B2B Supply Chain Management platform in OpenText focused on EDI document processing and enterprise integration.

The platform enables trading partners and customer enterprises to exchange business documents such as:

- EDI 850 – Purchase Orders
- EDI 860 – Purchase Order Changes
- Invoices
- Shipment notices
- Email attachments
- ERP-specific business documents

The system is built using a microservices-based architecture running on Kubernetes and Spring Boot.

---

# Business Flow

The overall business flow is:

1. A document enters the platform from:
   - Trading partners
   - Customer systems
   - FTP/SFTP
   - APIs
   - Email attachments

2. The document is validated, transformed, enriched, and routed through multiple processing services.

3. Based on customer onboarding configuration, a dynamic processing pipeline is created.

4. The final transformed document is delivered to:
   - ERP systems
   - External APIs
   - Message queues
   - Partner systems

---

# Core Architectural Concept – “Itinerary-Based Processing”

One of the key architecture patterns we used was an **Itinerary-based orchestration model**.

Instead of hardcoding flows, every customer integration is configured as a dynamic pipeline called an **Itinerary**.

An itinerary defines:

- Which microservices should execute
- Execution order
- Transformation rules
- Validation steps
- ERP adapter selection
- Routing behavior

This gave us:

- High configurability
- Faster onboarding
- Minimal code changes per customer
- Better tenant isolation

---

## Example Flow – Customer A

```text
Email Intake
   ↓
EDI Validation Service
   ↓
Transformation Service
   ↓
SAP Adapter
   ↓
Outbound Delivery Service
```

## Example Flow – Customer B

```text
API Intake
   ↓
Mapping Service
   ↓
Oracle ERP Adapter
   ↓
Acknowledgement Service
```

So the pipeline is dynamically assembled based on business requirements.

---

# Microservices Architecture

The platform consists of many independent microservices.

---

# Types of Services

## 1. Core Platform Services

These are standard Spring Boot microservices:

- Routing service
- Validation service
- Transformation service
- Monitoring service
- Notification service
- Configuration service
- Audit/logging service

### Responsibilities

- Stateless processing
- REST APIs
- Event handling
- Metadata management

---

## 2. ERP Adapter Services

We also had ERP-specific adapter services for systems like:

- SAP
- Oracle ERP
- Legacy enterprise systems

These adapters handled:

- EDI document interpretation
- ERP-specific mappings
- Business validations
- Protocol conversions

### Examples

- 850 Purchase Orders
- 860 PO Change Requests
- Invoice documents

---

# FaaS-Inspired Adapter Architecture

One of the most interesting parts of the system was the adapter framework architecture.

Instead of creating one large monolithic adapter containing all ERP logic and all EDI document types, we designed a **Function-as-a-Service inspired execution model**.

---

# How It Works

We maintained:

- A common base Docker image
- Shared runtime framework
- Standard execution engine

When deployed on Kubernetes:

1. A container spins up using the common image.
2. The required business logic is dynamically injected at runtime.
3. The container executes only the required function/module.

So the container runtime remains common, but business logic is modular and dynamically loaded.

---

# Why This Design Was Important

This architecture solved several enterprise-scale problems.

---

## 1. Faster Development

Teams only developed isolated business functions instead of full applications.

### Examples

- SAP 850 logic
- Oracle invoice mapping
- Validation rules

This significantly reduced boilerplate work.

---

## 2. Centralized Maintenance

Because all adapters shared:

- Common runtime
- Logging
- Monitoring
- Security
- Deployment model

Platform-level upgrades became easier.

### Examples

- Security fixes applied once
- Shared observability improvements
- Unified deployment strategy

---

## 3. Better Scalability

Instead of one massive adapter service handling all EDI types and ERP integrations:

We scaled:

- SAP adapters independently
- Oracle adapters independently
- Specific document processors independently

This reduced resource contention.

---

## 4. Fault Isolation

If one adapter failed:

- Other pipelines continued processing
- Failure impact was localized
- Retry mechanisms were easier

---

## 5. Multi-Tenant Flexibility

Every customer could have:

- Different workflows
- Different mappings
- Different ERP systems
- Different routing rules

without affecting other customers.

---

# Deployment Architecture

The platform was containerized using Docker and orchestrated using Kubernetes.

### Typical deployment characteristics:

- Stateless microservices
- Horizontal scaling
- Auto-healing
- Rolling deployments
- Independent service deployment
- Namespace isolation for environments

---

# Observability and Reliability

The platform also included enterprise-grade operational capabilities:

- Centralized logging
- Distributed tracing
- Audit tracking for EDI lifecycle
- Retry/reprocessing mechanisms
- Dead-letter handling
- Monitoring dashboards
- Health checks

Since EDI is business-critical, traceability was extremely important.

We maintained:

- End-to-end document tracking
- Processing status visibility
- Failure diagnostics
- Partner-level audit history

---