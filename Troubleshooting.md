# 🛠️ Troubleshooting MicroPython on ESP32

If you encounter issues such as a **"Backend not ready"** warning or the program seems stuck, follow these steps to reset your ESP32.

---

## 🚨 **1. "Backend Not Ready" Error**
If you see a warning message like `"Backend not ready"` in **Thonny**, follow these steps:

### ✅ **Solution:**
- Click the **Stop** button (🔴) in Thonny.
- Press **Ctrl + C** twice in quick succession in the Shell.
- Try running your script again.

---

## 🔌 **2. ESP32 Not Detected in Thonny**
Your ESP32 is not appearing in the **Port Selection**.

### ✅ **Solution:**
1. **Unplug and Replug** the ESP32.
2. Open **Thonny IDE** → Go to **Run → Configure Interpreter**.
3. Set the **Target Port** to the correct **COM port (Windows)** or `/dev/ttyUSBx` (Linux/macOS).
4. If the port still does not appear:
   - **Windows Users:** Install **CP210x/CH340** drivers.
   - **Linux Users:** Run `sudo usermod -a -G dialout $USER` and restart your system.

---

## 🔄 **3. Code Freezes or ESP32 Not Responding**
If your ESP32 stops responding or freezes during execution, you may need to reset it.

### ✅ **Solution:**
- **Press the Reset Button** on the ESP32 board.
- If the device is still stuck:
  - Open **Thonny** and press **Ctrl + C** multiple times in the Shell.
  - If that doesn’t work, unplug and replug the ESP32.

---

## 🔥 **4. Reinstall MicroPython (Optional)**
If none of the above solutions work, **reinstall MicroPython** on your ESP32.

### ✅ **Steps:**
1. Open **Thonny IDE**.
2. Go to **Run → Configure Interpreter**.
3. Click **"Install or Update MicroPython"**.
4. Select **ESP32** as the target device.
5. Click **Install** and wait for the flashing process to complete.

---

## ✅ **Final Steps**
With these steps, you should be able to regain control of your ESP32 and continue using the **OBO-Play SDK**.

🔗 **Still need help? Check out:**  
- [Quick Start Guide](Quick-Start)  
- [Example Codes](Examples)  
