# Smart Classroom Automation System · Arduino & ESP32

An energy-saving smart classroom prototype: RFID door access, occupancy-based lighting, temperature-controlled fan, automatic blinds and an IR-controlled projection screen. Built step by step in C/C++ for Arduino, with an ESP32 version of the fan controller.

## Features

- **RFID access control:** only authorized cards unlock the door servo (MFRC522)
- **Automatic lighting:** the light turns on at first entry
- **Occupancy detection:** if the PIR sensor sees no motion for a set time, the room is treated as empty and the light turns off
- **Temperature control:** a DHT11 drives the fan (Arduino step 5; ESP32 version: on at 28 °C, off at 26 °C, with hysteresis)
- **Automatic blinds:** opens, half-opens or closes based on LDR light level, with hysteresis to stop flicker
- **Projection screen:** an IR remote raises or lowers the screen servo

## Hardware

Pins as used in `Final_Smart_Classroom_System.ino`:

| Component | Arduino pin |
|---|---|
| MFRC522 RFID (SPI) | SS 10, RST 9 |
| Door servo | 6 |
| PIR motion sensor | A2 |
| Light (LED / relay) | 7 |
| IR receiver | A5 |
| Projection screen servo | 3 |
| LDR | A0 |
| Blind servo | 5 |

**Temperature & fan:** `Step5_DHT_Fan.ino` reads the DHT11 on A4 and drives the fan through a driver on pins 7 / A1. `ESP32_Fan_Control.ino` uses DHT11 data → GPIO 4 and fan transistor → GPIO 2.

## Sketches

The system was built incrementally. Each step adds one subsystem:

| File | Adds |
|---|---|
| `Step1_RFID_Read.ino` | Reading RFID card UIDs |
| `Step2_RFID_DoorServo.ino` | Door servo unlocks for authorized cards |
| `Step3_RFID_Door_PIR_Light.ino` | PIR occupancy detection and light control |
| `Step4_IR_Projection_Screen.ino` | IR remote control of the projection screen |
| `Step5_DHT_Fan.ino` | Temperature-based fan control |
| `Step6_Full_System.ino` | All subsystems together |
| `Step7_Full_System_with_Blinds.ino` | Adds LDR-controlled blinds |
| `Final_Smart_Classroom_System.ino` | Final integrated version |
| `ESP32_Fan_Control.ino` | Stand-alone ESP32 temperature-controlled fan |

**Libraries:** `MFRC522`, `Servo`, `DHT`, `IRremote`, `SPI`

## Wiring notes

- Use an **external 5 V supply** when driving several servos and motors.
- Never drive a DC fan directly from an Arduino pin. Use a transistor or a relay module.
- If your LDR circuit reads inverted, flip the `LDR_BRIGHT_THRESHOLD` logic.
- If your relay module is active-low, swap `LIGHT_ON_LEVEL` / `LIGHT_OFF_LEVEL` and `FAN_ON_LEVEL` / `FAN_OFF_LEVEL`.
