# Subscription Lifecycle

S3 Library supports robust monetization through recurring subscriptions, handled primarily via Razorpay and internal cron jobs.

## 📦 Types of Subscriptions

1. **Fixed Subscriptions:** A dedicated seat is reserved exclusively for a student for the duration of the plan (e.g., Seat 12 for 1 month). The seat is marked as `UNAVAILABLE` or permanently `OCCUPIED` to others.
2. **Flexible Subscriptions:** The student pays a monthly fee to access the library, but seats are claimed on a first-come, first-served basis per session.

## 🔄 The Purchase & Renewal Flow

```mermaid
stateDiagram-v2
    [*] --> PendingPayment: User Selects Plan
    PendingPayment --> Active: Razorpay Webhook Success
    PendingPayment --> Failed: Payment Rejected
    
    Active --> ExpiringSoon: 3 Days Remaining
    ExpiringSoon --> Active: User Renews
    ExpiringSoon --> Expired: Time Elapsed
    
    Expired --> [*]: Revoke Access
```

## 🛠 Webhook Handling (Razorpay)

Because payments occur off-platform via the Razorpay UI, the backend relies heavily on Webhooks to guarantee consistency.

1. **Order Creation:** App requests a Razorpay Order ID from the API.
2. **Checkout:** App opens Razorpay overlay using the Order ID.
3. **Webhook Callback:** Razorpay sends a `payment.captured` event to the NestJS API.
4. **Validation:** API verifies the webhook signature using `crypto.createHmac` and the Razorpay Webhook Secret.
5. **Fulfillment:** API updates the `Subscription` document status to `ACTIVE`, adds a transaction record to the Wallet, and triggers a Firebase push notification to the user acknowledging the receipt.

## 🕰 Background Jobs

A critical component of the subscription architecture is the nightly CRON job.
- **Service:** `@nestjs/schedule`
- **Task:** `checkExpiringSubscriptions()`
- **Action:** Runs at 00:01 AM daily. Scans the database for subscriptions where `endDate < new Date()`. Updates their status to `EXPIRED`, frees any linked fixed seats, and triggers renewal reminder notifications.
