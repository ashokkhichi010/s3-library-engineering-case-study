# Database Schema Design

The system relies on MongoDB (NoSQL) for high-speed read/write operations, heavily utilizing Mongoose for schema enforcement. The architecture heavily favors referencing (`ObjectId`) over embedding to prevent massive document limits, as entities like `Bookings` grow infinitely over time.

## 🗄️ Core Entity Relationships

```mermaid
erDiagram
    LIBRARY ||--o{ FLOOR : contains
    LIBRARY ||--o{ USER : "has staff"
    FLOOR ||--o{ SEAT : holds
    USER ||--o{ BOOKING : makes
    SEAT ||--o{ BOOKING : "is assigned to"
    USER ||--o{ SUBSCRIPTION : buys
    USER ||--|{ WALLET : owns

    LIBRARY {
        ObjectId _id
        string name
        string slug
        boolean isActive
    }
    
    FLOOR {
        ObjectId _id
        ObjectId libraryId
        string name
        int capacity
    }
    
    SEAT {
        ObjectId _id
        ObjectId floorId
        ObjectId libraryId
        string seatNumber
        enum status "AVAILABLE, OCCUPIED"
        enum type "INDIVIDUAL, PREMIUM"
    }

    USER {
        ObjectId _id
        string name
        string phone
        enum role "STUDENT, LIBRARIAN"
        ObjectId libraryId
    }

    BOOKING {
        ObjectId _id
        ObjectId userId
        ObjectId seatId
        ObjectId libraryId
        Date startTime
        Date endTime
        enum status "RUNNING, COMPLETED"
    }
```

## 🏗 Design Decisions

1. **Denormalization for Tenancy:** Notice that `SEAT` and `BOOKING` both contain a `libraryId`, even though they could theoretically derive it via the `floorId` or `seatId`. This denormalization is intentional. It allows us to index `libraryId` directly on the `Booking` collection, making analytical queries (e.g., "Total revenue for Library X this month") O(1) index scans instead of complex aggregation pipelines with `$lookup`.

2. **Soft Deletes:** Key entities (`Library`, `User`, `Seat`) implement a soft-delete pattern using `isDeleted: boolean` and `deletedAt: Date`. This ensures historical bookings and reports do not break if a library owner decides to remove a seat or ban a student.

3. **Virtuals:** Mongoose virtuals are used to compute transient state, such as formatting the user's full name from first/last, or determining if a subscription is currently active without persisting that derived boolean to disk.
