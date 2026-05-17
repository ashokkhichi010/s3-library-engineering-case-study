# Seat Booking Workflow

The core transactional flow in the S3 Library system is the Seat Booking process. Because this system tracks physical assets (seats) that cannot be double-booked, the backend enforces strict validation and real-time synchronization.

## 🔀 Booking State Machine

A Seat can have the following statuses (`SeatStatus` enum):
- `AVAILABLE`: Ready to be booked.
- `OCCUPIED`: Currently in use (requires an active running booking).
- `UNAVAILABLE`: Marked as broken or reserved by admin.
- `BOOKED`: Reserved for a future time slot.

A Booking can have the following statuses (`BookingStatus` enum):
- `PENDING`: Created, awaiting payment or start time.
- `RUNNING`: Actively occupying a seat.
- `COMPLETED`: Time expired or manually checked out.
- `CANCELLED`: Aborted before or during the run.

## 📱 The Happy Path (Student App)

```mermaid
sequenceDiagram
    actor Student
    participant App as Mobile App
    participant API as NestJS API
    participant DB as MongoDB
    participant Socket as Socket.io
    participant Admin as Admin Panel

    Student->>App: Scans QR / Selects Seat
    App->>API: POST /bookings (Seat ID, Duration)
    
    API->>DB: Check SeatStatus == AVAILABLE
    alt Seat is Occupied
        API-->>App: 400 Bad Request (Seat Taken)
    else Seat is Available
        API->>DB: Deduct Wallet Balance
        API->>DB: Create Booking (Status: RUNNING)
        API->>DB: Update Seat (Status: OCCUPIED)
        
        API->>Socket: Emit 'seatOccupied' event
        Socket->>Admin: Update Floor Plan UI
        
        API-->>App: 201 Created (Booking Details)
        App-->>Student: Show Active Timer UI
    end
```

## ⚠️ Edge Cases & Concurrency Management

1. **Race Conditions:** Two users attempting to book the exact same seat at the same millisecond. 
   - *Mitigation:* The API uses MongoDB's atomic `findOneAndUpdate` with a query constraint `{ _id: seatId, status: 'AVAILABLE' }`. If the document is modified by request A, request B's query will fail to find an 'AVAILABLE' seat, preventing a double booking without needing complex external locking mechanisms.

2. **Insufficient Funds:** 
   - *Mitigation:* The wallet deduction and booking creation are wrapped in a database transaction (if replica sets are enabled) or handled via strict sequential checks with rollback logic if the subsequent write fails.

3. **Booking Expiration:**
   - *Mitigation:* A background cron job or delayed event via `@nestjs/schedule` checks for `RUNNING` bookings where the `endTime` has passed. It automatically updates the booking to `COMPLETED`, sets the seat back to `AVAILABLE`, and emits a Socket event to refresh the Admin UI.
