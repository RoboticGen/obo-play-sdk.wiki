
# 🚀 Quick Start Guide

Welcome to the **OBO-Play SDK** Quick Start guide!  
Follow these simple steps to get your **ESP32 running with MicroPython** in no time.

---

## **1️⃣ Blink an LED**
Test if MicroPython is working by running this simple LED blink program.

### **📜 Code:**
```python
from machine import Pin
import time

led = Pin(2, Pin.OUT)  # GPIO2 (Built-in LED)

while True:
    led.value(1)  # Turn LED ON
    time.sleep(1)  # Wait 1 sec
    led.value(0)  # Turn LED OFF
    time.sleep(1)  # Wait 1 sec
```

### **🛠 Steps to Run:**
1. Open **Thonny IDE**.
2. Copy the above code into a **new file**.
3. Save it as **main.py**.
4. Click **Run** ▶️ to execute.
5. **Expected Output:** The built-in LED on your ESP32 should blink every second.

---

## **2️⃣ Display "Hello, OBO!" on OLED**
If you have an **OLED Display (SSD1306)**, display a simple text message.

### **📜 Code:**
```python
from machine import I2C, Pin
import ssd1306

# Setup I2C for OLED
i2c = I2C(-1, scl=Pin(22), sda=Pin(21))
oled = ssd1306.SSD1306_I2C(128, 64, i2c)

# Display text on OLED
oled.fill(0)  # Clear screen
oled.text("Hello, OBO!", 0, 0)
oled.show()
```

### **🛠 Steps to Run:**
1. **Ensure I2C pins are connected** (SCL → GPIO22, SDA → GPIO21).
2. Copy and run the script.
3. **Expected Output:** "Hello, OBO!" appears on your **OLED screen**.

---

## **3️⃣ Read a Button Press**
Detect if a **push button** is pressed using MicroPython.

### **📜 Code:**
```python
from machine import Pin

button = Pin(4, Pin.IN, Pin.PULL_UP)  # GPIO4 with internal pull-up

while True:
    if button.value() == 0:
        print("Button Pressed!")
```

### **🛠 Steps to Run:**
1. Connect a **push button** between **GPIO4** and **GND**.
2. Run the script in Thonny.
3. **Expected Output:** Prints `"Button Pressed!"` when the button is pressed.

---

## **Next Steps**
## 📖 Example Codes
- [Blink an LED](Blink-LED)
- [Knight Rider](Knight-Rider)
- [Push Button](Push-Button)
- [Potentiometer](Potentiometer)
- [LED Fade (PWM)](LED-Fade-PWM)

📌 Need help? **[Visit the Troubleshooting page](Troubleshooting)**.

```
