---
# 🔘 Push Button Input

Reads a push button using an internal pull-up resistor.

![Push Button](https://github.com/RoboticGen/obo-play-sdk/blob/main/IMG/415965374-8b8864ee-6687-4e04-943f-85e77f092e3b.png)

## 📜 Code:
```python
import machine
import time

# Configure GPIO4 as input with an internal pull-up
button_pin = machine.Pin(4, machine.Pin.IN, machine.Pin.PULL_UP)

while True:
    button_state = button_pin.value()
    if button_state == 0:
        print("Button Pressed!")
    else:
        print("Button Released!")
    time.sleep(0.2)  # check 5 times per second