# ⚡ Electronics Project — ECE211s
### Ain Shams University · Faculty of Engineering · Spring 2026

![Proteus](https://img.shields.io/badge/Proteus-8-blue?style=flat)
![Analog](https://img.shields.io/badge/Analog-Electronics-orange?style=flat)
![PCB](https://img.shields.io/badge/PCB-Design-green?style=flat)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)

> Supervised by **Dr. Hesham Omran**

---

## 📌 Project Overview

A two-part electronics project designed, simulated, and physically implemented as part of the ECE211s Electronics course.

---

## 🔌 Part One — 10V Regulated DC Power Supply

Converts 220V AC mains into a stable 10V DC output using a full-wave bridge rectifier and Zener shunt regulation.

### System Pipeline
→ Step-down Transformer (220V → 12V AC)
→ Bridge Rectifier (AC → pulsating DC)
→ Smoothing Capacitor (reduces ripple)
→ Zener Diode Regulator (stable 10V DC output)

### Key Specs
| Parameter | Value |
|---|---|
| Input Voltage | 220V AC |
| Output Voltage | 10V DC |
| Max Load Current | 10mA |
| Ripple Voltage | < 1V |
| Load Regulation | 1.9% |
| Line Regulation | < 0.1% |

### Validation
→ Hand analysis of all circuit parameters
→ Proteus 8 simulation with waveform verification
→ Breadboard implementation and measurement
→ PCB design and physical testing

---

## 🔊 Part Two — Three-Stage Audio Amplifier

A high-fidelity audio amplifier capable of driving an 8Ω speaker from a smartphone audio source.

### System Pipeline
→ Inverting Preamplifier (LM358P) — voltage gain up to 100
→ Buffer Stage (LM358P) — isolates preamp from power stage
→ Class AB Power Amplifier (BC337 + BC327) — drives the speaker

### Key Specs
| Parameter | Value |
|---|---|
| Input Signal | 20mV (smartphone) and mircophone |
| Speaker Load | 8Ω |
| Voltage Gain | up to 80 |
| Total Power Gain | 7,480,000 |
| Power to Speaker | 140.6mW |
| PWM Frequency | ~10kHz |

### Features
→ Integrated volume control via 1MΩ potentiometer
→ Class AB topology minimizes crossover distortion
→ Output coupling capacitor protects speaker from DC bias

---

## 🛠 Tech Stack

![Proteus](https://img.shields.io/badge/Proteus-Simulation-blue?style=flat)
![LM358](https://img.shields.io/badge/LM358-Op--Amp-yellow?style=flat)
![PCB](https://img.shields.io/badge/PCB-KiCad-green?style=flat)

---

## 📄 Full Report

The complete project report including hand analysis, simulation waveforms, breadboard results, and PCB layout is available here:

[📄 View Full Report](./Electronics-Project-Report.pdf)

---



## 📫 Contact

**Hana Hassan Hamed**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/hana-hassan-hamed/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:hanahassan2006@gmail.com)
