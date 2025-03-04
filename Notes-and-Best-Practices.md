# 📝 Notes & Best Practices

### ⚡ **MicroPython Best Practices**
- Always use **try-except** blocks for error handling.
- **Save scripts as `main.py`** so they run automatically on boot.

### 🔌 **ESP32 Pin Assignments**
| Feature         | Pin No. |
|----------------|--------|
| **Built-in LED** | 2 |
| **I2C SCL**     | 22 |
| **I2C SDA**     | 21 |

## Notes
- **File Saving**: Replace your "main.py" with the new content ( for ex: blink an LED.py)
- **Pin Assignments**: Adjust pin numbers as needed for your board’s layout or built-in LED.  
- **Timing**: Modify `time.sleep()` calls or loop ranges to speed up or slow down the effects.  
- **Circuit Setup**: Always use current-limiting resistors for LEDs, and wire push buttons or potentiometers correctly (with appropriate pull-ups or pull-downs if needed).  
- **ADC Range**: The ESP32 ADC typically returns values from 0 to 4095 (12-bit resolution). Voltage references can vary; check your board specs.  
- **PWM**: By default in MicroPython, duty cycles range from 0 to 1023 (0–100% duty).


### 🛑 **Safety Tips**
- **Use resistors** when connecting LEDs.
- **Double-check wiring** before powering on.

📜 **[Check Licensing & Contributions →](Licensing-and-Contributions)**
