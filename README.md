# Bidirectional Visitor Counter (Arduino)

A simple Arduino-based bidirectional visitor counter simulated in **Tinkercad** that tracks people entering and exiting a room using two PIR motion sensors and displays the live count on a 16x2 LCD.

## Components Used
- Arduino Uno R3
- 2x PIR Motion Sensors (Entrance & Room)
- 16x2 LCD Display
- 10kΩ Potentiometer
- Piezo Buzzer
- 2x LEDs & Resistors
- Breadboard & Jumper Wires

## How It Works
- **Entry (`+1`):** Trigger **PIR1 (Entrance)** first, then **PIR2 (Room)**.
- **Exit (`-1`):** Trigger **PIR2 (Room)** first, then **PIR1 (Entrance)**.
- The 16x2 LCD shows the live direction status (`Entry started` / `Exit started`) and updates the total visitor count in real time.

## Files Included
- `visitor_counter.ino` — Arduino source code
- `circuit_diagram.png` — Tinkercad circuit diagram screenshot
- `README.md` — Project documentation
