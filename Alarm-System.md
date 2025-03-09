# Alarm System

![Alarm System](https://github.com/RoboticGen/obo-play-sdk/blob/main/IMG/OBO%20PLAY%20SDK%20Examples.jpg)

## Overview
The Alarm System is a real-time clock-based alarm that allows users to set an alarm using push buttons for hours, minutes, and seconds. The system connects to WiFi and synchronizes time using NTP servers. When the alarm time matches the real-time clock, a buzzer will sound.

## Features
- **WiFi-enabled NTP synchronization** for accurate timekeeping.
- **Three push buttons** to set the alarm time (hour, minute, second).
- **OLED display** to show current time and alarm time in `HH:MM:SS` format.
- **Buzzer activation** when alarm time is reached.
- **Debounce mechanism** for stable button presses.

## Code
```python
from machine import Pin, I2C
import network
import ntptime
import time
import ssd1306

# 🛜 WiFi Configuration (Simulated in Wokwi Web)
SSID = "Wokwi-GUEST"

# ⏰ Time Configurations
NTP_SERVER = "pool.ntp.org"
UTC_OFFSET = 0  # Adjust if needed
UTC_OFFSET_DST = 19800  # IST (UTC+5:30)

# 🎛️ Pin Configuration
BUZZER = Pin(14, Pin.OUT)
PB_HOUR = Pin(32, Pin.IN, Pin.PULL_UP)   # Button for Hour
PB_MIN = Pin(33, Pin.IN, Pin.PULL_UP)    # Button for Minute
PB_SEC = Pin(34, Pin.IN, Pin.PULL_UP)    # Button for Second

# 🖥️ OLED Display Setup
i2c = I2C(0, scl=Pin(22), sda=Pin(21))
oled = ssd1306.SSD1306_I2C(128, 64, i2c)

# 🔔 Alarm Variables (Default Alarm at 00:00:00)
alarm_hour = 0
alarm_minute = 0
alarm_second = 0

# 🕒 Time Variables
hours = minutes = seconds = 0

# 🔌 WiFi Connection for Wokwi (Simulated)
def connect_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(SSID, "")

    print("Connecting to Wokwi WiFi...")
    attempts = 0
    while not wlan.isconnected() and attempts < 10:
        time.sleep(1)
        attempts += 1
        print(f"Attempt {attempts}...")

    if wlan.isconnected():
        print("Connected! IP:", wlan.ifconfig()[0])
        oled.fill(0)
        oled.text("WiFi Connected", 10, 20)
        oled.show()
    else:
        print("WiFi Failed!")
        oled.fill(0)
        oled.text("WiFi Failed!", 10, 20)
        oled.show()
        time.sleep(2)

# ⏳ Sync Time with NTP Server (Retry if fails)
def sync_time():
    try:
        print("Syncing time...")
        ntptime.settime()
        print("Time Synced!")
    except:
        print("NTP Sync Failed! Retrying in 5s...")
        time.sleep(5)
        sync_time()  # Retry indefinitely

# 📆 Get Current Time
def get_current_time():
    global hours, minutes, seconds
    current_time = time.localtime(time.time() + UTC_OFFSET_DST)
    hours = current_time[3]
    minutes = current_time[4]
    seconds = current_time[5]

# 🖥️ Update OLED Display (Show Alarm Time in HH:MM:SS Format)
def update_display():
    oled.fill(0)
    oled.text(f"Time: {hours:02}:{minutes:02}:{seconds:02}", 10, 10)
    oled.text(f"Alarm: {alarm_hour:02}:{alarm_minute:02}:{alarm_second:02}", 10, 30)
    oled.show()

# 🔔 Check & Trigger Alarm
def check_alarm():
    if (hours == alarm_hour and minutes == alarm_minute and seconds == alarm_second):
        BUZZER.value(1)
        time.sleep(1) 
    else:
        BUZZER.value(0)

# 🎛️ Button Handlers for Direct Alarm Setting
def check_buttons():
    global alarm_hour, alarm_minute, alarm_second

    if PB_HOUR.value() == 0:  # Increment Hour
        alarm_hour = (alarm_hour + 1) % 24
        print(f"Alarm Hour Set: {alarm_hour:02}")
        update_display()  # Update OLED instantly
        time.sleep(0.3)  # Debounce

    if PB_MIN.value() == 0:  # Increment Minute
        alarm_minute = (alarm_minute + 1) % 60
        print(f"Alarm Minute Set: {alarm_minute:02}")
        update_display()  # Update OLED instantly
        time.sleep(0.3)  # Debounce

    if PB_SEC.value() == 0:  # Increment Second
        alarm_second = (alarm_second + 1) % 60
        print(f"Alarm Second Set: {alarm_second:02}")
        update_display()  # Update OLED instantly
        time.sleep(0.3)  # Debounce

# 🔁 Main Loop
connect_wifi()
sync_time()

while True:
    get_current_time()
    check_buttons()  # Check for button presses
    check_alarm()  # Activate buzzer if alarm matches
    update_display()  # Update OLED screen
    time.sleep(0.1)  # Reduce delay for faster response
```

## How It Works
1. **Connects to WiFi** and synchronizes time using NTP servers.  
2. **Displays real-time clock (HH:MM:SS)** and alarm time on an OLED display.  
3. **Allows setting the alarm time** using three push buttons (hour, minute, second).  
4. **Checks every second** if the alarm time matches the current time.  
5. **Triggers a buzzer sound** when the alarm is reached.  

## Requirements
- **ESP32 Development Board**
- **OLED Display (SSD1306, I2C)**
- **3 Push Buttons (Hour, Minute, Second)**
- **Buzzer (Connected to GPIO 14)**

## Future Improvements
- Add a **real-time clock module (RTC)** for offline timekeeping.
- Implement **custom alarm sounds** using PWM for better notifications.
- Add an **alarm disable button** for user convenience.

🚀 Now your **Alarm System** is fully functional! Let us know if you need any updates. 😊
