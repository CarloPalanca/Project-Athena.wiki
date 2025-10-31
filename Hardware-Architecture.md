---

# ⚡ **Hardware Architecture**
This section details the physical and electronic design of the Smart Sumo Robot.

---

## 🧱 Components
* Arduino IDE
* Arduino Uno Microcontroller
* Adafruit 1.0 L293D Motor Driver
* 2 TCRT5000 3-Channel Line Sensor
* 2 3.7V 18650 Li-ion Batteries
* 2-Cell Battery Holder
* 2 N20 500RPM or 1000RPM 6V Geared DC Motor with Wheels
* 2 N20 Motor Bracket
* Caster Wheel
* Laser Cut Acrylic
* 3M Nuts, Bolts, Spacers

---

## 🔋 System Diagram
```
BAT 2S → Switch → Fuse ──+──> L293D MOTOR VIN ──> DC Motors
                        |
                        +──> 5V Buck ──> Arduino UNO (5V) ──> TCRT5000 x2
Signals: Arduino PWM/DIR → L293D inputs
GND common
```

---

## ⚙️ Power Flow
* Use 5V buck for Arduino and sensors. L293D motor VIN fed directly by battery via fuse.
* With two line sensors, ensure analog inputs are decoupled and use small bypass caps on sensor Vcc pins.

---

## ⚠️ Notes
- Always power off the robot before rewiring.  
- Use a dedicated switch for safe operation.  
- Keep sensor cables short to reduce noise interference.