# Self-Balancing Robot

An STM32F401-based embedded robotics project built using **bare-metal C** in Keil µVision. The project combines a custom-designed robot chassis with Bluetooth command reception, ultrasonic obstacle sensing, and light detection. The current firmware establishes the sensor and communication foundation for the robot.

## Project Design

The robot chassis was designed as a compact frame with dedicated sections for mounting and organizing the electronics. The 2D layout and 3D CAD view are presented side by side below.

<table>
  <tr>
    <td align="center" width="50%">
      <strong>2D Chassis Layout</strong><br/>
      <img src="assets/chassis-2d-layout.jpeg" alt="2D chassis layout" width="100%"/>
    </td>
    <td align="center" width="50%">
      <strong>3D CAD Model</strong><br/>
      <img src="assets/chassis-3d-model.jpeg" alt="3D CAD model of the robot chassis" width="100%"/>
    </td>
  </tr>
</table>

## Hardware Prototype

The video below demonstrates the assembled robot prototype and its physical hardware arrangement.

<p align="center">
  <a href="assets/robot-prototype.mp4">
    <img src="assets/chassis-3d-model.jpeg" alt="Open the robot prototype video" width="80%"/>
  </a>
  <br/>
  <em>Click the preview image to open the prototype video.</em>
</p>

[Open robot-prototype.mp4](assets/robot-prototype.mp4)

## Features implemented

- **Bluetooth communication (HC-05):** Receives single-character commands over USART2:
  - `F` — Forward
  - `B` — Backward
  - `L` — Left
  - `R` — Right
  - `S` — Stop
- **Obstacle sensing (HC-SR04):** Uses a non-blocking measurement state machine with trigger, echo-rise, and echo-fall stages. Echo time is converted to distance in centimetres. Invalid or timed-out readings are treated as an obstacle by the main loop.
- **Light sensing (LDR):** Reads the sensor through ADC1 on PA0 and switches two yellow LEDs according to a configurable threshold.
- **Register-level peripheral configuration:** Configures GPIO, USART2, ADC1, and TIM2 directly through STM32 peripheral registers.

## Hardware Components

| Component | Purpose | Firmware connection |
|---|---|---|
| STM32F401CCU6 | Main microcontroller | — |
| HC-05 Bluetooth module | Wireless command input | PA2 (USART2_TX), PA3 (USART2_RX) |
| HC-SR04 ultrasonic sensor | Obstacle distance measurement | PB0 (TRIG), PB1 (ECHO) |
| LDR sensor module | Ambient light detection | PA0 (ADC1 channel 0) |
| Yellow LEDs (2) | Light-condition indication | PB5, PB6 |
| Two-wheel robot platform | Mechanical base for the prototype | Motor-control integration pending |

> **Electrical safety:** The HC-SR04 ECHO pin commonly outputs 5 V. Check the exact module and MCU input specifications, and use a suitable voltage divider or level shifter before connecting ECHO to the STM32F401. Do not assume a 5 V signal is safe for the MCU.

## Pin Mapping

| STM32 pin | Configuration | Connected component |
|---|---|---|
| PA0 | ADC1 analog input | LDR analog output |
| PA2 | USART2_TX (AF7) | HC-05 RX |
| PA3 | USART2_RX (AF7) | HC-05 TX |
| PB0 | GPIO output | HC-SR04 TRIG |
| PB1 | GPIO input | HC-SR04 ECHO |
| PB5 | GPIO output | Yellow LED 1 |
| PB6 | GPIO output | Yellow LED 2 |

The HC-05 UART is configured for **9600 baud** assuming a 16 MHz USART2 peripheral clock. Confirm the actual clock configuration when changing the board clock setup.

## Firmware Overview

The main application is in `main_sbr.c`. Its loop repeatedly:

1. Processes any available Bluetooth commands.
2. Advances the HC-SR04 measurement state machine.
3. Checks whether the latest distance measurement is valid.
4. Marks the path as blocked when the distance is at or below 15 cm; an invalid reading is also treated as blocked.
5. Reads the LDR and updates both indicator LEDs using the same ADC sample.

The ultrasonic driver uses TIM2 as a microsecond time base and avoids waiting synchronously for the full echo cycle. Its status and timing variables can also be inspected while debugging in Keil.

## Software and Tools

- **Language:** Embedded C
- **IDE:** Keil µVision
- **Toolchain:** Arm Compiler 6 (as configured in the project)
- **Target:** STM32F401CCU6
- **Peripheral access:** STM32 CMSIS device header and direct register programming

## Build and Flash

1. Install Keil µVision and the STM32F4 device support pack.
2. Clone this repository:
   ```bash
   git clone https://github.com/MR7star/Self-Balancing-Robot.git
   cd Self-Balancing-Robot
   ```
3. Open `Self_Balanceing_Robot.uvprojx` in Keil µVision.
4. Ensure the STM32F401CCU6 device support and required CMSIS startup/system files are available in your Keil environment.
5. Build the project and resolve any device-pack or startup-file configuration issues shown by your local setup.
6. Connect the target board using a compatible programmer/debugger and flash the generated image.

## Repository Structure

```text
Self-Balancing-Robot/
├── assets/
│   ├── chassis-2d-layout.jpeg
│   ├── chassis-3d-model.jpeg
│   └── robot-prototype.mp4
├── Self_Balanceing_Robot.uvprojx
├── Self_Balanceing_Robot.uvoptx
├── main_sbr.c
├── hc05.c
├── hc05.h
├── hcsr04.c
├── hcsr04.h
├── ldr.c
├── ldr.h
└── README.md
```

## Current Development Status

The committed source currently implements the sensor and Bluetooth input modules described above. Although the project is intended to become a self-balancing robot, the checked-in application does not yet include an IMU/tilt-angle estimator, PID balancing controller, motor driver interface, or wheel-motor control routine. Those components are required before the robot can actively balance and drive.

## Potential Next Steps

- Integrate an IMU (for example, an MPU6050) and estimate the robot's tilt angle.
- Implement and tune a PID controller for balance.
- Add a motor-driver module and closed-loop wheel-motor control.
- Connect the received Bluetooth commands to a safe movement-control layer.
- Add a hardware fail-safe for sensor errors, communication loss, and excessive tilt.

---

**Note:** Pin assignments, clock assumptions, thresholds, and hardware compatibility should be verified against the specific board and modules before powering the complete circuit.
