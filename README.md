# ✈️ Reservation Service

This repository contains a simple application that provides a ticket reservation service for flights and helicopters. The project can be extended further to support additional features and improvements.

---

## 📦 Project Structure

The project includes the following components:

### Domain Entities
- Plane descriptions (flight.reservation.plane.*)
- Airports (flight.reservation.Airport)
- Flights and schedules (flight.reservation.flight.*)
- Customers (flight.reservation.Customer)
- Passengers (flight.reservation.Passenger)

### Core Services
- Reservation handling (flight.reservation.order.*)
- Payment processing (flight.reservation.payment.*)

---

## 🚀 Current Functionality

The system currently supports:

- Creating flights between airports with a specific aircraft  
- Scheduling flights for a given date and time  
- Booking reservations for customers on scheduled flights  
- Processing payments (Credit Card or PayPal)  
- Finalizing and closing reservations  

There is currently no user interface for the service.

Instead, tests have been written for:

- Flight scheduling (unit level)
- Booking scenarios (acceptance level)

---

## 📖 Background

This prototype version of the reservation service provides the required functionality. However, the code quality needs improvement, and the current structure makes it difficult to maintain and extend.

---

## 🛠 Task – Refactoring

The goal of this exercise is to:

- Identify design flaws in the current implementation  
- Refactor the code using appropriate design patterns  
- Improve maintainability and extensibility  

You may:
- Add, modify, or move classes and interfaces  
- Introduce design patterns where appropriate  
- Improve the structure of the application  

After refactoring:
- Ensure that the build is not broken  
- Update tests if necessary  
- Provide a report explaining the refactoring and the design patterns used  

Javadoc and extensive error handling can be disregarded for this exercise.

---

## 🔄 Procedure

1. Create a fork of this repository.  
2. Refactor or extend the codebase.  
3. Ensure all tests pass after refactoring (optional but recommended).  
4. Document the changes and design patterns applied in a report.

---

## ⚙️ How to Build and Run

### Required Technologies

- Git  
- JDK (e.g., AdoptOpenJDK)  
- Apache Maven  

---

### Run from Source

Clone the repository:

git clone https://github.com/Sidx-sys/Reservation-System-Starter.git  
cd Reservation-System-Starter  

Since the project does not include a user interface, you can run the test suite to verify functionality:

./mvnw clean install  

---

## ✅ Build Verification

The project builds successfully using Maven, and the existing tests validate the current functionality.
