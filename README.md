# Hotel Reservation System (Java + PostgreSQL)

A fully functional **Hotel Reservation System** built using **Java (OOP)** and **PostgreSQL**, designed to search rooms, book reservations, cancel bookings, and manage hotel operations.  
This project demonstrates clean architecture, layered design (DAO pattern), and real-world database integration.

---

## 🚀 Features

### **1. Room Management**
- View all rooms
- Rooms categorized as:
  - Standard
  - Deluxe
  - Suite
- Live availability updates

### **2. Reservation Management**
- Search available rooms by type
- Make a reservation with:
  - Guest details  
  - Check-in & Check-out dates  
- Calculate total cost based on room price × number of nights
- Simulated payment system (with transaction ID)
- Cancel reservations
- View reservations by phone number
- Admin view of **all reservations**

### **3. Database Integration**
- PostgreSQL database used for:
  - Room data
  - Reservation records
  - Auto-increment reservation IDs
- JDBC-based DAO layer (`RoomDAO` & `ReservationDAO`)

### **4. Clean Java OOP Structure**
- Classes: `Room`, `Reservation`, `RoomType`, `HotelReservationSystem`
- DAO Pattern applied
- Separation of concerns
- Fully modular and extendable

---

## 🧱 Project Architecture

src/
└── com.hotel/
├── DBConnection.java
├── Room.java
├── RoomType.java
├── Reservation.java
├── RoomDAO.java
├── ReservationDAO.java
├── HotelReservationSystem.java
└── Main.java


---

## 🗄️ Database Setup (PostgreSQL)

### 1. Create Database
```sql
CREATE DATABASE hotel_system;

Create Tables
CREATE TABLE rooms (
    room_id INT PRIMARY KEY,
    room_type VARCHAR(20),
    price_per_night DECIMAL(10,2),
    is_available BOOLEAN
);
CREATE TABLE reservations (
    reservation_id SERIAL PRIMARY KEY,
    room_id INT REFERENCES rooms(room_id),
    guest_name VARCHAR(100),
    guest_phone VARCHAR(20),
    check_in DATE,
    check_out DATE,
    total_amount DECIMAL(10,2),
    cancelled BOOLEAN DEFAULT false
);

Insert Default Rooms
INSERT INTO rooms VALUES
(101, 'STANDARD', 1500.00, true),
(102, 'STANDARD', 1500.00, true),
(201, 'DELUXE', 2500.00, true),
(202, 'DELUXE', 2500.00, true),
(301, 'SUITE', 4000.00, true);

Configure Database Connection

Update your PostgreSQL credentials inside:

DBConnection.java

private static final String URL = "jdbc:postgresql://localhost:5432/hotel_system";
private static final String USER = "postgres";
private static final String PASSWORD = "your_password_here";

▶️ How to Run the Project
Prerequisites

Java 8+ installed

PostgreSQL installed

JDBC Driver: postgresql-42.x.x.jar added to project classpath

Eclipse / IntelliJ / VS Code (any Java IDE)

Steps

Clone the repository:

git clone https://github.com/your-username/hotel-reservation-system.git


Import into your IDE.

Add PostgreSQL JDBC driver to your project build path.

Set up the database using the SQL commands above.

Run:

Main.java


Use the console menu to:

Search rooms

Book a room

Cancel booking

View reservation history

🎮 Console Menu Preview
====== HOTEL RESERVATION SYSTEM ======
1. View all rooms
2. Search available rooms by type
3. Make a reservation
4. Cancel a reservation
5. View my reservations (by phone number)
6. View ALL reservations (admin)
0. Exit
======================================
 Future Enhancements


GUI with Java Swing / JavaFX


Online payment API (RazorPay / Stripe)


User authentication system


Admin dashboard with analytics


REST API using Spring Boot



🤝 Contributing
Contributions are welcome.
Feel free to fork the repo and submit pull requests.

📄 License
This project is released under the MIT License.

👤 Author
Poojitha 
Hotel Reservation System Project – Java + PostgreSQL


