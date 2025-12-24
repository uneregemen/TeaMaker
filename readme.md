# Smart Tea Maker Application

A Java Swing desktop application that simulates a professional tea-making machine through a robust state-driven architecture and MySQL integration.

## 🛠 Design Patterns & Architecture

This project implements various behavioral and structural design patterns to ensure high-quality software standards:

* **MVC Pattern:** Used as the primary architectural framework for clean separation of concerns.
* **State Pattern:** Manages transitions between EMPTY, IDLE, TEA, BOILING WATER, and DONE states.
* **Decorator Pattern:** Dynamically enhances basic status messages with health-related warnings when daily limits are reached.
* **Supporting Patterns:** Includes Observer, Strategy, and Composite patterns to manage data synchronization and GUI hierarchies.

## 🚀 Key Features

* **Automated Brewing Cycles:** Executes "Make Tea" and "Boil Water" functions with automated Java Timers for state transitions.
* **State-Sensitive GUI:** Features color-coded LED indicators (JPanels) and button locking mechanisms that react to the machine's current status.
* **Database Tracking:** Automatically logs the cup count and completion date for every cycle into a MySQL database.
* **Consumption Analytics:** Provides a monthly summary of total cups consumed and issues threshold-based notifications for daily limits.
* **Reset Functionality:** Clears current inputs and returns the system to the initial EMPTY state after a cycle is finished.

## 📊 System States

1. **EMPTY:** The starting state requiring water/tea input.
2. **IDLE:** Ready state after filling the machine.
3. **TEA / BOILING WATER:** Processing states where controls are disabled during brewing.
4. **DONE:** Cycle completion state that triggers database insertion and system alerts.

## 💻 Tech Stack

* **Language:** Java
* **GUI:** Java Swing (JFrame, JPanel, JButton)
* **Database:** MySQL
* **Patterns:** MVC, State, Decorator, Observer, Strategy, Composite