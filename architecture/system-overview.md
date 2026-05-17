# System Overview & Architecture

The S3 Library system was built as a modern, decoupled SaaS platform. This document outlines the high-level architecture that enables real-time synchronization across multiple library branches.

## 🏗 High-Level System Architecture

```mermaid
graph TD
    subgraph Clients
        App[Student Mobile App<br/>Flutter]
        Admin[Library Admin Panel<br/>React + Redux]
        Web[Public Website<br/>React]
    end

    subgraph API Gateway
        NGINX[Reverse Proxy / LB]
    end

    subgraph Backend Services
        API[NestJS Core API<br/>REST + WebSocket]
        Auth[Auth Module<br/>JWT]
        Wallet[Wallet & Payments<br/>Razorpay]
        SeatMgr[Seat & Booking Manager]
        Notif[Notification Service<br/>Firebase FCM]
    end

    subgraph Data Layer
        DB[(MongoDB)]
    end

    App -->|HTTPS / WSS| NGINX
    Admin -->|HTTPS / WSS| NGINX
    Web -->|HTTPS| NGINX

    NGINX --> API

    API <--> Auth
    API <--> Wallet
    API <--> SeatMgr
    API <--> Notif

    API <--> DB
```

## ⚙️ Core Engineering Principles

1. **Modular Monolith:** Built with NestJS, the backend isolates domains (auth, libraries, seats, wallet) into distinct modules, keeping the deployment simple while establishing microservice-ready boundaries.
2. **Real-Time Consistency:** WebSockets (Socket.io) push state changes instantly. When a student books a seat via the Flutter app, the React Admin Panel updates the visual floor plan immediately.
3. **Multi-Tenancy Model:** A single MongoDB instance securely segregates data. The `Library` entity acts as the tenant root, and data access is heavily scoped via role-based middleware.
4. **Asynchronous Event Processing:** Heavy tasks like end-of-day analytics generation and push notifications are decoupled using `@nestjs/event-emitter`, ensuring HTTP response times remain fast.
