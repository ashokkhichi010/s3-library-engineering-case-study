# Infrastructure & Deployment

The deployment strategy for S3 Library is designed to be cost-effective yet robust enough to handle the scale of multiple library branches connecting concurrently via WebSockets and HTTP polling.

## 🚀 Environment Overview

The system maintains three conceptual environments:
- **Local Development:** Running natively via Node/Nodemon, React Scripts, and Flutter CLI.
- **Staging/QA:** A mirrored environment of production used for final integration testing before releases.
- **Production:** The live environment hosting the active customer base.

## 📦 Containerization & Hosting

### Backend Service (NestJS)
- **Containerization:** The backend includes a `Dockerfile` for easy containerization.
- **Hosting Strategy:** The backend is designed to run in a container orchestration environment (like AWS ECS, Google Cloud Run, or a standalone VPS running Docker Compose).
- **Process Management:** In a raw VPS setup, PM2 is recommended for managing the Node process, ensuring automatic restarts on failure and utilizing multi-core processing via cluster mode.

### Frontend Applications
- **Library Admin Panel:** Built as a static SPA (Single Page Application). Deployed via CDN or static web hosting platforms (e.g., Firebase Hosting, AWS S3 + CloudFront, Vercel, or Netlify). The project includes Firebase configuration (`firebase.json`), indicating native support for Firebase Hosting.
- **Website:** Similar static deployment strategy as the Admin Panel. It includes a custom `post-build.js` step to optimize assets before deployment.

### Mobile Application
- **Student App (Flutter):** Compiled natively for Android (`.apk` / `.aab`) and iOS. 
- **Distribution:** Deployed via Google Play Store and Apple App Store. Test builds are distributed via Firebase App Distribution.

## 🗄️ Database Strategy
- **MongoDB:** The primary data store. Recommended to use MongoDB Atlas (managed database) for automated backups, scaling, and high availability.
- **Connection Management:** Handled natively by Mongoose in the NestJS application with connection pooling to optimize database round-trips.

## 🔒 Security Configuration
- **CORS:** Configured on the NestJS API to strictly allow traffic only from the registered origins (Admin Panel URL, Website URL) and mobile app identifiers.
- **Environment Variables:** All secrets (JWT Secret, Database URIs, Razorpay Keys, Firebase Admin SDK keys) are strictly managed via `.env` files and injected into the CI/CD pipeline. No secrets are committed to the repository.
- **Rate Limiting:** Implemented via `@nestjs/throttler` to protect critical endpoints (login, OTP generation) from brute-force attacks.

## ⚙️ Typical CI/CD Pipeline Flow

```mermaid
graph LR
    Code[Push to Main] --> Test[Run Unit Tests]
    Test --> Build[Build Artifacts]
    
    Build --> PushDocker[Push Backend Docker Image]
    Build --> BuildReact[Build React SPAs]
    Build --> BuildFlutter[Build Flutter Bundles]
    
    PushDocker --> DeployBackend[Deploy to Server]
    BuildReact --> DeployHosting[Deploy to Firebase/CDN]
    BuildFlutter --> Store[Release to App Stores]
```
