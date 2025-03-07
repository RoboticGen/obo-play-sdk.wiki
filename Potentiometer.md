
---

# 🎚 Potentiometer (Analog Input)

Reads an analog value from a potentiometer using an ADC pin, then prints the raw reading and approximate voltage.

![Potentiometer](https://github.com/RoboticGen/obo-play-sdk/blob/main/IMG/415965422-2824e2a5-90a2-4907-95b2-461286d202ef.png)

## 📜 Code:
```python
import machine
import time

# Configure GPIO34 as an ADC input
pot_pin = machine.ADC(machine.Pin(34))
pot_pin.atten(machine.ADC.ATTN_11DB)  # allows reading up to ~3.3V

while True:
    pot_value = pot_pin.read()  # read 0-4095
    voltage = (pot_value / 4095) * 3.3
    print("Pot Value:", pot_value, "Approx Voltage:", voltage)
    time.sleep(0.5)
