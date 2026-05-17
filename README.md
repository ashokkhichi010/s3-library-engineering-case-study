# S3 Library Internal Documentation

Welcome to the internal engineering documentation for the S3 Library management system. 

This `/docs` directory serves as the single source of truth for understanding the system's architecture, security models, data workflows, and engineering decisions.

## 📚 Documentation Index

### 1. Architecture & Design
- [System Design Overview](./architecture/system-design.md) - High-level component interactions, technology stack, and macro-architecture.
- [Database Schema Design](./database/schema-design.md) - Core entities (Libraries, Floors, Seats, Users, Subscriptions) and their relational mapping in MongoDB.

### 2. Workflows & State Machines
- [Seat Booking Flow](./workflows/seat-booking-flow.md) - The lifecycle of a seat reservation from request to completion.
- [Subscription Lifecycle](./workflows/subscription-lifecycle.md) - Managing fixed and flexible subscription packages.

### 3. Security & Access Control
- [Authentication & RBAC](./security/auth-rbac.md) - JWT-based authentication flows and Role-Based Access Control matrix.

### 4. Infrastructure & Deployment
- [Infrastructure & Deployment](./deployment/infrastructure.md) - Containerization, CI/CD strategies, and environment configurations.

### 5. Engineering Retrospective
- [Project Retrospective](./lessons-learned/project-retrospective.md) - Real-world challenges, validation, and lessons learned from building the platform.
- [Technical Debt & Best Practices](./lessons-learned/technical-debt.md) - Prioritized improvement roadmap and identified technical debt.

---

## 🎯 Purpose of this Project

S3 Library is not just a standard CRUD application; it is a full-fledged SaaS platform built to solve real operational bottlenecks in library and co-study space management. 

It handles complex business logic including:
- Real-time seat availability tracking.
- Wallet-based micro-transactions and payment gateway integration.
- Multi-tenant architecture (Library Branches -> Floors -> Seats).
- Mobile-first user experience for members alongside a robust web-based administrative panel for staff.

**Intended Audience:** Backend Engineers, System Architects, and Technical Recruiters reviewing system design capabilities.
