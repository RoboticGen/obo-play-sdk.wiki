
---


# 🎛 LED Fade with PWM

Uses PWM to fade an LED in and out by varying the duty cycle on a GPIO pin.

![LED Fade](https://github.com/RoboticGen/obo-play-sdk/blob/main/IMG/415965532-6718ed99-dedf-451a-8033-04fd1cc13f75.png)

## 📜 Code:
```python
import machine
import time

# Configure PWM on GPIO15, 5000 Hz frequency
led_pin = machine.Pin(15)
pwm = machine.PWM(led_pin, freq=5000)

while True:
    # Fade up
    for duty_cycle in range(0, 1024, 8):  # from 0 to 1023 in steps
        pwm.duty(duty_cycle)
        time.sleep(0.01)
    # Fade down
    for duty_cycle in range(1023, -1, -8):
        pwm.duty(duty_cycle)
        time.sleep(0.01)
