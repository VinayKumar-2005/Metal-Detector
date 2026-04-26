# 🧲 Simple Metal Detector using NE555 Timer

## 📌 Project Overview
This hardware project demonstrates the real-world application of LC-oscillator circuits and electromagnetic induction. The system generates an active alternating magnetic field and continuously monitors for inductance shifts caused by nearby metallic objects. Upon detection, the circuit provides zero-latency audio-visual feedback.

### ✨ Key Features
* **Zero-Latency Detection:** Instantaneous triggering of the buzzer and LED.
* **Dual Feedback System:** Equipped with both acoustic (Buzzer) and visual (LED) alerts.
* **Low Power Consumption:** Optimized to run efficiently on a standard 9V alkaline battery.
* **Compact PCB Layout:** The sensor coil is strategically edge-mounted to maximize the detection field and minimize electromagnetic interference (EMI).

### Hardware Implementation
| Breadboard Prototyping | Final PCB Assembly |
| :---: | :---: |
| `![Breadboard](Media/breadboard.jpg)` | `![PCB](Media/pcb.jpg)` |

---

## 🛠️ Bill of Materials (BOM)
| Component | Quantity | Role in Circuit |
| :--- | :---: | :--- |
| **NE555 Timer IC** | 1 | Core logic unit and pulse generator. |
| **10mH Inductor Coil** | 1 | Hand-wound copper coil acting as the primary magnetic sensor. |
| **2.2μF Capacitor** | 2 | RC timing network for controlling oscillation frequency. |
| **100nF Capacitor** | 1 | Noise filtration and voltage stabilization. |
| **10kΩ Resistor** | 2 | Limits current and establishes timing control. |
| **1kΩ Resistor** | 1 | Biasing and current limiting. |
| **5V Active Buzzer** | 1 | Provides acoustic alerts. |
| **Red LED** | 1 | Provides visual alerts. |
| **9V Battery & Clip** | 1 | Portable DC power source. |
| **SPST Switch** | 1 | Main power toggle. |
| **General Purpose PCB** | 1 | Permanent hardware fabrication. |

---

## ⚙️ Working Principle

1. **Magnetic Field Generation:** The NE555 Timer acts as an oscillator, driving a continuous alternating current through the 10mH inductor. This creates an active magnetic field around the coil.
2. **Electromagnetic Induction:** When a metallic target enters this field, the changing magnetic flux induces **Eddy Currents** within the target's surface.
3. **Lenz's Law:** These induced currents immediately generate an opposing secondary magnetic field.
4. **Frequency Shift & Trigger:** The opposing field alters the effective inductance of the primary coil. Since the coil is part of the IC's timing circuit, this shift alters the frequency. The NE555 timer detects this threshold variance and forces Pin 3 HIGH, activating the LED and Buzzer.

---

