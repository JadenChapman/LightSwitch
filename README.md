# 💡 Light Switch - Arduino Project

**Light Switch** is an Arduino-based lighting system that features **4 adjustable brightness levels** using push buttons and an **automatic deactivation mechanism** triggered by motion detection via an ultrasonic sensor. It's perfect for smart home enthusiasts looking to create energy-efficient lighting solutions.

---

## 📦 Components Used

- 1 × Arduino (Uno)
- 2 × Breadboards
- 1 × Ultrasonic Sensor (HC-SR04)
- 4 × Push Buttons
- 1 × RGB LED (used for varying brightness levels)
- Jumper Cables

---

## ⚙️ Installation & Setup

1. **Connect the push buttons** to digital pins on the Arduino via the breadboard.
2. **Wire the RGB LED** to appropriate PWM-capable pins.
3. **Attach the ultrasonic sensor** to measure distance (for detecting motion).
4. Use **jumper cables** to make all necessary connections between the Arduino and the components.
5. Upload the Arduino sketch to your board using the Arduino IDE.

> ⚠️ Ensure you have the correct port and board selected in the Arduino IDE before uploading.

---

## 🚀 How It Works

- The RGB LED represents the **light source**.
- **4 push buttons** control the brightness level:
  - Button 1: No brightness
  - Button 4: Low brightness
  - Button 2: Medium brightness
  - Button 3: High brightness
- The **ultrasonic sensor** constantly checks for motion.
  - If no motion is detected for a certain period (e.g., 30 seconds), the light automatically **turns off** to save power.
  - Motion resets the timer and keeps the light active at the last selected brightness.

---

## 🖼️ Images / Videos


- (https://drive.google.com/file/d/1EgHZErPKButeCt07ekybmK1Gbd-hYETV/view?usp=drive_link)
- [Watch the demo video](https://drive.google.com/file/d/1nSWtDb5FvCorW8F697f5L55cdknvNrfT/view?usp=drive_link) 

---

## 🧪 Simulation

You can try the simulation using [Tinkercad Circuits](https://www.tinkercad.com/):

🔗 [Tinkercad Simulation Link](https://www.tinkercad.com/things/cjwvVElCwA0-copy-of-door-unlock-system/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard%2Fdesigns%2Fcircuits)  


---

## 🙌 Credits

Created by **Jaden Chapman**  
Made with ❤️ using Arduino.

> Feel free to modify or expand this project for your own use or learning purposes!

---

