# Architecture & System Design

The S3 Library system is built using a modern, decoupled service-oriented architecture. It separates the core business logic (Backend), the administrative interface (Library Panel), the member interface (Student App), and public marketing (Website) into distinct, purpose-built components.

## 🏗 High-Level System Architecture

```mermaid
graph TD
    subgraph Clients
        App[Student Mobile App<br/>Flutter]
        Admin[Library Admin Panel<br/>React + Redux]
        Web[Public Website<br/>React]
    end

    subgraph API Gateway / LB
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

## 🛠 Technology Stack

### Backend
- **Framework:** NestJS (TypeScript)
- **Database:** MongoDB (via Mongoose ODM)
- **Authentication:** Passport.js with JWT strategies
- **Real-Time:** Socket.io for live seat occupancy updates
- **Payment Gateway:** Razorpay integration for wallet top-ups and subscriptions

### Frontend (Library Admin Panel)
- **Framework:** React.js (Create React App)
- **State Management:** Redux Toolkit & React Query
- **UI Component Library:** Material UI (MUI) v6
- **Data Visualization:** Chart.js & React Chartjs 2

### Mobile Application (Students)
- **Framework:** Flutter (Dart)
- **State Management:** Provider / Riverpod (Standard Architecture)
- **Services:** Firebase Cloud Messaging (FCM), Firebase Crashlytics
- **Features:** QR Code Scanning (Mobile Scanner), Location Services, Razorpay integration

### Public Website
- **Framework:** React.js
- **Animations:** Framer Motion
- **Localization:** i18next

## ⚙️ Core Design Principles

1. **Modular Monolith (Backend):** 
   The NestJS backend is structured as a modular monolith. Domains like `auth`, `libraries`, `floors`, `students`, and `wallet` are encapsulated in their own modules. This keeps the deployment simple while maintaining clear boundaries, making it easy to extract microservices in the future if scale demands it.

2. **Real-Time State Synchronization:**
   A core requirement of a seat booking system is preventing double-booking and showing accurate availability. We utilize Socket.io to push real-time state changes (e.g., Seat Status -> `OCCUPIED` or `AVAILABLE`) to the administrative panel and the mobile app concurrently.

3. **Multi-Tenancy Model:**
   The database architecture supports a multi-tenant model without physical data separation. The `Library` entity acts as the tenant root. Every subsequent entity (Floors, Seats, Subscriptions, Staff) holds a reference to its parent `Library`, and data access is scoped via role-based middleware.

4. **Event-Driven Workflows:**
   Internal backend actions (like successful payments or booking expirations) utilize `@nestjs/event-emitter`. This decouples business logic, allowing background tasks like sending push notifications or generating reports to execute asynchronously without blocking the main HTTP request thread.
