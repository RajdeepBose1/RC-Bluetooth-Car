<div align="center">

# 🚗 RC Bluetooth Car

**A line-following robot with an advanced PID controller whose gains you tune live from your phone over Bluetooth, with no re-flashing between experiments.**

![Arduino](https://img.shields.io/badge/Arduino-ATmega328P-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Bluetooth](https://img.shields.io/badge/Bluetooth-Serial%20UART-0082FC?style=for-the-badge&logo=bluetooth&logoColor=white)
![PID](https://img.shields.io/badge/Control-PID-orange?style=for-the-badge)
![Sensors](https://img.shields.io/badge/Sensors-8%C3%97%20IR%20Reflectance-red?style=for-the-badge)

[Overview](#-overview) •
[How It Works](#-how-it-works) •
[Bluetooth Protocol](#-bluetooth-protocol) •
[Hardware](#-hardware) •
[Getting Started](#-getting-started) •
[Tuning](#-tuning-workflow) •
[Roadmap](#-roadmap)

</div>

<!--
  Add a photo or GIF of your car here, for example:
  ![RC Bluetooth Car](images/car.jpg)
-->

---

## 📖 Overview

Tuning a PID line follower normally means editing constants, re-uploading the sketch, testing, and repeating dozens of times. This project removes that loop.

The car reads an **8-channel infrared reflectance array**, computes the line position, and drives two motors with a **PID controller**. The three PID gains and the start/stop switch are **sent wirelessly over a Bluetooth serial link**, so you can adjust the behaviour while the car is running.

### ✨ Features

| | Feature | Details |
|---|---|---|
| 🎯 | **PID line following** | Proportional, integral and derivative terms over a 0 to 7000 position range |
| 📡 | **Live Bluetooth tuning** | Change `Kp`, `Ki`, `Kd` and their scale factors on the fly |
| ▶️ | **Remote start / stop** | One command starts or brakes the car |
| 🧭 | **Calibration at boot** | 400 calibration passes adapt to your surface and lighting |
| 🌀 | **Sharp-turn handler** | When three or more sensors see the line, the car pivots on the spot instead of relying on PID |
| 🔁 | **Reverse-capable motors** | Motor speed may go negative (down to -100) so tight curves are taken by counter-rotating the wheels |
| 🛡 | **Safe speed limits** | Cruise speed is capped at 150 PWM to protect the motors |

---

## 🧩 How It Works

### 1. System architecture

```mermaid
flowchart LR
    PHONE["Phone or PC<br/>Bluetooth serial terminal"]
    BT["Bluetooth module<br/>UART, 9600 baud"]
    subgraph MCU["Arduino ATmega328P"]
        RX["Command parser<br/>valuesread and processing"]
        CTRL["robot_control"]
        PID["PID controller"]
        SHARP["Sharp-turn handler"]
        MIX["speedcontrol<br/>motor mixer"]
    end
    QTR["8-channel IR array<br/>QTR-RC type"]
    DRV["Motor driver<br/>phase / enable mode"]
    MA["Motor A"]
    MB["Motor B"]

    PHONE <-->|"2-byte commands"| BT
    BT <--> RX
    RX -->|"Kp Ki Kd and on/off"| CTRL
    QTR -->|"8 reflectance values"| CTRL
    CTRL --> PID
    CTRL --> SHARP
    PID --> MIX
    SHARP --> MIX
    MIX -->|"phase and PWM"| DRV
    DRV --> MA
    DRV --> MB
```

### 2. Program lifecycle

```mermaid
stateDiagram-v2
    [*] --> Boot
    Boot --> Calibrate: 500 ms delay
    Calibrate --> Idle: 400 passes, LED on during calibration
    Idle --> Running: command 7 with value 1
    Running --> Idle: command 7 with value 0
    Idle --> Idle: gains updated over Bluetooth
    Running --> Running: gains updated over Bluetooth
```

| State | Behaviour |
|---|---|
| **Boot** | Opens serial at 9600 baud, configures the sensor array and motor pins, sets the driver mode pin HIGH |
| **Calibrate** | The onboard LED turns on and the sensors learn the black and white levels. **Sweep the sensor array across the line by hand** while the LED is lit |
| **Idle** | Motors are braked. The car waits for gains and a start command |
| **Running** | The control loop steers the car along the line while still listening for new gains |

### 3. Main loop

```mermaid
flowchart TD
    A(["loop"]) --> B{"Serial data<br/>available?"}
    B -- Yes --> C["valuesread<br/>collect command bytes"]
    C --> D["processing<br/>apply command"]
    B -- No --> E
    D --> E{"onoff equals 1?"}
    E -- Yes --> F["robot_control"]
    E -- No --> G["forward_brake 0, 0<br/>motors stopped"]
    F --> A
    G --> A
```

### 4. Sensor array and line position

Eight sensors are mounted in a row at the front of the car. `readLineBlack()` returns a weighted-average position of the line from **0 to 7000**, so a perfectly centred car reads **3500**.

```
       ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
       │ S0  │ S1  │ S2  │ S3  │ S4  │ S5  │ S6  │ S7  │
       │ D10 │ D11 │ D12 │ A0  │ A1  │ A2  │ A4  │ A5  │
       └─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘
position:  0   1000  2000  3000  4000  5000  6000  7000
                            ▲
                      target = 3500
```

A sensor counts as "on the line" when its calibrated reading is at least `threshold` (500 out of 1000). In the code, the **S0 side is treated as the car's right** when deciding which way to pivot.

### 5. Control strategy: PID versus sharp-turn handling

Every pass of `robot_control()` first counts how many sensors see the line.

```mermaid
flowchart TD
    A(["robot_control"]) --> B["readLineBlack<br/>position 0 to 7000"]
    B --> C["error = 3500 - position"]
    C --> D["Count sensors at or above<br/>threshold, and sum their indices"]
    D --> E{"3 or more sensors<br/>on the line?"}
    E -- No --> F["PID error"]
    E -- Yes --> G["Average index of<br/>active sensors"]
    G --> H{"Average compared<br/>with 3.5"}
    H -- "Lower" --> I["right_brake 100, 100<br/>pivot toward S0 side"]
    H -- "Higher" --> J["left_brake 100, 100<br/>pivot toward S7 side"]
    F --> K(["speedcontrol"])
```

| Situation | Handler | Why |
|---|---|---|
| 0 to 2 sensors on the line (normal driving) | **PID** | Smooth proportional steering |
| 3 or more sensors on the line (sharp curve, wide mark, junction) | **Pivot turn** | The weighted position becomes unreliable, so the car spins toward the side where the active sensors lie |

### 6. PID controller

```mermaid
flowchart LR
    A["readLineBlack<br/>0 to 7000"] --> B["error = 3500 - position"]
    B --> P["P term<br/>Kp / 10^multiP x error"]
    B --> D["D term<br/>Kd / 10^multiD x change in error"]
    B --> I["I term<br/>Ki / 10^multiI x error sum"]
    P --> S(("sum"))
    D --> S
    I --> S
    S --> O["motorspeed"]
    O --> MA["Motor A = base + motorspeed"]
    O --> MB["Motor B = base - motorspeed"]
    MA --> L["clamp to -100 .. 150"]
    MB --> L
    L --> M["speedcontrol"]
    M -.->|"car moves, sensors re-read"| A
```

```text
error        = 3500 - position
derivative   = error - lastError
motorspeed   = (Kp / 10^multiP)·error + (Ki / 10^multiI)·integral + (Kd / 10^multiD)·derivative
motorA       = basespeed + motorspeed      (limited to  -100 .. 150)
motorB       = basespeed - motorspeed      (limited to  -100 .. 150)
```

| Constant | Value | Meaning |
|---|---|---|
| `basespeeda`, `basespeedb` | 100 | Cruising PWM on straights |
| `maxspeeda`, `maxspeedb` | 150 | Upper PWM limit |
| `minspeeda`, `minspeedb` | -100 | Lower limit. A negative value spins that wheel backwards for tighter turns |
| `threshold` | 500 | Calibrated level (0 to 1000) at which a sensor counts as "on the line" |

> **Why the scale factors?** The Bluetooth protocol sends one byte per value, so gains can only be whole numbers from 0 to 255. Dividing by `10^multi` lets you reach small fractional gains such as 0.02 or 0.005.

### 7. Motor mixing

`speedcontrol()` converts the two signed motor speeds into driver signals.

```mermaid
flowchart TD
    A(["speedcontrol mota, motb"]) --> B{"Signs of<br/>mota and motb"}
    B -- "both zero or positive" --> C["forward_brake mota, motb"]
    B -- "mota negative" --> D["right_brake abs mota, motb<br/>motor A reverses"]
    B -- "motb negative" --> E["left_brake mota, abs motb<br/>motor B reverses"]
```

| Function | Phase pins | Result |
|---|---|---|
| `forward_brake(a, b)` | A phase LOW, B phase HIGH | Both motors forward (motors are mounted mirrored) |
| `right_brake(a, b)` | A phase HIGH, B phase HIGH | Motor A reverses, motor B forward: pivot |
| `left_brake(a, b)` | A phase LOW, B phase LOW | Motor A forward, motor B reverses: pivot the other way |

---

## 📡 Bluetooth Protocol

The car listens on the hardware serial port at **9600 baud**. Every command is exactly **two raw bytes**: a command **ID** followed by a **value** (0 to 255).

| ID | Command | Variable | Effect |
|---|---|---|---|
| `1` | Set Kp | `Kp` | Proportional gain numerator |
| `2` | Set Kp scale | `multiP` | Proportional divisor exponent |
| `3` | Set Ki | `Ki` | Integral gain numerator |
| `4` | Set Ki scale | `multiI` | Integral divisor exponent |
| `5` | Set Kd | `Kd` | Derivative gain numerator |
| `6` | Set Kd scale | `multiD` | Derivative divisor exponent |
| `7` | Start / stop | `onoff` | `1` runs the car, `0` stops it |

```text
effective gain = value / 10^scale

Example:  Kp = 20, multiP = 3   →   20 / 1000 = 0.020
```

**Example session** (byte pairs in hexadecimal)

| Send | Meaning |
|---|---|
| `01 14` | Kp = 20 |
| `02 03` | Kp divided by 10³, so the effective Kp is 0.020 |
| `05 28` | Kd = 40 |
| `06 01` | Kd divided by 10¹, so the effective Kd is 4.0 |
| `07 01` | Start the car |
| `07 00` | Stop the car |

```mermaid
sequenceDiagram
    autonumber
    participant U as Phone or PC
    participant B as Bluetooth module
    participant A as Arduino
    U->>B: ID 1, value 20
    B->>A: Two bytes over UART
    A->>A: Kp = 20
    U->>B: ID 2, value 3
    B->>A: Two bytes over UART
    A->>A: multiP = 3, effective Kp = 0.020
    U->>B: ID 7, value 1
    B->>A: Two bytes over UART
    A->>A: onoff = 1
    loop While running
        A->>A: read sensors, PID, drive motors
    end
    U->>B: ID 7, value 0
    B->>A: Two bytes over UART
    A->>A: onoff = 0, motors braked
```

> Gains start at **0** and the car starts **stopped**, so it will not move until you send gains and a start command.

---

## 🔧 Hardware

> This list is derived from the pin mapping and libraries used in the code. Update it with your exact parts.

| Component | Description |
|---|---|
| **Microcontroller** | ATmega328P based Arduino (Uno, Nano or similar) |
| **Line sensor** | 8-channel IR reflectance array, RC type, with an emitter control pin |
| **Motor driver** | Dual driver working in phase / enable mode, with a mode-select pin held HIGH |
| **Motors** | 2 × DC gear motors, differential drive |
| **Bluetooth** | Serial Bluetooth module (HC-05 / HC-06 style) running at 9600 baud |
| **Power** | Battery pack suited to your motors and driver |
| **Chassis** | Two drive wheels plus a caster or skid |

### Wiring

```mermaid
flowchart LR
    subgraph ARD["Arduino"]
        P10["D10"]
        P11["D11"]
        P12["D12"]
        PA0["A0"]
        PA1["A1"]
        PA2["A2"]
        PA4["A4"]
        PA5["A5"]
        P7["D7"]
        P8["D8"]
        P9["D9"]
        P6["D6 PWM"]
        P5["D5"]
        P3["D3 PWM"]
        TX["TX / RX"]
    end
    P10 --- S0["Sensor 0"]
    P11 --- S1["Sensor 1"]
    P12 --- S2["Sensor 2"]
    PA0 --- S3["Sensor 3"]
    PA1 --- S4["Sensor 4"]
    PA2 --- S5["Sensor 5"]
    PA4 --- S6["Sensor 6"]
    PA5 --- S7["Sensor 7"]
    P7 --> EM["Sensor emitter enable"]
    P8 --> MODE["Driver MODE"]
    P9 --> APH["Motor A phase"]
    P6 --> AEN["Motor A enable PWM"]
    P5 --> BPH["Motor B phase"]
    P3 --> BEN["Motor B enable PWM"]
    TX <--> BTM["Bluetooth module"]
```

### Pin map

| Function | Arduino pin |
|---|---|
| Sensor S0 to S2 | D10, D11, D12 |
| Sensor S3 to S5 | A0, A1, A2 |
| Sensor S6, S7 | A4, A5 |
| Sensor emitter enable | D7 |
| Driver mode select | D8 (held HIGH) |
| Motor A phase / enable (PWM) | D9 / D6 |
| Motor B phase / enable (PWM) | D5 / D3 |
| Bluetooth module | Hardware serial RX / TX (D0 / D1) |
| Status LED | Onboard LED |

> ⚠️ **Wiring tips**
> - The Bluetooth module shares the hardware serial port with USB. **Disconnect the module's TX/RX while uploading** a sketch.
> - Cross the lines: module **TX → Arduino RX**, module **RX → Arduino TX**.
> - Many Bluetooth modules use 3.3 V logic on RX, so use a voltage divider on that line.

---

## 🚀 Getting Started

### Repository layout

```text
RC-Bluetooth-Car/
├── README.md
└── advanced_pid_control_bluetooth_communication/
    └── advanced_pid_control_bluetooth_communication.ino
```

> The Arduino IDE needs a `.ino` file inside a folder with the same name. Rename your `.c` file to `.ino` before uploading it to the IDE.

### Install and upload

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Open **Sketch → Include Library → Manage Libraries**, search for **QTRSensors** by Pololu and install it.
3. Open the `.ino` file, select your board and port, and click **Upload**.
4. Reconnect the Bluetooth module once the upload has finished.

### Pair and connect

1. Power the car and pair your phone or PC with the Bluetooth module.
2. Open a Bluetooth serial terminal that can **send raw or hexadecimal bytes**.
3. Connect at **9600 baud**.

### First run

1. Power on and wait for the onboard LED to light up.
2. **Sweep the sensor array across the line (and the white surface) by hand** until the LED turns off. This calibrates the sensors.
3. Place the car on the line.
4. Send the gains (IDs 1 to 6), then send `07 01` to start.
5. Send `07 00` at any time to stop.

---

## 🎛 Tuning Workflow

```mermaid
flowchart TD
    A["Set Ki = 0 and Kd = 0"] --> B["Raise Kp until the car<br/>follows but starts to wobble"]
    B --> C["Lower Kp slightly"]
    C --> D["Raise Kd until the<br/>wobble disappears"]
    D --> E{"Drifts on long curves?"}
    E -- Yes --> F["Add a very small Ki"]
    E -- No --> G["Raise base speed<br/>and repeat"]
    F --> G
```

| Symptom | Likely cause | Fix |
|---|---|---|
| Car weaves left and right on straights | `Kp` too high or `Kd` too low | Lower `Kp` or raise `Kd` |
| Car reacts too slowly in curves | `Kp` too low | Raise `Kp` |
| Car leaves the line on sharp corners | Speed too high | Lower `basespeed` or raise `Kd` |
| Car does not move at all | Gains are still 0 or `onoff` is 0 | Send gains, then `07 01` |
| Motors never spin the right way | Phase wiring or mounting is mirrored | Swap the motor leads or adjust the phase logic |
| Erratic readings | Poor calibration or ambient light | Recalibrate on the real surface, adjust `threshold` |

---

## 🗺 Roadmap

- [ ] Accumulate the integral term across loop iterations (it is currently re-declared inside `PID()` on every pass)
- [ ] Apply a command only after both of its bytes have arrived
- [ ] Add a manual RC drive mode (forward, back, left, right) over Bluetooth
- [ ] Build a phone app with sliders for the PID values
- [ ] Save tuned gains to EEPROM so they survive a power cycle
- [ ] Send live telemetry (position, error, motor speeds) back to the phone

---

## 🙏 Acknowledgements

- Sensor handling uses the **QTRSensors** library by [Pololu](https://www.pololu.com/).

---

## 👤 Author

**Rajdeep Bose**
GitHub: [@RajdeepBose1](https://github.com/RajdeepBose1)

<div align="center">

⭐ If you found this project useful, consider giving the repository a star.

</div>
