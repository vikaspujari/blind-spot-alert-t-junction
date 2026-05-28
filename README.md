# Smart Vision-Based Blind Spot Alert for T-Junctions

> Mini Project | Ramaiah Institute of Technology, Bengaluru
> Department of Electronics & Instrumentation Engineering | June 2025

---

## 👥 Team (Batch-05)
| Name | USN |
|------|-----|
| Gagan Deep | 1MS22EI020 |
| Sumith R | 1MS22EI052 |
| Vikas | 1MS22EI061 |
| Manjunath R | 1MS23EI402 |

**Guide:** Dr. J.V. Alamelu, Assistant Professor, Dept. of EIE, RIT

---

## 🚦 Problem Statement

Blind spots at T-junctions cause ~39,000 road accidents annually in India.
Traditional vehicle-mounted ADAS systems are inaccessible to most road users.
This project proposes a **cost-effective, infrastructure-level** blind spot alert
system deployable on poles at T-junctions — accessible to ALL road users.

---

## 🎯 Objective

Develop an autonomous embedded system that:
- Detects vehicles/pedestrians in blind spot zones in real-time
- Estimates distance and speed of approaching objects
- Issues immediate visual (LCD) and audible (buzzer) alerts to drivers
- Operates continuously without human intervention

---

## 🔧 Hardware Components
³
| Component | Role |
|-----------|------|
| Raspberry Pi 3B+ | Central processing unit |
| Pi Camera Module v2 (5MP) | Real-time video capture |
| HC-SR04 Ultrasonic Sensors (×3) | Distance & speed measurement |
| 16×2 LCD with I2C Module (×3) | Visual alert display |
| Piezo Buzzer | Audible hazard alert |
| 5V/2.5A Power Supply | System power |
| Breadboard & Jumper Wires | Prototyping connections |

---

## 🧠 Software Stack

| Technology | Purpose |
|------------|---------|
| Python 3 | Core programming language |
| TensorFlow Lite (YOLOv3-Tiny) | Lightweight object detection |
| OpenCV | Image preprocessing & optical flow |
| RPi.GPIO | Ultrasonic sensor interface |
| smbus2 | I2C LCD communication |
| Picamera2 | Camera capture & H264 recording |

---

## 🏗️ System Architecture
Ultrasonic Sensors ──┐
├──► Raspberry Pi 3B+ ──► TFLite Object Detection
Pi Camera Module ────┘ │ │
│ ▼
Sensor Fusion ──────► Alert Logic
│
┌────────────────────┤
▼ ▼
LCD Display Buzzer
(Object, Distance, (Danger Alert)
Speed, Direction)
---

## ⚙️ How It Works

1. **Camera** captures continuous video of T-junction blind spot
2. **TFLite model** detects vehicles/pedestrians with bounding boxes
3. **Ultrasonic sensors** measure real-time distance and speed
4. **Sensor fusion** cross-validates both sources to minimize false alerts
5. If object within critical threshold:
   - LCD shows: `Car 0.1km/h / 15.02cm`
   - Buzzer activates
6. When clear: LCD shows `Safe to Proceed`


---

## 📊 Key Results

| Metric | Value |
|--------|-------|
| Vehicle Detection Accuracy | 92% |
| Person Detection Accuracy | 85% |
| System Latency | ~1 second |
| Distance Estimation Error | <10% (up to 5m) |
| Power Consumption | 3.5–4W |

---

## 📄 Full Project Report

For complete details including circuit diagrams, flowcharts, literature survey, and test results, please refer to the **Smart Vision-Based Blind Spot Alert

for T-junctions.pdf** included in this repository.

---

## 👥 Team (Batch-05)

| Name | USN |
|------|-----|
| Gagan Deep | 1MS22EI020 |
| Sumith R | 1MS22EI052 |
| Vikas | 1MS22EI061 |
| Manjunath R | 1MS23EI402 |

**Guide:** Dr. J.V. Alamelu, Assistant Professor, Dept. of EIE, RIT

---

## 🏫 Institution

Ramaiah Institute of Technology, Bengaluru — 560054  
Department of Electronics & Instrumentation Engineering  
VTU Affiliated | Course: EIP67 Mini Project | 2024–25

