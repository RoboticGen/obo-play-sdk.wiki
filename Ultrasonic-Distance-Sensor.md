# Ultrasonic Distance Measurement with OLED Display

This example demonstrates how to use an HC-SR04 ultrasonic sensor with an ESP32 to measure distances. The distance readings are displayed on an OLED screen and an LED brightness changes based on how close an object is to the sensor.

## Hardware Setup

- **HC-SR04 Ultrasonic Sensor**:
  - VCC → 5V
  - GND → GND
  - TRIG → GPIO 25
  - ECHO → GPIO 26 (Note: The ECHO pin outputs 5V, so a voltage divider is recommended)
  
- **Voltage Divider for ECHO pin** (recommended):
  - Connect a 1kΩ and 2kΩ resistor in series between ECHO and GND
  - Connect the ESP32 GPIO 26 to the point between the two resistors

- **LED** (with a 220Ω current-limiting resistor) → GPIO 13 (PWM enabled)

- **OLED Display** (SSD1306, I2C):
  - SDA → GPIO 21
  - SCL → GPIO 22
  - VCC → 3.3V
  - GND → GND

![PIR Motion Detector](https://github.com/RoboticGen/obo-play-sdk/blob/main/IMG/OBO%20PLAY%20SDK%20Examples%20.png)


## Code

```python
from machine import Pin, I2C, PWM, time_pulse_us
import time
import ssd1306

# Initialize I2C and OLED display
i2c = I2C(0, scl=Pin(22), sda=Pin(21), freq=400000)  # Added explicit frequency
# Add a small delay to allow I2C device to initialize
time.sleep(0.1)

# Try with explicit address - common values are 0x3C or 0x3D
try:
    devices = i2c.scan()
    if devices:
        oled_addr = devices[0]
        print(f"Found I2C device at address: 0x{oled_addr:02x}")
    else:
        oled_addr = 0x3C  # Default address
        print("No I2C devices found, using default address")
    
    oled = ssd1306.SSD1306_I2C(128, 64, i2c, addr=oled_addr)
    print("OLED initialized successfully")
except Exception as e:
    print(f"OLED initialization error: {e}")
    # Create a dummy OLED object in case of failure
    class DummyOLED:
        def fill(self, *args): pass
        def text(self, *args): pass
        def show(self): pass
    oled = DummyOLED()

# Initialize ultrasonic sensor pins
trigger = Pin(25, Pin.OUT)
echo = Pin(26, Pin.IN)

# Initialize LED with PWM for brightness control
led_pin = 13
led_pwm = PWM(Pin(led_pin))
led_pwm.freq(1000)  # Set PWM frequency to 1 kHz

# Function to measure distance
def measure_distance():
    # Send 10µs pulse to trigger
    trigger.value(0)
    time.sleep_us(2)
    trigger.value(1)
    time.sleep_us(10)
    trigger.value(0)
    
    # Measure the time for echo
    try:
        duration = time_pulse_us(echo, 1, 30000)  # 30ms timeout (approx 5m)
        
        # Calculate distance in cm (speed of sound = 343m/s)
        if duration > 0:
            distance = (duration * 0.0343) / 2
            return distance
        else:
            return None
    except Exception as e:
        print(f"Error measuring distance: {e}")
        return None

# Function to update OLED display
def update_display(distance):
    try:
        oled.fill(0)  # Clear the display
        oled.text("Distance Sensor", 0, 0)
        oled.text("----------------", 0, 10)
        
        if distance is not None:
            # Format distance to 1 decimal place
            distance_str = "{:.1f}".format(distance)
            oled.text("Distance:", 0, 30)
            oled.text(distance_str + " cm", 30, 45)
            # Also print to console for debugging
            print(f"Distance: {distance_str} cm")
        else:
            oled.text("Out of range", 0, 30)
            print("Distance: Out of range")
            
        oled.show()
    except Exception as e:
        print(f"Display update error: {e}")

# Main loop
print("Starting ultrasonic sensor loop")
while True:
    try:
        # Measure distance
        distance = measure_distance()
        
        # Update display
        update_display(distance)
        
        # Adjust LED brightness based on distance
        if distance is not None and distance <= 400:
            # Map distance (0-400cm) to PWM duty cycle (1023-0)
            # Closer objects = brighter LED
            brightness = max(0, 1023 - int(distance * 10.23/4))
            led_pwm.duty(brightness)
        else:
            # Turn off LED if distance is too large or invalid
            led_pwm.duty(0)
        
        # Small delay before next measurement
        time.sleep(0.1)
    except Exception as e:
        print(f"Loop error: {e}")
        time.sleep(1)  # Longer delay on error
```

## How It Works

1. **Ultrasonic Sensor**:
   - The HC-SR04 works by sending an ultrasonic pulse and measuring how long it takes for the echo to return.
   - The trigger pin initiates the measurement with a 10µs pulse.
   - The echo pin goes HIGH for a duration proportional to the distance.

2. **Distance Calculation**:
   - The `time_pulse_us()` function measures the duration the echo pin stays HIGH.
   - The distance is calculated using the speed of sound (343 m/s), accounting for the round trip (divide by 2).

3. **OLED Display**:
   - The distance is displayed on the OLED screen with one decimal place of precision.
   - If the measurement is out of range or invalid, "Out of range" is displayed.

4. **LED Feedback**:
   - The LED brightness is inversely proportional to the measured distance.
   - Closer objects make the LED brighter, providing visual feedback.
   - The PWM duty cycle is mapped from the distance (0-400cm → 1023-0).

## Troubleshooting

- **Inaccurate Readings**: Ultrasonic sensors work best with flat surfaces perpendicular to the sensor. Irregular shapes or soft materials might absorb sound waves or cause deflection.

- **Voltage Divider**: The ECHO pin outputs 5V signals which exceed the ESP32's 3.3V input limit. A voltage divider (1kΩ and 2kΩ resistors) protects your ESP32.

- **Range Issues**: HC-SR04 typically works best between 2cm and 400cm. Readings outside this range may be unreliable.

- **OLED Not Displaying**: Verify the I2C connections (SDA and SCL) and make sure the display's address matches your code.

- **Noise in Readings**: Add a small capacitor (0.1µF) between VCC and GND of the ultrasonic sensor to reduce power supply noise.

This project demonstrates distance sensing using ultrasonics with your ESP32. The distance is conveniently displayed on an OLED screen, and the LED brightness provides an intuitive indication of proximity. Try placing different objects at various distances to see how the sensor responds!