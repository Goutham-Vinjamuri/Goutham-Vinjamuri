<div align="center">

  <!-- Cyberpunk Neon Typing Header -->
  <a href="https://github.com/Goutham-Vinjamuri">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=26&duration=3000&pause=1000&color=00F0FF&center=true&vCenter=true&multiline=true&repeat=true&width=820&height=125&lines=Hi%2C+I'm+Vinjamuri+Goutham+%E2%9A%A1;Embedded+Systems+%26+Firmware+Developer;3rd+Year+B.Tech+%7C+Control+Systems+%26+Robotics" alt="Typing SVG" />
  </a>

  <!-- Neon Cyber Divider -->
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=0,2,3&height=3&section=header" width="100%" />

  <br/>

  <!-- Socials, Availability & Profile Views -->
  <p>
    <a href="https://www.linkedin.com/in/goutham-vinjamuri-902787326/" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=00F0FF" alt="LinkedIn" />
    </a>
    <a href="https://github.com/Goutham-Vinjamuri">
      <img src="https://img.shields.io/badge/Status-Open_to_Embedded_Internships-FF007F?style=for-the-badge&logo=target&logoColor=FFFFFF" alt="Open to Embedded Internships" />
    </a>
    <img src="https://komarev.com/ghpvc/?username=Goutham-Vinjamuri&label=Profile%20Views&color=00F0FF&style=for-the-badge" alt="Profile Views" />
  </p>

</div>

---

### `⚡ ./sys_info --engineer`

```c
#include <stdio.h>
#include <stdbool.h>

typedef struct {
    const char *name;
    const char *degree;
    int year_of_study;
    const char *focus;
    bool seeking_internship;
} EmbeddedEngineer;

int main(void) {
    EmbeddedEngineer goutham = {
        .name = "Vinjamuri Goutham",
        .degree = "B.Tech in Electronics & Communication Engineering",
        .year_of_study = 3,
        .focus = "Bare-Metal Firmware, PID Control Systems & Robotics",
        .seeking_internship = true
    };
    return 0;
}
```

- 🔭 **Currently Building:** **BalanceX** — a two-wheel PID-stabilized self-balancing hospital assistance robot.
- 🌱 **Exploring:** Low-level microcontroller interfacing, real-time sensor fusion, and embedded Linux workflows.
- 🎯 **Target Role:** **Embedded Systems & Firmware Engineering Internships** involving hardware bring-up, drivers, and control algorithms.

---

### `⚡ ./hardware_and_tech_stack`

#### **Embedded Software & Languages**
<p>
  <img src="https://img.shields.io/badge/Embedded_C-0D1117?style=for-the-badge&logo=c&logoColor=00F0FF" alt="Embedded C" />
  <img src="https://img.shields.io/badge/C++-0D1117?style=for-the-badge&logo=cplusplus&logoColor=FF007F" alt="C++" />
  <img src="https://img.shields.io/badge/Arduino_C++-0D1117?style=for-the-badge&logo=arduino&logoColor=00F0FF" alt="Arduino" />
</p>

#### **Boards, Chips & Protocols**
<p>
  <img src="https://img.shields.io/badge/Arduino-0D1117?style=for-the-badge&logo=arduino&logoColor=00F0FF" alt="Arduino" />
  <img src="https://img.shields.io/badge/ESP32-0D1117?style=for-the-badge&logo=espressif&logoColor=FF007F" alt="ESP32" />
  <img src="https://img.shields.io/badge/UART_Serial-0D1117?style=for-the-badge&logo=raspberrypi&logoColor=00F0FF" alt="UART" />
  <img src="https://img.shields.io/badge/I2C_%2F_IMU-0D1117?style=for-the-badge&logo=apachespark&logoColor=FF007F" alt="I2C" />
</p>

#### **Simulation, OS & Dev Tools**
<p>
  <img src="https://img.shields.io/badge/Linux-0D1117?style=for-the-badge&logo=linux&logoColor=00F0FF" alt="Linux" />
  <img src="https://img.shields.io/badge/MATLAB_%2F_Simulink-0D1117?style=for-the-badge&logo=mathworks&logoColor=FF007F" alt="MATLAB Simulink" />
  <img src="https://img.shields.io/badge/Git-0D1117?style=for-the-badge&logo=git&logoColor=00F0FF" alt="Git" />
  <img src="https://img.shields.io/badge/VS_Code-0D1117?style=for-the-badge&logo=visualstudiocode&logoColor=FF007F" alt="VS Code" />
</p>

---

### `⚡ ./featured_hardware_builds`

Click any module below to expand system architecture, hardware components, and repository links:

<details open>
  <summary><b>🤖 BalanceX — Two-Wheel Self-Balancing Hospital Robot</b></summary>
  <br/>
  <blockquote>
    A closed-loop PID-controlled two-wheeled robotic platform engineered for stable autonomous navigation and contactless medicine transport.
  </blockquote>
  <ul>
    <li><b>Control Architecture:</b> Real-time PID feedback loop maintaining vertical equilibrium during acceleration and payload changes.</li>
    <li><b>Hardware Stack:</b> ESP32 Microcontroller, MPU6050 6-Axis IMU, Dual DC Gear Motors & Motor Driver, Ultrasonic Obstacle Sensor, OLED Display, Aluminium Chassis.</li>
    <li><b>Firmware & Interfaces:</b> Embedded C++, I2C Sensor Fusion, High-Frequency PWM Motor Control, Wireless Telemetry.</li>
    <li><b>Source Repository:</b> <a href="https://github.com/Goutham-Vinjamuri/BalanceX-Two-Wheel-Self-Balancing-robot">Goutham-Vinjamuri/BalanceX-Two-Wheel-Self-Balancing-robot</a></li>
  </ul>
</details>

<details>
  <summary><b>🚨 Emergency Alert System for Women</b></summary>
  <br/>
  <blockquote>
    A rapid-response wearable safety prototype built to dispatch instant SOS alerts and live location coordinates during critical situations.
  </blockquote>
  <ul>
    <li><b>System Architecture:</b> Hardware-interrupt-driven panic trigger coupled with serial wireless modules for zero-delay alert transmission.</li>
    <li><b>Hardware Stack:</b> Arduino Microcontroller, GSM & GPS Modules, Tactile Panic Trigger, Audio/Visual Status Indicators.</li>
    <li><b>Firmware & Interfaces:</b> Embedded C/C++, UART Serial AT-Command Protocol, External Hardware Interrupts (ISRs).</li>
    <li><b>Source Repository:</b> <a href="https://github.com/Goutham-Vinjamuri/Alert-System-For-Women">Goutham-Vinjamuri/Alert-System-For-Women</a></li>
  </ul>
</details>

---

### `⚡ ./telemetry_and_metrics`

<div align="center">

  <!-- GitHub Stats & Top Languages (Cyberpunk Neon Theme) -->
  <img height="180em" src="https://github-readme-stats.vercel.app/api?username=Goutham-Vinjamuri&show_icons=true&bg_color=0D1117&border_color=00F0FF&title_color=FF007F&icon_color=00F0FF&text_color=E6EDF3" alt="GitHub Stats" />
  <img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Goutham-Vinjamuri&layout=compact&bg_color=0D1117&border_color=FF007F&title_color=00F0FF&text_color=E6EDF3" alt="Top Languages" />

  <br/><br/>

  <!-- GitHub Streak Stats -->
  <img src="https://streak-stats.demolab.com?user=Goutham-Vinjamuri&background=0D1117&border=00F0FF&stroke=FF007F&ring=FF007F&fire=00F0FF&currStreakNum=00F0FF&sideNums=FF007F&currStreakLabel=FF007F&sideLabels=E6EDF3&dates=8B949E" alt="GitHub Streak" />

  <br/><br/>

  <!-- GitHub Activity Graph -->
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Goutham-Vinjamuri&bg_color=0D1117&color=00F0FF&line=FF007F&point=00F0FF&area=true&hide_border=false&border_color=00F0FF" width="95%" alt="Contribution Graph" />

</div>

---

### `⚡ ./contribution_snake`

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Goutham-Vinjamuri/Goutham-Vinjamuri/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Goutham-Vinjamuri/Goutham-Vinjamuri/output/github-contribution-grid-snake.svg" />
    <img alt="github-snake" src="https://raw.githubusercontent.com/Goutham-Vinjamuri/Goutham-Vinjamuri/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</div>

<!-- Cyberpunk Neon Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF007F,100:00F0FF&height=95&section=footer" width="100%" />
