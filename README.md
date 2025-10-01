# Problem Statement on Design Patterns & Smart Office Management System

## Overview
This repository contains two exercises that demonstrate the use of **Behavioural, Creational, and Structural Design Patterns** in Java.  
These exercises provide real-world examples to help understand how different design patterns work together to create scalable, reusable, and maintainable software.

---

## Exercise 1: Design Patterns in Stock Market Use Cases
This exercise consists of six use cases related to stocks to better understand **Behavioural, Creational, and Structural Design Patterns**.

### Behavioral Patterns  
Assignment of responsibilities between objects.

1. **Observer Pattern**:
   - Notifies customers (observers) when stock prices are updated.
   - Helps in dynamic communication between stock price publishers and subscribers.

2. **Iterator Pattern**:
   - Used to iterate over a collection of stock items.
   - Allows accessing elements without exposing the underlying representation.

### Creational Patterns  
Makes the system independent of how objects are created, composed, and represented.

1. **Singleton Pattern**:
   - Ensures only one instance of the `StockMarket` class exists.
   - Provides a global point of access.

2. **Factory Pattern**:
   - Allows creation of different types of stock objects by reusing existing components.
   - Improves scalability and flexibility in object creation.

### Structural Patterns  
Assemble objects and classes into larger structures to achieve multiple goals.

1. **Adapter Pattern**:
   - Converts stock prices from type `String` to `Double`.
   - Handles incompatible interfaces.

2. **Bridge Pattern**:
   - Separates abstraction and implementation to display stocks in different formats.
   - Improves flexibility in presentation layers.

---

## Exercise 2: Smart Office Management System
A console-based application to manage a smart office facility.  
The system handles conference room booking, occupancy detection, and automated control of air conditioning and lighting based on occupancy.

### Features
- **Office Configuration**:
  - Configure the number of conference rooms and their names.
  - Ensures a single configuration instance using the Singleton pattern.

- **Room Booking & Cancellation**:
  - Book and cancel conference room reservations.
  - Automatically release unoccupied rooms after 5 minutes.

- **Occupancy Detection**:
  - Detects room occupancy using sensors.
  - Notifies observers (lights and AC) to turn on/off based on occupancy.

- **Automated Control**:
  - Automatically controls lights and air conditioning based on occupancy.

---

## Design Patterns Used

1. **Singleton Pattern**:
   - Ensures only one instance of the office configuration exists.

2. **Observer Pattern**:
   - Manages the relationship between rooms and their sensors (occupancy sensor, light controller, air conditioning controller).
   - `Room` is the observable class, and controllers/sensors are observers.

3. **Command Pattern**:
   - Encapsulates booking, cancellation, and status update logic into commands.
   - Improves flexibility and maintainability.

---

## Class Descriptions

**Observer.java**  
- Defines the Observer interface with an update method.

**Sensor.java**  
- Implements the Observer interface for sensors.

**ControlSystem.java**  
- Implements the Observer interface for control systems like AC and lights.

**Room.java**  
- Represents a room with methods for booking, occupancy, and notifying observers.

**SmartOffice.java**  
- Singleton class that manages the configuration and operations of the office facility.

**Command.java**  
- Defines the Command interface with an execute method.

**ConfigureRoomsCommand.java**  
- Command to configure the number of rooms.

**SetRoomCapacityCommand.java**  
- Command to set the capacity of a specific room.

**BookRoomCommand.java**  
- Command to book a room.

**CancelBookingCommand.java**  
- Command to cancel a room booking.

**AddOccupantsCommand.java**  
- Command to add occupants to a room.

