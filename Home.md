This repository is designed to store the main files that manage the hardware control of the machine, which includes the following pieces of hardware:

- 28BYJ-48 Stepper Motors (for item lanes)
- NEMA-17 Stepper Motor (for the main dispensing platform)
- HX711 Weight Sensor (for item detection on the platform)
- LCD1602 Display

## Dependencies

- python3
- wiringPi
- motorKit
- MCP23017 module
- C++11
- pybind11

## Setup

1) Prepare a fresh installation of the Raspberry Pi OS and flash it to the desired SD card to occupy the Pi. Instructions to [flash the Raspberry Pi](https://www.raspberrypi.com/documentation/computers/getting-started.html) should be followed first before moving on.

2) 