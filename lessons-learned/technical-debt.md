# Best Practices Analysis & Technical Debt Report

No real-world project is without technical debt. This document outlines the architectural trade-offs made during the development of S3 Library, identifies current system weaknesses, and provides a prioritized roadmap for bringing the codebase up to enterprise-grade standards.

## ⚠️ Identified Architectural & Codebase Issues

### 1. Database Consistency (Wallet Transactions)
- **Current State:** The Wallet deduction and Booking creation are executed sequentially. If the booking creation fails after the wallet is deducted, the system relies on manual intervention or application-level rollback logic to restore funds.
- **Risk:** High. Financial discrepancies.
- **Remedy:** Implement MongoDB multi-document ACID transactions via `mongoose.startSession()` to wrap the `deductFunds` and `createBooking` calls in an atomic block.

### 2. Missing Automated Testing Suite
- **Current State:** The project relies heavily on manual end-to-end testing. Unit tests for core services (like `SubscriptionsService`) and integration tests for the API endpoints are largely missing.
- **Risk:** High. Regression bugs during feature additions.
- **Remedy:** Implement a robust Jest test suite for the NestJS backend, focusing primarily on the critical paths: Auth, Payments, and Seat Booking logic.

### 3. Redundant State Management (Frontend)
- **Current State:** The Library Panel uses both Redux Toolkit and React Query. While they serve different purposes (Global State vs. Server State), there is overlap where server responses are being manually synced into Redux.
- **Risk:** Medium. Code bloat and potential state synchronization bugs.
- **Remedy:** Fully migrate server-state management to React Query and deprecate Redux except for purely localized UI state (like theme preferences or sidebar toggles).

### 4. Hardcoded Strings & Magic Numbers
- **Current State:** Various business rules (e.g., maximum booking duration, penalty fees, seat timeout limits) are hardcoded directly into the service layer.
- **Risk:** Low, but makes configuration rigid.
- **Remedy:** Abstract these into the `Setting` entity in the database or into the `.env` configuration, allowing Super Admins to adjust system parameters without a code deployment.

### 5. Rate Limiting Granularity
- **Current State:** Global rate limiting is applied via `@nestjs/throttler`.
- **Risk:** Low. 
- **Remedy:** Implement route-specific rate limiting (e.g., stricter limits on `/auth/login` and `/wallet/topup` compared to `/libraries/search`) to better protect against targeted abuse.

---

## 🗺 Prioritized Improvement Roadmap

### Phase 1: Core Stability (High Priority)
- [ ] Refactor payment and booking workflows to use MongoDB transactions.
- [ ] Write Jest Unit Tests for `WalletService` and `SeatBookingService`.
- [ ] Enforce stricter validation schemas (Zod/class-validator) on all DTOs.

### Phase 2: Performance Optimization (Medium Priority)
- [ ] Introduce a caching layer (Redis) for frequently accessed, slow-moving data (e.g., Library branch metadata, Floor layouts) to reduce MongoDB load.
- [ ] Optimize the Flutter app's startup time by deferring non-critical initializations (like maps API) until needed.

### Phase 3: Codebase Cleanup (Low Priority)
- [ ] Audit the React codebase to consolidate Redux/React Query.
- [ ] Implement a strict ESLint/Prettier configuration globally and run it across the monorepo.
- [ ] Migrate completely to absolute imports for better readability.
