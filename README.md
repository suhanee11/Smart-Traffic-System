# Smart Traffic Control System (RFID-based)

An embedded system built on Arduino that classifies vehicles via RFID and
adjusts a traffic signal in real time, with live status shown on an LCD.

## How it works
- An RFID (RC522) reader scans a tag on each approaching vehicle.
- **Emergency vehicle tag** -> signal switches to **green** for priority clearance,
  with "Emergency Veh / Green Signal" shown on the LCD.
- **Stolen/theft vehicle tag** -> signal stays **red**, a buzzer alert fires, and
  "Theft Vehicle! / Alert!" is shown on the LCD.
- **Unregistered/unknown tag** -> "Unauthorized / Try Again" shown, no signal change.

## Hardware
- Arduino Uno/Nano
- MFRC522 RFID reader module
- 16x2 I2C LCD display
- Red, Yellow, Green LEDs
- Buzzer

## Pin Configuration
| Component | Pin |
|---|---|
| RFID SS (SDA) | D10 |
| RFID RST | D9 |
| Red LED | D3 |
| Yellow LED | D4 |
| Green LED | D5 |
| Buzzer | D6 |
| LCD (I2C) | SDA/SCL |

## Setup
1. Install **MFRC522** and **LiquidCrystal_I2C** libraries via Arduino IDE Library Manager.
2. Wire components per the pin configuration above.
3. Scan your RFID tags once to read their UIDs via Serial Monitor.
4. Update `emergencyUID` and `theftUID` byte arrays in the sketch with your actual tag UIDs.
5. Upload and test.

## Tech
Arduino (C++), SPI communication, RFID (RC522), I2C LCD display, real-time
event-driven signal control.