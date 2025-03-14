

---


# PIR Motion Detection with OLED and Buzzer

This example demonstrates a simple PIR (Passive Infrared) motion detection setup with an ESP32.  
When motion is detected, it increments a counter, displays the count on an OLED, and momentarily activates a buzzer and LED.

## Hardware Setup

- **ESP32** Development Board  
- **PIR Sensor**:
  - VCC → 5V or 3.3V (depending on sensor requirements)
  - GND → GND
  - OUT → GPIO 27 (as configured in code)  
  - **Adjusting PIR**: Most PIR modules have two small potentiometers (tiny “screws”) to configure:
    - **Sensitivity** (how easily motion is detected)  
    - **Time** (how long the output stays high after detection)  
  - Turn these screws slowly and test to find your preferred setting.
- **LED** (with a current-limiting resistor, e.g. 220 Ω) → GPIO 13  
- **Buzzer** → GPIO 14  
- **OLED Display** (SSD1306, I2C):
  - SDA → GPIO 21
  - SCL → GPIO 22
https://github.com/RoboticGen/obo-play-sdk/blob/main/IMG/OBO%20PLAY%20SDK%20Examples%20(1).jpg
## Code

```python
from machine import Pin, I2C
import time
import ssd1306

# Initialize Pins, OLED, etc.
i2c = I2C(0, scl=Pin(22), sda=Pin(21))
oled = ssd1306.SSD1306_I2C(128, 64, i2c)

pir_sensor_pin = 27
pir_sensor = Pin(pir_sensor_pin, Pin.IN, Pin.PULL_DOWN)

led_pin = 13
led = Pin(led_pin, Pin.OUT)

buzzer_pin = 14
buzzer = Pin(buzzer_pin, Pin.OUT)

motion_count = 0

def update_oled(count):
    oled.fill(0)  # Clear the display
    oled.text("Motion Detected!", 0, 0)
    oled.text("Motion Count:", 0, 16)
    oled.text(str(count), 110, 16)
    oled.show()

previous_state = pir_sensor.value()

while True:
    current_state = pir_sensor.value()
    
    # Detect rising edge (0 -> 1)
    if current_state == 1 and previous_state == 0:
        motion_count += 1
        update_oled(motion_count)
        led.value(1)
        buzzer.value(1)
        time.sleep(0.5)  # Buzzer/LED ON time
        led.value(0)
        buzzer.value(0)
    
    previous_state = current_state
    time.sleep(0.1)
```

## How It Works

1. **PIR Sensor**:
   - Outputs HIGH (`1`) when motion is detected and LOW (`0`) otherwise.  
   - Adjust the PIR sensor’s sensitivity and trigger duration using the small screws if you’re getting false positives or need a longer detection period.
2. **Motion Detection**:
   - The code checks for a rising edge from `0` to `1` to register a single event.
3. **OLED Display**:
   - The `update_oled()` function clears the screen and draws the updated motion count each time motion is detected.
4. **LED & Buzzer**:
   - Both activate briefly (0.5 seconds) as an audio-visual alert for each motion event.
5. **Loop**:
   - Continuously polls the PIR sensor, updates the OLED, and triggers the buzzer/LED as needed.

## Troubleshooting

- **Constant HIGH output**: Ensure the PIR sensor is not directly exposed to heat or strong IR sources (e.g., sunlight). You can also lower the sensitivity using the adjustment screw.  
- **OLED not displaying**: Verify **SDA** and **SCL** wiring and confirm the **I2C address** of your SSD1306.  
- **No motion detected**: Check the PIR’s power requirements and allow time (often 30–60 seconds) for the PIR sensor to stabilize after powering up. Adjust the sensitivity if detection is unreliable.

---

That’s it! With this setup, your ESP32 detects motion, sounds a buzzer, flashes an LED, and updates the OLED display with a running motion count. Adjust the **screws** on the PIR sensor for precise tuning of sensitivity and trigger duration. Enjoy experimenting!
