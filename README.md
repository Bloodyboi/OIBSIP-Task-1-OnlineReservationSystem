# OIBSIP-Task-1-OnlineReservationSystem
#Online Reservation System (Java + MySQL)
📌 Overview

The Online Reservation System is a Java-based console application that allows users to book, view, and cancel train reservations. It uses MySQL as the backend database and JDBC for database connectivity.

🚀 Features

User Authentication – Connect using MySQL credentials.

Make Reservations – Enter passenger, train, journey, and seat class details.

View All Reservations – Display all stored bookings.

Cancel Reservations – Search and delete bookings by PNR number.

Database Auto-Setup – Automatically creates trains and reservations tables if not present.

🛠 Technologies Used

Java (JDK 8+)

JDBC

MySQL

MySQL Connector/J

📂 Database Schema

The program will automatically create:

trains Table
Column	Type	Key
train_number	VARCHAR(10)	PK
train_name	VARCHAR(100)	
reservations Table
Column	Type	Key
pnr_number	INT	PK
passenger_name	VARCHAR(100)	
train_number	VARCHAR(10)	
train_name	VARCHAR(100)	
class_type	VARCHAR(5)	
journey_date	DATE	
from_location	VARCHAR(100)	
to_location	VARCHAR(100)	
⚙️ Setup Instructions
1. Install MySQL

Ensure MySQL is installed and running on your system.
Create the database:

CREATE DATABASE reservation_system;

2. Download MySQL Connector/J

Download the JDBC driver from:
https://dev.mysql.com/downloads/connector/j/

3. Compile the Java Program

Windows:

javac -cp .;mysql-connector-j-8.x.x.jar OnlineReservationSystem.java


Mac/Linux:

javac -cp .:mysql-connector-j-8.x.x.jar OnlineReservationSystem.java

4. Run the Program

Windows:

java -cp .;mysql-connector-j-8.x.x.jar OnlineReservationSystem


Mac/Linux:

java -cp .:mysql-connector-j-8.x.x.jar OnlineReservationSystem

5. Enter MySQL Credentials

When prompted:

Enter Username: root
Enter Password: ****

📸 Sample Output
======= ONLINE RESERVATION SYSTEM =======
1. Make New Reservation
2. Cancel Reservation
3. View All Reservations
4. Exit
========================================
Enter your choice: 
