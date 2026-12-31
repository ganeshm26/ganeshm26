<div align="center">

<!-- ================= HERO FRONT PAGE ================= -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,35:0369A1,70:0284C7,100:0F766E&height=240&section=header&text=GANESH%20MALAPPANAVAR&fontSize=44&fontColor=FFFFFF&fontAlignY=36&desc=Network%20Support%20Engineer%20%7C%20SD-WAN%20%7C%20IoT%20Telemetry%20%7C%20Cloud%20%26%20Security&descAlignY=63&descSize=16&animation=fadeIn" width="100%" alt="Ganesh Malappanavar Hero Banner"/>

<br/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=820&lines=Diploma+in+Computer+Engineering+(2024%E2%80%932027+%7C+85%25);Routing%2C+Switching%2C+VLANs+%26+Firewall+Rules;CCNA+Foundations+%26+Multi-Branch+SD-WAN;ESP32+%26+Arduino+UNO+Telemetry+%2B+MySQL" alt="Typing SVG"/>
</a>

<br/>

<!-- Primary Links -->
<p align="center">
  <a href="https://www.linkedin.com/in/ganesh-malappanavar-953167453"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://ganeshm26.github.io/Ganesh-Malappanavar/"><img src="https://img.shields.io/badge/Portfolio-0284C7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="https://github.com/ganeshm26"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="mailto:ganesh.m.2027@rkmshome.org"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<!-- Quick Metadata Badges -->
<p align="center">
  <img src="https://img.shields.io/badge/Target-Network%20%26%20IT%20Support-10B981?style=flat-square&logo=checkmarx&logoColor=white" alt="Role"/>
  <img src="https://img.shields.io/badge/Base-Chennai%20%7C%20Dharwad%20%2F%20Hubballi-0F4C81?style=flat-square&logo=googlemaps&logoColor=white" alt="Location"/>
  <img src="https://img.shields.io/badge/Languages-KN%20%7C%20EN%20%7C%20HI%20%7C%20TA-6D28D9?style=flat-square&logo=googletranslate&logoColor=white" alt="Languages"/>
  <img src="https://komarev.com/ghpvc/?username=ganeshm26&label=Profile%20Views&color=0284C7&style=flat-square" alt="Views"/>
</p>

<!-- Front Page Highlights -->
<table>
  <tr>
    <td align="center" width="25%">
      <img src="https://img.icons8.com/fluency/48/network-cable.png" width="36" alt="Networking"/><br/>
      <b>85% Diploma</b><br/>
      <sub>Computer Engineering</sub>
    </td>
    <td align="center" width="25%">
      <img src="https://img.icons8.com/fluency/48/security-shield-green.png" width="36" alt="SD-WAN"/><br/>
      <b>SD-WAN Lab</b><br/>
      <sub>State Hackathon</sub>
    </td>
    <td align="center" width="25%">
      <img src="https://img.icons8.com/fluency/48/arduino.png" width="36" alt="IoT"/><br/>
      <b>Dual-MCU IoT</b><br/>
      <sub>ESP32 + UNO R3</sub>
    </td>
    <td align="center" width="25%">
      <img src="https://img.icons8.com/fluency/48/certificate.png" width="36" alt="Certifications"/><br/>
      <b>6 Certifications</b><br/>
      <sub>Cisco · Cabling · AI</sub>
    </td>
  </tr>
</table>

</div>

---

## 🧭 Objective & Summary

> **Ganesh Malappanavar** — Motivated Computer Engineering diploma student (**Ramakrishna Mission Polytechnic College, Chennai**, 85%) with hands-on work in networking, routing and switching, cloud interests, and IoT-based projects, including state-level hackathon participation. Seeking an entry-level **Network Support Engineer** or **IT Support** role focused on uptime, structured troubleshooting, and reliable operations[cite: 1].

---

## 🏗️ High-Level System Architecture (HLD)

```mermaid
flowchart LR
    subgraph EDGE["🌐 Edge & Branch Sites"]
        LAN["Campus / Branch LANs\n(IPv4 · Subnetting · VLANs)"]
        IOT["Solar Telemetry Node\n(Arduino UNO R3 + ESP32\nINA219 · LDR · DHT11)"]
        ACT["Actuator Loop\n(L298N Driver + 12V Mist Pump)"]
    end

    subgraph NET["🛡️ Routing, Switching & Security"]
        SW["Switches\n(Static & Dynamic Routing · Switching)"]
        SEC["Access & Perimeter\n(ACLs · Firewall Rules · DNS/DHCP/HTTP)"]
        SDWAN["SD-WAN Control Plane\n(Dynamic Path Selection · Policy Routing)"]
    end

    subgraph APP["🗄️ Applications & Data Layer"]
        WEB["Web Applications\n(Book Management · Python · C · HTML)"]
        DB["MySQL Database\n(Inventory · Members · Records)"]
    end

    IOT -->|"Wireless Telemetry"| LAN
    LAN --> SW --> SEC --> SDWAN
    SDWAN <-->|"Centralized Policy"| WEB
    WEB --> DB
    IOT -.->|"Power Loss Trigger"| ACT
