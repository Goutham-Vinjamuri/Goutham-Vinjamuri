<div align="center">

# ⚡ VINJAMURI GOUTHAM

### Embedded Systems & Firmware Engineer

<a href="https://github.com/Goutham-Vinjamuri">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&duration=2600&pause=900&color=FF6B35&center=true&vCenter=true&multiline=true&repeat=true&width=900&height=110&lines=%3E+booting+firmware...+OK;%3E+PID+loop+locked+%7C+ISR+armed;%3E+3rd+Year+B.Tech+ECE+%E2%80%94+Control+Systems+%26+Robotics" alt="Typing SVG" />
</a>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:FF6B35,50:00B4D8,100:FF6B35&height=3&section=header" width="100%" />

<br/>

<p>
  <a href="https://www.linkedin.com/in/goutham-vinjamuri-902787326/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Goutham-Vinjamuri">
    <img src="https://img.shields.io/badge/STATUS-Open_for_Embedded_Internships-FF6B35?style=for-the-badge&logo=espressif&logoColor=0A0E17" alt="Open for Embedded Internships" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=Goutham-Vinjamuri&label=TELEMETRY+PINGS&color=00B4D8&style=for-the-badge" alt="Profile Views" />
</p>

</div>

---

## `0x01 // ABOUT_ME`

I'm a 3rd Year B.Tech ECE student focused on **embedded firmware, real-time control systems, and robotics** — I enjoy working close to the silicon: register-level debugging, deterministic control loops, and getting sensors and microcontrollers communicating reliably.

- 🔧 Building physical hardware prototypes — from self-balancing robotics to interrupt-driven safety systems
- 🧠 Strong foundation in **closed-loop PID control**, **IMU sensor fusion**, and **serial protocols (UART / I2C)**
- 🐧 Comfortable across the engineering stack — firmware in **Embedded C/C++** & **Arduino**, control modeling in **MATLAB/Simulink**, and **Linux** CLI toolchains
- 📡 Currently seeking **Embedded Systems & Firmware Engineering Internships**

> I debug at the register level, not just the console.

---

## `0x02 // SKILL_REGISTERS`

> Core competencies, grouped by domain.

**Firmware & Languages**

![Embedded C](https://img.shields.io/badge/Embedded_C-0A0E17?style=for-the-badge&logo=c&logoColor=FF6B35)
![C++](https://img.shields.io/badge/C++-0A0E17?style=for-the-badge&logo=cplusplus&logoColor=FF6B35)
![Arduino Programming](https://img.shields.io/badge/Arduino_Programming-0A0E17?style=for-the-badge&logo=arduino&logoColor=FF6B35)

**Control & Signal**

![PID Control](https://img.shields.io/badge/PID_Control-0A0E17?style=for-the-badge&logo=probot&logoColor=00B4D8)
![Sensor Fusion](https://img.shields.io/badge/IMU_Sensor_Fusion-0A0E17?style=for-the-badge&logo=apachespark&logoColor=00B4D8)
![MATLAB/Simulink](https://img.shields.io/badge/MATLAB_%2F_Simulink-0A0E17?style=for-the-badge&logo=mathworks&logoColor=00B4D8)

**Protocols & Hardware**

![UART](https://img.shields.io/badge/UART_Serial-0A0E17?style=for-the-badge&logo=raspberrypi&logoColor=FF6B35)
![I2C](https://img.shields.io/badge/I2C_Bus-0A0E17?style=for-the-badge&logo=arduino&logoColor=FF6B35)
![PWM/ADC](https://img.shields.io/badge/PWM_%2F_Interrupts-0A0E17?style=for-the-badge&logo=lightning&logoColor=FF6B35)

**Platform & Tooling**

![ESP32 & Arduino](https://img.shields.io/badge/ESP32_%26_Arduino-0A0E17?style=for-the-badge&logo=espressif&logoColor=00B4D8)
![Linux](https://img.shields.io/badge/Linux-0A0E17?style=for-the-badge&logo=linux&logoColor=00B4D8)
![Git](https://img.shields.io/badge/Git_%26_GitHub-0A0E17?style=for-the-badge&logo=git&logoColor=00B4D8)

### Technical Capability Matrix

| Domain | Technologies & Tools | Practical Application |
| :--- | :--- | :--- |
| 🔥 **Firmware & Languages** | `Embedded C` `C++` `Arduino Programming` | Memory-aware firmware, Interrupt Service Routines (ISRs), register-level debugging, deterministic loops |
| ⚡ **MCUs & Hardware** | `Arduino` `ESP32` `MPU6050` | Dual-core task execution, hardware PWM motor control, ultrasonic & IMU interfacing |
| 📡 **Comm Protocols** | `UART` `I2C` | AT-command serial interfacing (GSM/GPS modules) and high-speed IMU register polling |
| 🧮 **Simulation & Modeling** | `MATLAB` `Simulink` | Control loop stability analysis, PID gain tuning, and signal conditioning models |
| 🐧 **OS & Dev Env** | `Linux` `Git` `VS Code` | Linux CLI workflows, build systems, version control, and hardware bring-up |

---

## `0x03 // HARDWARE_BUILDS`

> Click a project to expand its hardware block diagram, BOM, and firmware stack.

<details open>
<summary><b>🤖 [PROJECT 01] BalanceX — Two-Wheel Self-Balancing Hospital Robot</b></summary>
<br/>

Autonomous, closed-loop PID-stabilized two-wheeled robotic platform built for indoor hospital assistance and contactless medicine delivery.

```text
+-------------------+    I2C     +-------------------+    PWM     +-------------------+
|  MPU6050 6-Axis   | ---------> |   ESP32 Dual-Core | ---------> |   Motor Driver    |
|  IMU (Accel/Gyro) |            |   PID Controller  |            |  & Dual DC Motors |
+-------------------+            +-------------------+            +-------------------+
                                       ^       |
                        Ultrasonic     |       |  I2C / Wi-Fi
                        Obstacle Data  |       v
                                 +-------------------+
                                 |  OLED Display &   |
                                 | Mobile Telemetry  |
                                 +-------------------+
```

- **Control Engineering:** Real-time PID feedback loop computing tilt angle and angular velocity to maintain upright stability under dynamic payloads.
- **Hardware Stack:** ESP32, MPU6050 6-Axis IMU, Dual DC Gear Motors, Motor Driver, Ultrasonic Obstacle Sensor, OLED Display, Aluminium Chassis.
- **Core Skills:** `Embedded C++` `I2C` `PID Control` `PWM Motor Control` `MATLAB/Simulink`
- **Repo:** [View Source & Docs →](https://github.com/Goutham-Vinjamuri/BalanceX-Two-Wheel-Self-Balancing-robot)

</details>

<details>
<summary><b>🚨 [PROJECT 02] Emergency Alert System for Women</b></summary>
<br/>

Compact, low-latency wearable safety device engineered for instant SOS alerts and live GPS location transmission during emergencies.

```text
+-------------------+    ISR     +-------------------+    UART    +-------------------+
|  Hardware Panic   | ---------> |      Arduino      | ---------> |    GSM Module     |
|  Trigger Button   |            |  Microcontroller  |            |  (SMS SOS Alert)  |
+-------------------+            +-------------------+            +-------------------+
                                       ^       |
                        UART NMEA      |       |  GPIO
                        Coordinates    |       v
                                 +-------------------+
                                 |   GPS Receiver &  |
                                 |   Buzzer Alert    |
                                 +-------------------+
```

- **Embedded Architecture:** Hardware-interrupt-driven panic button ensuring immediate response with zero polling delay.
- **Hardware Stack:** Arduino Microcontroller, GSM Module, GPS Receiver, Tactile Panic Switch, Audio/Visual Indicators.
- **Core Skills:** `Arduino Programming` `Embedded C/C++` `UART` `AT Commands` `Hardware Interrupts`
- **Repo:** [View Source & Docs →](https://github.com/Goutham-Vinjamuri/Alert-System-For-Women)

</details>

---

## `0x04 // LIVE_TELEMETRY`

<div align="center">

<img height="165em" src="https://github-readme-stats.vercel.app/api?username=Goutham-Vinjamuri&show_icons=true&bg_color=0A0E17&border_color=FF6B35&title_color=FF6B35&icon_color=00B4D8&text_color=C9D1D9" alt="GitHub Stats" />
<img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Goutham-Vinjamuri&layout=compact&bg_color=0A0E17&border_color=00B4D8&title_color=00B4D8&text_color=C9D1D9" alt="Top Languages" />

<br/><br/>

<img src="https://streak-stats.demolab.com?user=Goutham-Vinjamuri&background=0A0E17&border=FF6B35&stroke=00B4D8&ring=FF6B35&fire=FF6B35&currStreakNum=00B4D8&sideNums=FF6B35&currStreakLabel=FF6B35&sideLabels=C9D1D9&dates=94A3B8" alt="GitHub Streak" />

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Goutham-Vinjamuri&bg_color=0A0E17&color=00B4D8&line=FF6B35&point=00B4D8&area=true&hide_border=false&border_color=FF6B35" width="95%" alt="Contribution Graph" />

</div>

---

## `0x05 // CURRENTLY_IN_THE_PIPELINE`

```text
[ Zephyr RTOS & nRF Connect SDK ] ████████████░░░░░░  active lab work
[ BalanceX Payload & Vision v2  ] ██████████░░░░░░░░  in progress
[ Embedded Linux & Drivers      ] ██████░░░░░░░░░░░░  queued
```

---

## `0x06 // CONTRIBUTION_SNAKE`

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Goutham-Vinjamuri/Goutham-Vinjamuri/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Goutham-Vinjamuri/Goutham-Vinjamuri/output/github-contribution-grid-snake.svg" />
    <img alt="github-snake" src="https://raw.githubusercontent.com/Goutham-Vinjamuri/Goutham-Vinjamuri/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</div>

---

<div align="center">

### `0x07 // ESTABLISH_CONNECTION`

<a href="https://www.linkedin.com/in/goutham-vinjamuri-902787326/" target="_blank">
  <img src="https://img.shields.io/badge/-Let's_Connect-0A0E17?style=for-the-badge&logo=linkedin&logoColor=00B4D8&labelColor=0A0E17" alt="Connect" />
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00B4D8,50:FF6B35,100:00B4D8&height=3&section=footer" width="100%" />

<br/>

**Thanks for stopping by — always down to talk embedded systems.**

</div>
