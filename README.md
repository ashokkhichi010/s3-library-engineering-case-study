<div align="center">
  <img src="assets/images/S3 Web_logo_blue.svg" alt="S3 Library Logo" width="200" style="margin-bottom: 15px;" />
  <p><strong>Engineering Case Study: A Multi-Tenant SaaS for Library & Co-Study Spaces</strong></p>
</div>

---

> **Note to Recruiters & Engineers:**
> This repository is a public architectural showcase and case study of the **S3 Library** project. Due to the proprietary nature of the business logic, the full source code remains private. This repository highlights the system design, database modeling, workflows, and engineering decisions made during development.

## 📖 What is S3 Library?

S3 Library is a vertically integrated SaaS platform built to solve operational bottlenecks in co-study spaces. It replaces pen-and-paper ledgers with a real-time, digital ecosystem. It comprises:
1. **A NestJS Backend:** Handling complex multi-tenant data, RBAC, and WebSockets.
2. **A React Admin Panel:** Providing library staff with live floor plans and reporting.
3. **A Flutter Mobile App:** Allowing students to book seats, manage digital wallets, and scan QR codes.

---

## 🎥 Product Walkthroughs & Video Demos

Discover how the S3 Library ecosystem functions in real-world environments:

### 🎬 Full Student Application Walkthrough
Click the video thumbnail below to watch a comprehensive walkthrough of the student mobile application, highlighting authentication, library discovery, dynamic seating, subscriptions, and wallet management:

[![Student App Walkthrough](https://img.youtube.com/vi/-MQKKtKjajc/0.jpg)](https://youtu.be/-MQKKtKjajc)

### ⚡ Feature Deep Dives (YouTube Shorts)
* [📶 **How to Check-in Using Wi-Fi**](https://www.youtube.com/shorts/unC3-ntZBRc) — Automated location verification using local network SSIDs for seamless presence tracking.
* [⏱️ **Wi-Fi Check & Auto-Break Tracking**](https://www.youtube.com/shorts/Z5eyteijUd0) — Background worker logic that detects when a student leaves the library network and initiates automatic break tracking.

---

## 📱 Student Mobile App Showcase

A cross-platform native experience for library members to manage bookings, payments, and entry/exit controls.

<table align="center">
  <tr>
    <td align="center"><strong>Onboarding & Discovery</strong></td>
    <td align="center"><strong>Interactive Booking</strong></td>
    <td align="center"><strong>Smart Subscriptions & Wallet</strong></td>
  </tr>
  <tr>
    <td valign="top" align="center">
      <img src="assets/images/student-app/sign_in_up.webp" width="180" alt="Sign In/Up" /><br/><br/>
      <img src="assets/images/student-app/search_libraries.webp" width="180" alt="Search Libraries" /><br/><br/>
      <img src="assets/images/student-app/libraries_list.webp" width="180" alt="Libraries List" />
    </td>
    <td valign="top" align="center">
      <img src="assets/images/student-app/seats_arrangement.webp" width="180" alt="Seat Arrangement" /><br/><br/>
      <img src="assets/images/student-app/home_page.webp" width="180" alt="Student Dashboard" /><br/><br/>
      <img src="assets/images/student-app/scan_qr_code.webp" width="180" alt="Scan QR Code" />
    </td>
    <td valign="top" align="center">
      <img src="assets/images/student-app/smart_subscriptions.webp" width="180" alt="Subscriptions" /><br/><br/>
      <img src="assets/images/student-app/wallet.webp" width="180" alt="Wallet Balance" /><br/><br/>
      <img src="assets/images/student-app/working_professionals.webp" width="180" alt="Pay As You Use" />
    </td>
  </tr>
</table>

---

## 💻 Library Admin Panel Showcase

The central administrative control hub for librarians and staff to configure floors, track live occupancy, manage users, and accept offline bookings.

<table align="center">
  <tr>
    <td width="50%" align="center"><strong>Interactive Dashboard Overview</strong></td>
    <td width="50%" align="center"><strong>Physical Seat & Layout Configuration</strong></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/images/library-panel/dashboard.webp" alt="Dashboard" width="100%" /></td>
    <td valign="top"><img src="assets/images/library-panel/seat_arrangement.webp" alt="Seat Arrangement" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><strong>Branch & Location Setup</strong></td>
    <td align="center"><strong>Floor Layout Listing</strong></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/images/library-panel/location_setup.webp" alt="Location Setup" width="100%" /></td>
    <td valign="top"><img src="assets/images/library-panel/floors_list.webp" alt="Floors List" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><strong>Staff & Student Management</strong></td>
    <td align="center"><strong>Promotional Offers & Subscribers</strong></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/images/library-panel/staff_management.webp" alt="Staff Management" width="100%" /></td>
    <td valign="top"><img src="assets/images/library-panel/offer_subscribers.webp" alt="Offer Subscribers" width="100%" /></td>
  </tr>
</table>

---

## 📚 Documentation & Architecture Index

I have documented the system extensively to demonstrate how the platform was built to scale and handle real-world edge cases.

### 1. Architecture & Design
- 📐 **[System Architecture Overview](./architecture/system-overview.md)** - High-level component interactions and macro-architecture.
- ⚙️ **[Detailed System Design](./architecture/system-design.md)** - Technology stack and core design principles.
- 🗄️ **[Database Schema Design](./database/schema-design.md)** - Core entities (Libraries, Floors, Seats, Users) and their relational mapping in MongoDB.

### 2. Workflows & State Machines
- 🔄 **[Seat Booking Flow](./workflows/seat-booking-flow.md)** - Deep dive into handling race conditions during seat booking.
- 📦 **[Subscription Lifecycle](./workflows/subscription-lifecycle.md)** - Managing recurring billing and webhook handling.

### 3. Security & Infrastructure
- 🔐 **[Authentication & RBAC](./security/auth-rbac.md)** - JWT-based authentication flows and strict IDOR prevention.
- 🚀 **[Infrastructure & Deployment](./deployment/infrastructure.md)** - Containerization, CI/CD strategies, and environment configurations.

### 4. Engineering Retrospective
- 💡 **[Lessons Learned](./lessons-learned.md)** - An honest look at the go-to-market challenges and what I learned about building B2B SaaS.
- 📖 **[Project Retrospective](./lessons-learned/project-retrospective.md)** - Real-world challenges, validation, and product history.
- ⚠️ **[Technical Debt & Best Practices](./lessons-learned/technical-debt.md)** - Prioritized improvement roadmap and identified technical debt.

---

## 🛠 Tech Stack Highlights

- **Backend:** NestJS, TypeScript, MongoDB (Mongoose), Socket.io, Passport.js (JWT)
- **Frontend:** React, Redux Toolkit, React Query, Material UI
- **Mobile:** Flutter, Provider, Firebase FCM, Razorpay SDK
- **Infrastructure:** Docker, NGINX, Firebase Hosting

---

### 👨‍💻 About the Developer

I built this system end-to-end—from designing the database schemas to publishing the mobile app. My goal was to push past simple CRUD applications and solve complex state synchronization and payment workflow challenges. Feel free to explore the documentation above!
