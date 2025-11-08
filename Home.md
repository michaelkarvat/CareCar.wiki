CareCar — Embedded System for Preventing Child Left in Vehicle

CareCar is an embedded safety system based on an STM32 microcontroller, designed to continuously monitor the rear seat area and detect situations where a child is left unattended inside a vehicle.
The system utilizes USART communication for coordination between system modules, and leverages interrupt-driven event handling to ensure real-time responsiveness without blocking the main execution flow.
The core logic is structured as a modular state machine with an Event Manager, enabling rapid detection of hazardous conditions and triggering both local and external alerts when necessary.
The system prioritizes reliability, continuous operation, and safe behavior within dynamic and high-risk automotive environments.