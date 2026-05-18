# Authentication & Role-Based Access Control (RBAC)

Security is paramount in the S3 Library system. It manages user data, financial transactions (wallet balances), and physical access tracking. The system employs a robust authentication and authorization architecture to ensure strict data boundaries.

## 🔐 Authentication Flow

The backend utilizes `Passport.js` with JSON Web Tokens (JWT) for stateless authentication.

1. **Login Negotiation:** Clients submit credentials (usually phone number and OTP, or email and password for staff).
2. **Token Generation:** Upon successful verification, the API issues a signed JWT containing minimal, non-sensitive payload data (typically User ID, Role, and assigned Library ID).
3. **Stateless Verification:** For subsequent requests, the client passes the JWT in the `Authorization: Bearer <token>` header. The `@nestjs/passport` global guard validates the token signature without requiring a database lookup for every request.

## 🛡 Role-Based Access Control (RBAC)

The system enforces authorization via strict role definitions. The primary roles are:

| Role | Scope | Key Capabilities |
| :--- | :--- | :--- |
| **SUPER_ADMIN** | Global System | Can create Library branches, manage global subscriptions, view aggregate analytics, and manage other Super Admins. |
| **LIBRARIAN** | Single Library | Can manage floors, seats, staff, local subscriptions, manual bookings, branches, and view branch-specific revenue. Cannot see data from other libraies. |
| **STUDENT** | Member Account | Can book seats, mark attendance, view own transaction history, load wallet balance, and update personal profile. Cannot perform administrative actions. |

### Implementation Mechanism

Authorization is handled via custom NestJS Guards and Decorators.

```typescript
// Conceptual Example of Route Protection
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles(UserRole.LIBRARIAN)
@Get('reports')
async getLibraryReports(@Req() req) {
  // Extract the library ID from the authenticated user context
  const libraryId = req.user.libraryId;
  return this.reportsService.generateForLibrary(libraryId);
}
```

By binding the `libraryId` directly into the user context upon login, we prevent IDOR (Insecure Direct Object Reference) vulnerabilities. Even if a Librarian attempts to query data using another branch's ID, the service layer strictly scopes queries using the `libraryId` from the authenticated token context.
