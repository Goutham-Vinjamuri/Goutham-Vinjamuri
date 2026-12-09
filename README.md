<div align="center">

  <!-- Embedded Hardware & Copper-Trace Typing Header -->
  <a href="https://github.com/Goutham-Vinjamuri">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=25&duration=2800&pause=900&color=F59E0B&center=true&vCenter=true&multiline=true&repeat=true&width=850&height=130&lines=Hi%2C+I'm+Vinjamuri+Goutham+%F0%9F%94%A7;Embedded+Systems+%26+Firmware+Engineer;3rd+Year+B.Tech+ECE+%7C+Control+Systems+%26+Robotics" alt="Typing SVG" />
  </a>

  <!-- Copper & Silicon PCB Trace Divider -->
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:F59E0B,50:38BDF8,100:F59E0B&height=3&section=header" width="100%" />

  <br/>

  <!-- Interactive Status, LinkedIn & Profile Counter -->
  <p>
    <a href="https://www.linkedin.com/in/goutham-vinjamuri-902787326/" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="https://github.com/Goutham-Vinjamuri">
      <img src="https://img.shields.io/badge/Seeking-Embedded_Systems_Internships-F59E0B?style=for-the-badge&logo=espressif&logoColor=0B1120" alt="Seeking Embedded Internships" />
    </a>
    <img src="https://komarev.com/ghpvc/?username=Goutham-Vinjamuri&label=Telemetry%20Pings&color=38BDF8&style=for-the-badge" alt="Profile Views" />
  </p>

</div>

---

### `0x01 // SYSTEM_BOOT_LOG`

```c
/**
 * @file    engineer_profile.c
 * @author  Vinjamuri Goutham
 * @brief   3rd Year B.Tech ECE | Embedded Firmware & Control Systems
 */

#include <stdint.h>
#include <stdbool.h>

typedef struct {
    const char *name;
    const char *branch;
    uint8_t     year;
    const char *core_domains[3];
    bool        available_for_internship;
} Engineer_t;

int main(void) {
    const Engineer_t goutham = {
        .name   = "Vinjamuri Goutham",
        .branch = "Electronics & Communication Engineering (B.Tech)",
        .year   = 3,
        .core_domains = {
            "Bare-Metal & Arduino Firmware (Embedded C/C++)",
            "Closed-Loop PID Control & Sensor Fusion",
            "Serial Protocols (UART / I2C) & Embedded Linux"
        },
        .available_for_internship = true
    };

    while (goutham.available_for_internship) {
        // Building real-time hardware prototypes & debugging at register level
    }
    return 0;
}
```

---

### `0x02 // EMBEDDED_SKILLS_&_TOOLCHAIN`

#### **1. Core Visual Badges**
<p>
  <img src="https://img.shields.io/badge/Embedded_C-0B1120?style=for-the-badge&logo=c&logoColor=F59E0B" alt="Embedded C" />
  <img src="https://img.shields.io/badge/C++-0B1120?style=for-the-badge&logo=cplusplus&logoColor=38BDF8" alt="C++" />
  <img src="https://img.shields.io/badge/Arduino_Programming-0B1120?style=for-the-badge&logo=arduino&logoColor=F59E0B" alt="Arduino Programming" />
  <img src="https://img.shields.io/badge/ESP32-0B1120?style=for-the-badge&logo=espressif&logoColor=38BDF8" alt="ESP32" />
  <img src="https://img.shields.io/badge/UART_Serial-0B1120?style=for-the-badge&logo=raspberrypi&logoColor=F59E0B" alt="UART" />
  <img src="https://img.shields.io/badge/I2C_Bus-0B1120?style=for-the-badge&logo=apachespark&logoColor=38BDF8" alt="I2C" />
  <img src="https://img.shields.io/badge/Linux-0B1120?style=for-the-badge&logo=linux&logoColor=F59E0B" alt="Linux" />
  <img src="https://img.shields.io/badge/MATLAB_%2F_Simulink-0B1120?style=for-the-badge&logo=mathworks&logoColor=38BDF8" alt="MATLAB Simulink" />
  <img src="https://img.shields.io/badge/Git_%26_GitHub-0B1120?style=for-the-badge&logo=git&logoColor=F59E0B" alt="Git" />
</p>

#### **2. Technical Capability Matrix**

| Domain | Technologies & Tools | Practical Application |
| :--- | :--- | :--- |
| **Firmware & Languages** | **Embedded C, C++, Arduino C++** | Memory-aware firmware, Interrupt Service Routines (ISRs), registers, and deterministic control loops |
| **Microcontrollers & SoCs** | **Arduino (Uno/Nano), ESP32** | Dual-core task execution, hardware PWM generation, ADC sampling, and wireless telemetry |
| **Communication Protocols** | **UART, I2C** | AT-command serial interfacing (GSM/GPS modules) and high-speed IMU sensor polling |
| **Simulation & Modeling** | **MATLAB & Simulink** | Control system stability modeling, PID gain tuning, and signal conditioning analysis |
| **OS & Dev Environment** | **Linux, Git, VS Code** | CLI workflows, cross-compilation toolchains, version control, and hardware debugging |

---

### `0x03 // HARDWARE_BUILDS_&_ARCHITECTURES`

> **Interactive Tip:** Click any project header below to expand its hardware block diagram, bill of materials, and firmware details.

<details open>
  <summary><b>🤖 [PROJECT 01] BalanceX — Two-Wheel Self-Balancing Hospital Robot</b></summary>
  <br/>
  <p>
    An autonomous, closed-loop PID-stabilized two-wheeled robotic platform built for indoor hospital assistance and contactless medicine delivery.
  </p>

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

  <ul>
    <li><b>Control Engineering:</b> Real-time PID feedback loop computing tilt angle and angular velocity to maintain upright balance under varying payloads.</li>
    <li><b>Hardware Stack:</b> ESP32 Microcontroller, MPU6050 IMU, Dual DC Gear Motors, H-Bridge Motor Driver, Ultrasonic Sensor, OLED Display, Aluminium Chassis.</li>
    <li><b>Core Skills Applied:</b> <code>Embedded C++</code>, <code>I2C Protocol</code>, <code>PID Control</code>, <code>PWM Motor Control</code>, <code>MATLAB/Simulink Modeling</code>.</li>
    <li><b>Repository:</b> <a href="https://github.com/Goutham-Vinjamuri/BalanceX-Two-Wheel-Self-Balancing-robot">View Source Code & Documentation →</a></li>
  </ul>
</details>

<details>
  <summary><b>🚨 [PROJECT 02] Emergency Alert System for Women</b></summary>
  <br/>
  <p>
    A compact, low-latency wearable safety device engineered to trigger instant SOS alerts and transmit live GPS coordinates during emergencies.
  </p>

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

  <ul>
    <li><b>Embedded Architecture:</b> Hardware-interrupt-driven panic button ensuring immediate response without polling delays.</li>
    <li><b>Hardware Stack:</b> Arduino Microcontroller, GSM Communication Module, GPS Receiver Module, Tactile Panic Switch, Audio/Visual Indicators.</li>
    <li><b>Core Skills Applied:</b> <code>Arduino Programming</code>, <code>Embedded C/C++</code>, <code>UART Serial Communication</code>, <code>AT Commands</code>, <code>Hardware Interrupts</code>.</li>
    <li><b>Repository:</b> <a href="https://github.com/Goutham-Vinjamuri/Alert-System-For-Women">View Source Code & Documentation →</a></li>
  </ul>
</details>

---

### `0x04 // LIVE_GITHUB_TELEMETRY`

<div align="center">

  <!-- GitHub Stats & Top Languages (Silicon & Copper Theme) -->
  <img height="180em" src="https://github-readme-stats.vercel.app/api?username=Goutham-Vinjamuri&show_icons=true&bg_color=0B1120&border_color=F59E0B&title_color=F59E0B&icon_color=38BDF8&text_color=E2E8F0" alt="GitHub Stats" />
  <img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Goutham-Vinjamuri&layout=compact&bg_color=0B1120&border_color=38BDF8&title_color=38BDF8&text_color=E2E8F0" alt="Top Languages" />

  <br/><br/>

  <!-- GitHub Streak Stats -->
  <img src="https://streak-stats.demolab.com?user=Goutham-Vinjamuri&background=0B1120&border=F59E0B&stroke=38BDF8&ring=F59E0B&fire=F59E0B&currStreakNum=38BDF8&sideNums=F59E0B&currStreakLabel=F59E0B&sideLabels=E2E8F0&dates=94A3B8" alt="GitHub Streak" />

  <br/><br/>

  <!-- GitHub Activity Graph -->
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Goutham-Vinjamuri&bg_color=0B1120&color=38BDF8&line=F59E0B&point=38BDF8&area=true&hide_border=false&border_color=F59E0B" width="95%" alt="Contribution Graph" />

</div>

---

### `0x05 // CONTRIBUTION_SNAKE`

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Goutham-Vinjamuri/Goutham-Vinjamuri/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Goutham-Vinjamuri/Goutham-Vinjamuri/output/github-contribution-grid-snake.svg" />
    <img alt="github-snake" src="https://raw.githubusercontent.com/Goutham-Vinjamuri/Goutham-Vinjamuri/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</div>

<!-- Copper & Silicon PCB Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:F59E0B,100:38BDF8&height=95&section=footer" width="100%" />
