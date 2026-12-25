# RFID Door Lock Prototype

This project is an Arduino-based door lock prototype developed and simulated using Autodesk Tinkercad. It demonstrates the basic working principles of an electronic access control system through simulated authentication, visual indicators, LCD feedback, and motor control.

The system uses an Arduino Uno as its main controller. Two push buttons represent successful and unsuccessful authentication outcomes. A 16×2 LCD displays the system status, while red and green LEDs provide visual feedback. The motor output is activated when successful authentication is simulated.

## Circuit Simulation

![RFID Door Lock Circuit](simulation/rfidcircuit.png)
![RFID Door Lock Simulation](simulation/rfidsemantic.png)

## Components

- Arduino Uno
- 16×2 LCD Display
- Push Buttons
- Red and Green LEDs
- DC Motor
- Resistors
- Breadboard
- Connecting Wires

## Working Principle

The system starts by displaying a message prompting the user to approach the reader card.

Two push buttons are used to simulate authentication results:

- **Successful authentication:** The LCD displays a confirmation message, the green LED turns on, and the motor output is activated briefly.
- **Unsuccessful authentication:** The red LED turns on to indicate an unsuccessful validation attempt.

After each operation, the display returns to its initial message.

## Technologies Used

- Arduino C/C++
- Arduino Uno
- LiquidCrystal Library
- Autodesk Tinkercad

## Simulation

The circuit was designed and tested using Autodesk Tinkercad. The simulation demonstrates the control logic and output responses of the prototype.

## Current Implementation

This version uses push buttons to simulate authentication outcomes. An actual RFID reader and RFID card integration have not yet been implemented.

## Future Improvements

- Integrate an RFID reader and RFID tags.
- Implement unique card identification.
- Add authorized-user management.
- Integrate a suitable electronic door-lock mechanism.
- Improve access logging and security.

## Project Status

Completed as a virtual circuit simulation using Autodesk Tinkercad.

## Author

Abinav Kumar

[LinkedIn](https://www.linkedin.com/in/abinav-kumar-k-6459b831a/)
