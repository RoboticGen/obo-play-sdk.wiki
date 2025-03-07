# 💡 Blink an LED

Toggles an LED on and off at 1-second intervals, demonstrating a simple digital output.

![Blink an LED](https://github.com/RoboticGen/obo-play-sdk/blob/main/IMG/415965245-3081c151-39a7-4ece-959b-c5b6539313c8.png)

## 📜 Code:
```python
import machine
import time

# Configure GPIO2 as an output
led_pin = machine.Pin(2, machine.Pin.OUT)

while True:
    led_pin.value(1)  # LED ON
    time.sleep(1)
    led_pin.value(0)  # LED OFF  
    time.sleep(1)
