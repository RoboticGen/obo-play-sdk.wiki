
# PIR Motion Detection with OLED and Buzzer

This example demonstrates a simple PIR (Passive Infrared) motion detection setup with an ESP32.  
When motion is detected, it increments a counter, displays the count on an OLED, and momentarily activates a buzzer and LED.

## Hardware Setup

- **ESP32** Development Board  
- **PIR Sensor**:
  - VCC → 5V or 3.3V (depending on sensor requirements)
  - GND → GND
  - OUT → GPIO 27 (as configured in code)  
- **LED** (with a current-limiting resistor, e.g. 220 Ω) → GPIO 13  
- **Buzzer** → GPIO 14  
- **OLED Display** (SSD1306, I2C):
  - SDA → GPIO 21
  - SCL → GPIO 22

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
2. **Motion Detection**:
   - We detect the transition (edge) from `0` to `1` to register a single event.
3. **OLED Display**:
   - The `update_oled()` function clears the screen and draws the updated count each time motion is detected.
4. **LED & Buzzer**:
   - Both are activated briefly (0.5 seconds) to provide an audio-visual alert for each motion event.
5. **Loop**:
   - Continuously checks the PIR sensor state and updates the display and buzzer/LED as needed.

## Troubleshooting

- **Constant HIGH output**: Make sure your PIR sensor isn’t in direct heat or sunlight, which might trigger false positives.  
- **OLED not displaying**: Verify SDA, SCL connections (and your SSD1306’s I2C address if necessary).  
- **No motion detected**: Check the PIR’s power requirements and ensure you give it time to stabilize after powering on.

---

That’s it! With this setup, your ESP32 will detect motion, sound a buzzer, flash an LED, and show a running count on the OLED display.