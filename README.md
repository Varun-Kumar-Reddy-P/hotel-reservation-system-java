# 🏨 Hotel Reservation System (Java + JDBC)

##  Description

This is a console-based Hotel Reservation System built using Java and JDBC.
It performs CRUD operations on a MySQL database.

##  Features

* Reserve a Room
* View Reservations
* Get Room Number
* Update Reservation
* Delete Reservation

## 🛠 Technologies Used

* Java
* JDBC
* MySQL

## ⚙️ Setup Instructions

1. Install MySQL
2. Create database:

```sql
CREATE DATABASE hotel_db;
```

3. Create table:

```sql
CREATE TABLE reservations (
    reservation_id INT AUTO_INCREMENT PRIMARY KEY,
    guest_name VARCHAR(100),
    room_number INT,
    contact_number VARCHAR(15),
    reservation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

4. Update database credentials in code

5. Run the program:

```bash
javac HotelReservationSystem.java
java HotelReservationSystem
```

##  Output

Console-based menu-driven application.

##  Author

Pothula Varun Kumar Reddy
