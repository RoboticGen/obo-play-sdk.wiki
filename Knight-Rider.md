
---

# 🚗 Knight Rider Effect

Lights a series of LEDs in a chase sequence, forward and backward—like the Knight Rider effect.

![Knight Rider](https://github.com/RoboticGen/obo-play-sdk/blob/main/IMG/415965282-19597621-50a8-4881-a2ed-6499a62c536a.png)

## 📜 Code:
```python
import machine
import time

# Choose a set of GPIO pins for the LEDs
led_pins = [machine.Pin(pin_num, machine.Pin.OUT) for pin_num in (12, 13, 14, 15)]
delay = 0.5  # seconds between steps

while True:
    # Move "forward" across the LED array
    for i in range(len(led_pins)):
        led_pins[i].value(1)
        time.sleep(delay)
        led_pins[i].value(0)

    # Move "backward" across the LED array
    for i in reversed(range(len(led_pins))):
        led_pins[i].value(1)
        time.sleep(delay)
        led_pins[i].value(0)
