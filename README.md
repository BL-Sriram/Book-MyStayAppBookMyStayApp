# 🏨 BookMyStayApp

A **Java-based Hotel Room Booking System** built following clean architecture principles — implementing six use cases (UC1–UC6) across a multi-branch Git workflow.

[![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=java)](https://www.oracle.com/java/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Build](https://img.shields.io/badge/Build-Manual%20(javac)-lightgrey)]()
[![Author](https://img.shields.io/badge/Author-BL--Sriram-green)](https://github.com/BL-Sriram)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Project Structure](#-project-structure)
- [Use Cases](#-use-cases)
  - [UC1 – Room Inventory Management](#uc1--room-inventory-management)
  - [UC2 – Room Search & Availability](#uc2--room-search--availability)
  - [UC3 – Booking Request (First-Come-First-Served)](#uc3--booking-request-first-come-first-served)
  - [UC4 – Reservation Confirmation & Room Allocation](#uc4--reservation-confirmation--room-allocation)
  - [UC5 – Add-on Service Selection](#uc5--add-on-service-selection)
  - [UC6 – Booking History, Reporting, Cancellation & Audit Support](#uc6--booking-history-reporting-cancellation--audit-support)
- [Architecture](#-architecture)
- [Class Diagram](#-class-diagram)
- [Branch Strategy](#-branch-strategy)
- [Getting Started](#-getting-started)
- [Sample Output](#-sample-output)
- [Tech Stack](#-tech-stack)
- [Author](#-author)

---

## 📌 Overview

**BookMyStayApp** is a console-based hotel booking simulation system developed in plain Java (no frameworks). It models a real-world hotel reservation workflow — from adding room inventory to generating audit reports — using the following design principles:

- **Separation of Concerns** — Controller / Service / Model layers
- **Interface-driven design** — All services implement interfaces for loose coupling
- **FCFS Queue** — Booking requests are processed in order of arrival
- **Immutable IDs** — Auto-incremented reservation IDs (`RES1`, `RES2`, …)
- **Audit Trail** — All booking events are tracked with timestamps and status transitions

---

## 📁 Project Structure

```
BookMyStayApp/
└── BookMyStay/
    └── src/
        ├── com/bookmystay/
        │   └── BookMyStayApplication.java       # Entry point
        │
        ├── controller/
        │   ├── BookingController.java            # Handles booking requests
        │   ├── HistoryController.java            # Handles cancel & reports
        │   ├── InventoryController.java          # Manages room inventory
        │   └── ServiceController.java            # Manages add-on services
        │
        ├── dto/
        │   └── RoomSearchResponse.java           # Search result DTO
        │
        ├── exception/
        │   ├── NoAvailableRoomException.java     # Thrown when no rooms available
        │   └── RoomNotFoundException.java        # Thrown when room type not found
        │
        ├── model/
        │   ├── Reservation.java                  # Booking entity
        │   ├── RoomInventory.java                # Room type + count + price
        │   ├── RoomType.java                     # Enum: SINGLE, DOUBLE, SUITE
        │   └── Service.java                      # Add-on service entity
        │
        └── service/
            ├── AddOnService.java                 # Interface: add-on service ops
            ├── AddOnServiceImpl.java             # Implementation
            ├── BookingHistoryService.java        # Interface: history ops
            ├── BookingHistoryServiceImpl.java    # Implementation
            ├── BookingService.java               # Interface: booking ops
            ├── BookingServiceImpl.java           # FCFS queue-based implementation
            ├── InventoryService.java             # Interface: inventory ops
            ├── InventoryServiceImpl.java         # Implementation
            ├── RoomAllocator.java                # Unique room ID allocator (UUID-based)
            ├── SearchService.java                # Interface: search ops
            └── SearchServiceImpl.java            # Implementation
```

---

## ✅ Use Cases

### UC1 – Room Inventory Management

**Goal:** Allow hotel staff to register room types with count and price per night.

**Components:**
| Layer | Class |
|-------|-------|
| Model | `RoomType` (enum: SINGLE, DOUBLE, SUITE), `RoomInventory` |
| Service | `InventoryService` (interface), `InventoryServiceImpl` |
| Controller | `InventoryController` |

**Key Behaviour:**
- Supports multiple room types: `SINGLE`, `DOUBLE`, `SUITE`
- Each type has a configurable room count and price per night
- `InventoryServiceImpl` stores inventory in an in-memory map

**Example:**
```java
InventoryController controller = new InventoryController(new InventoryServiceImpl());
controller.addRoom(RoomType.SINGLE, 5, 1500.0);
controller.addRoom(RoomType.DOUBLE, 3, 2500.0);
```

---

### UC2 – Room Search & Availability

**Goal:** Allow guests to search for available rooms based on current inventory.

**Components:**
| Layer | Class |
|-------|-------|
| DTO | `RoomSearchResponse` |
| Service | `SearchService` (interface), `SearchServiceImpl` |

**Key Behaviour:**
- Returns only room types with count > 0
- Reads live data from `InventoryService`
- Returns a list of `RoomInventory` objects (type, count, price)

**Example:**
```java
SearchService search = new SearchServiceImpl(inventoryService);
List<RoomInventory> available = search.searchAvailableRooms();
```

---

### UC3 – Booking Request (First-Come-First-Served)

**Goal:** Accept booking requests and queue them for processing in arrival order.

**Components:**
| Layer | Class |
|-------|-------|
| Model | `Reservation` (auto-ID, timestamp, status) |
| Service | `BookingService` (interface), `BookingServiceImpl` |
| Controller | `BookingController` |

**Key Behaviour:**
- Reservations are queued using a `LinkedList<Reservation>` (FIFO)
- Each `Reservation` is assigned a unique ID (`RES1`, `RES2`, …)
- Status lifecycle: `PENDING` → `CONFIRMED` / `FAILED`
- Timestamp (`LocalDateTime`) is recorded at creation

**Example:**
```java
BookingController controller = new BookingController(bookingService);
controller.book(RoomType.SINGLE, 1);   // queued as RES1
controller.book(RoomType.DOUBLE, 2);  // queued as RES2
controller.process();                  // processes all pending in FCFS order
```

---

### UC4 – Reservation Confirmation & Room Allocation

**Goal:** Confirm bookings and allocate unique physical room IDs to each reservation.

**Components:**
| Layer | Class |
|-------|-------|
| Service | `RoomAllocator` |

**Key Behaviour:**
- `RoomAllocator` generates unique room IDs using `UUID` (e.g., `SINGLE-3a7f2`)
- Uses a `HashSet` to ensure no duplicate room ID is ever assigned
- Allocated IDs are stored inside the `Reservation.allocatedRoomIds` field

**Example:**
```java
RoomAllocator allocator = new RoomAllocator();
Set<String> roomIds = allocator.allocate(RoomType.DOUBLE, 2);
// e.g., ["DOUBLE-a3b1c", "DOUBLE-9f82e"]
```

---

### UC5 – Add-on Service Selection

**Goal:** Allow guests to attach optional services (breakfast, spa, etc.) to their reservations.

**Components:**
| Layer | Class |
|-------|-------|
| Model | `Service` (name, price) |
| Service | `AddOnService` (interface), `AddOnServiceImpl` |
| Controller | `ServiceController` |

**Key Behaviour:**
- Multiple services can be added per reservation
- `AddOnServiceImpl` stores services in a `Map<String, List<Service>>`
- `calculateTotalCost(reservationId)` sums all service prices for a reservation
- `getServices(reservationId)` lists all attached services

**Example:**
```java
ServiceController controller = new ServiceController(addOnService);
controller.addService("RES1", "Breakfast", 350.0);
controller.addService("RES1", "Spa Package", 1200.0);
controller.viewServices("RES1");
controller.getTotalCost("RES1");  // prints: Total Add-on Cost for RES1: ₹1550.0
```

---

### UC6 – Booking History, Reporting, Cancellation & Audit Support

**Goal:** Maintain a full booking history, support cancellations, and generate audit reports.

**Components:**
| Layer | Class |
|-------|-------|
| Service | `BookingHistoryService` (interface), `BookingHistoryServiceImpl` |
| Controller | `HistoryController` |

**Key Behaviour:**
- All confirmed reservations are persisted in an in-memory `List<Reservation>`
- `cancelReservation(id)` transitions status from `CONFIRMED` → `CANCELLED`
- `generateReport()` prints a formatted audit log of all reservations
- `getAllReservations()` returns full list for reporting or filtering

**Report Output Format:**
```
===== BOOKING REPORT =====
RES1 | SINGLE | Rooms: 1 | Status: CANCELLED | Time: 2025-06-19T10:05:12
RES2 | SINGLE | Rooms: 2 | Status: CONFIRMED | Time: 2025-06-19T10:05:12
```

**Example:**
```java
HistoryController controller = new HistoryController(historyService);
controller.cancel("RES1");
controller.report();
```

---

## 🏗️ Architecture

The application follows a **layered architecture** with clear separation between concerns:

```
┌─────────────────────────────────────────────┐
│               BookMyStayApplication          │  ← Entry Point (main)
└─────────────────────┬───────────────────────┘
                      │
        ┌─────────────▼─────────────┐
        │        Controllers         │  ← BookingController, HistoryController,
        │  (Orchestration Layer)     │     InventoryController, ServiceController
        └─────────────┬─────────────┘
                      │
        ┌─────────────▼─────────────┐
        │    Service Interfaces      │  ← BookingService, InventoryService,
        │    + Implementations       │     SearchService, AddOnService,
        │  (Business Logic Layer)    │     BookingHistoryService, RoomAllocator
        └─────────────┬─────────────┘
                      │
        ┌─────────────▼─────────────┐
        │          Models            │  ← Reservation, RoomInventory,
        │       (Domain Layer)       │     RoomType, Service
        └───────────────────────────┘
```

---

## 📊 Class Diagram

```
RoomType (enum)
  └─ SINGLE | DOUBLE | SUITE

RoomInventory
  ├─ roomType: RoomType
  ├─ count: int
  └─ price: double

Reservation
  ├─ reservationId: String  (auto: RES1, RES2, ...)
  ├─ roomType: RoomType
  ├─ roomsRequested: int
  ├─ allocatedRoomIds: Set<String>
  ├─ status: String         (PENDING → CONFIRMED / CANCELLED / FAILED)
  └─ createdAt: LocalDateTime

Service
  ├─ name: String
  └─ price: double

InventoryService ──── InventoryServiceImpl
SearchService    ──── SearchServiceImpl
BookingService   ──── BookingServiceImpl (Queue<Reservation>)
AddOnService     ──── AddOnServiceImpl   (Map<String, List<Service>>)
BookingHistoryService ── BookingHistoryServiceImpl (List<Reservation>)
RoomAllocator    ──── (Set<String> usedRoomIds, UUID-based)
```

---

## 🌿 Branch Strategy

This project uses a **feature-branch Git workflow**:

| Branch | Purpose |
|--------|---------|
| `main` | Production-ready, stable code |
| `dev` | Integration branch — all features merged here first |
| `feature/UC1-Room-Inventory-Management` | UC1 implementation |
| `feature/UC2-Room-Search-Availability` | UC2 implementation |
| `feature/UC3-Booking-Request-First-Come-First-Served` | UC3 implementation |
| `feature/UC4-Reservation-Confirmation-Room-Allocation` | UC4 implementation |
| `feature/UC5-Add-on-Service-Selection` | UC5 implementation |
| `feature/UC6-Booking-History-Reporting-with-cancellation-and-audit-support` | UC6 implementation |

**Merge Flow:**
```
feature/UC* ──► dev ──► main
```

---

## 🚀 Getting Started

### Prerequisites

- Java 17 or higher
- Any Java-compatible IDE (IntelliJ IDEA, Eclipse, VS Code)
- Git

### Clone the Repository

```bash
git clone https://github.com/BL-Sriram/Book-MyStayAppBookMyStayApp.git
cd Book-MyStayAppBookMyStayApp
git checkout dev
```

### Compile & Run (Manual)

```bash
cd BookMyStay/src
javac -d . com/bookmystay/BookMyStayApplication.java controller/*.java dto/*.java exception/*.java model/*.java service/*.java
java com.bookmystay.BookMyStayApplication
```

### Run with IntelliJ IDEA

1. Open IntelliJ IDEA → **File → Open** → Select the `BookMyStay` folder
2. Mark `BookMyStay/src` as **Sources Root**
3. Run `BookMyStayApplication.main()`

---

## 🖥️ Sample Output

```
Request added: RES1
Request added: RES2
BOOKED: RES1
BOOKED: RES2
Cancelled: RES1

===== BOOKING REPORT =====
RES1 | SINGLE | Rooms: 1 | Status: CANCELLED | Time: 2025-06-19T10:05:12.123
RES2 | SINGLE | Rooms: 2 | Status: CONFIRMED | Time: 2025-06-19T10:05:12.124
```

---

## 🛠️ Tech Stack

| Technology | Details |
|------------|---------|
| **Language** | Java 17+ |
| **Build** | Manual (`javac`) |
| **Design Pattern** | Layered Architecture, Interface Segregation, FCFS Queue |
| **Data Structures** | `Queue<Reservation>` (FCFS), `HashMap`, `HashSet`, `ArrayList` |
| **ID Generation** | `UUID` (room IDs), auto-increment counter (reservation IDs) |
| **Date/Time** | `java.time.LocalDateTime` |

---

## 👤 Author

**BL-Sriram**
- GitHub: [@BL-Sriram](https://github.com/BL-Sriram)
- Email: sriram.jeevakarunyam@bridgelabz.com

---

> 📌 *This project was developed as part of the BridgeLabz Java training program, implementing hotel booking use cases using core Java concepts.*