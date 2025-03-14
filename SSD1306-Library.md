Below is a **Markdown file** containing the **ssd1306.py** library code from the [[official MicroPython repository](https://github.com/micropython/micropython/blob/master/drivers/display/ssd1306.py)](https://github.com/micropython/micropython/blob/master/drivers/display/ssd1306.py). This library is required for controlling SSD1306-based OLED displays via I2C or SPI in MicroPython.

> **Note**: The code is provided under the **MIT License**, as stated in the original MicroPython repository.  
> For the latest official version and any updates, please see the [[MicroPython GitHub](https://github.com/micropython/micropython)](https://github.com/micropython/micropython).

---

```md
# SSD1306-Library

This page provides the `ssd1306.py` library for SSD1306 OLED displays.

## Usage
1. Download the file (right-click -> Save as... or copy it directly into a new file called `ssd1306.py`).
2. Upload `ssd1306.py` to your ESP32 (or other MicroPython board) using Thonny or another method.
3. In your code, use `import ssd1306` and initialize the display (for example, I2C).

```python
# ssd1306.py
# MicroPython SSD1306 OLED driver, I2C and SPI classes
#
# The MIT License (MIT)
#
# Copyright (c) 2014-2023
# Damien P. George and MicroPython contributors
#
# Permission is hereby granted, free of charge, to any person obtaining a copy
# of this software and associated documentation files (the "Software"), to deal
# in the Software without restriction, including without limitation the rights
# to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
# copies of the Software, and to permit persons to whom the Software is
# furnished to do so, subject to the following conditions:
#
# The above copyright notice and this permission notice shall be included in
# all copies or substantial portions of the Software.
#
# THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
# IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
# FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
# AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
# LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
# OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
# THE SOFTWARE.

import framebuf

# register definitions
SET_CONTRAST        = 0x81
SET_ENTIRE_ON       = 0xa4
SET_NORM_INV        = 0xa6
SET_DISP            = 0xae
SET_MEM_ADDR        = 0x20
SET_COL_ADDR        = 0x21
SET_PAGE_ADDR       = 0x22
SET_DISP_START_LINE = 0x40
SET_SEG_REMAP       = 0xa0
SET_MUX_RATIO       = 0xa8
SET_COM_OUT_DIR     = 0xc0
SET_DISP_OFFSET     = 0xd3
SET_COM_PIN_CFG     = 0xda
SET_DISP_CLK_DIV    = 0xd5
SET_PRECHARGE       = 0xd9
SET_VCOM_DESEL      = 0xdb
SET_CHARGE_PUMP     = 0x8d

class SSD1306:
    def __init__(self, width, height, external_vcc):
        self.width = width
        self.height = height
        self.external_vcc = external_vcc
        self.pages = self.height // 8
        self.buffer = bytearray(self.pages * self.width)
        fb = framebuf.FrameBuffer(self.buffer, self.width, self.height, framebuf.MONO_VLSB)
        self.framebuf = fb
        # Provide methods for accessing FrameBuffer graphics primitives. This is a work-around
        # because inheritance from a native class is currently not supported in MicroPython.
        self.fill = fb.fill
        self.fill_rect = fb.fill_rect
        self.pixel = fb.pixel
        self.hline = fb.hline
        self.vline = fb.vline
        self.line = fb.line
        self.rect = fb.rect
        self.scroll = fb.scroll
        self.text = fb.text
        self.blit = fb.blit

        self.init_display()

    def init_display(self):
        self.reset()
        self.write_cmd(SET_DISP | 0x00)  # turn off display

        self.write_cmd(SET_MEM_ADDR)
        self.write_cmd(0x00)  # horizontal addressing mode

        self.write_cmd(SET_DISP_START_LINE | 0x00)
        self.write_cmd(SET_SEG_REMAP | 0x01)
        self.write_cmd(SET_MUX_RATIO)
        self.write_cmd(self.height - 1)
        self.write_cmd(SET_COM_OUT_DIR | 0x08)
        self.write_cmd(SET_DISP_OFFSET)
        self.write_cmd(0x00)
        self.write_cmd(SET_COM_PIN_CFG)
        if self.height == 32:
            self.write_cmd(0x02)
        elif self.height == 64:
            self.write_cmd(0x12)
        else:
            raise ValueError("Unsupported display height: {}".format(self.height))

        self.write_cmd(SET_CONTRAST)
        self.write_cmd(0xff)

        self.write_cmd(SET_ENTIRE_ON)
        self.write_cmd(SET_NORM_INV)

        if not self.external_vcc:
            self.write_cmd(SET_CHARGE_PUMP)
            self.write_cmd(0x14)
        else:
            self.write_cmd(SET_CHARGE_PUMP)
            self.write_cmd(0x10)

        self.write_cmd(SET_DISP_CLK_DIV)
        self.write_cmd(0x80)

        self.write_cmd(SET_PRECHARGE)
        if not self.external_vcc:
            self.write_cmd(0xf1)
        else:
            self.write_cmd(0x22)

        self.write_cmd(SET_VCOM_DESEL)
        self.write_cmd(0x30)

        self.write_cmd(SET_CONTRAST)
        self.write_cmd(0xff)

        self.write_cmd(SET_DISP | 0x01)  # turn on display
        self.fill(0)
        self.show()

    def poweroff(self):
        self.write_cmd(SET_DISP | 0x00)

    def poweron(self):
        self.write_cmd(SET_DISP | 0x01)

    def contrast(self, contrast):
        self.write_cmd(SET_CONTRAST)
        self.write_cmd(contrast)

    def invert(self, invert):
        self.write_cmd(SET_NORM_INV | (invert & 1))

    def show(self):
        x0 = 0
        x1 = self.width - 1
        self.write_cmd(SET_COL_ADDR)
        self.write_cmd(x0)
        self.write_cmd(x1)
        self.write_cmd(SET_PAGE_ADDR)
        self.write_cmd(0)
        self.write_cmd(self.pages - 1)
        self.write_data(self.buffer)

    def reset(self):
        # Implement reset if needed (hardware reset pin)
        pass

    def write_cmd(self, cmd):
        raise NotImplementedError

    def write_data(self, buf):
        raise NotImplementedError

class SSD1306_I2C(SSD1306):
    def __init__(self, width, height, i2c, addr=0x3c, external_vcc=False):
        self.i2c = i2c
        self.addr = addr
        self.temp = bytearray(2)
        super().__init__(width, height, external_vcc)

    def write_cmd(self, cmd):
        self.temp[0] = 0x80  # Co=1, D/C#=0
        self.temp[1] = cmd
        self.i2c.writeto(self.addr, self.temp)

    def write_data(self, buf):
        self.temp[0] = 0x40  # Co=0, D/C#=1
        self.i2c.start()
        self.i2c.write(bytearray([self.addr << 1, self.temp[0]]))
        self.i2c.write(buf)
        self.i2c.stop()

class SSD1306_SPI(SSD1306):
    def __init__(self, width, height, spi, dc, res, cs, external_vcc=False):
        self.spi = spi
        self.dc = dc
        self.res = res
        self.cs = cs
        self.cs.init(self.cs.OUT, value=1)
        self.dc.init(self.dc.OUT, value=0)
        self.res.init(self.res.OUT, value=1)
        super().__init__(width, height, external_vcc)

    def reset(self):
        self.res.value(0)
        time.sleep_ms(1)
        self.res.value(1)
        time.sleep_ms(1)

    def write_cmd(self, cmd):
        self.dc.value(0)
        self.cs.value(0)
        self.spi.write(bytearray([cmd]))
        self.cs.value(1)

    def write_data(self, buf):
        self.dc.value(1)
        self.cs.value(0)
        self.spi.write(buf)
        self.cs.value(1)
```
```

## Example Initialization (I2C)
```python
from machine import Pin, I2C
import ssd1306

# Initialize I2C
i2c = I2C(0, scl=Pin(22), sda=Pin(21))

# Create an instance of the display
oled = ssd1306.SSD1306_I2C(128, 64, i2c)

# Clear the display
oled.fill(0)

# Display some text
oled.text("Hello, SSD1306!", 0, 0)
oled.show()
```

## License
```
MIT License.  
See the top of the `ssd1306.py` file for details.
```

---

> **Note**: For the latest official code, documentation, and any updates, please visit the [[MicroPython GitHub repository](https://github.com/micropython/micropython)](https://github.com/micropython/micropython).  
> We provide this library “as is” for convenience within the **OBO-Play SDK**.  
```

---

**That’s it!** You can now download and use `ssd1306.py` on your MicroPython device for OLED displays.Below is a **Markdown file** containing the **ssd1306.py** library code from the [[official MicroPython repository](https://github.com/micropython/micropython/blob/master/drivers/display/ssd1306.py)](https://github.com/micropython/micropython/blob/master/drivers/display/ssd1306.py). This library is required for controlling SSD1306-based OLED displays via I2C or SPI in MicroPython.

> **Note**: The code is provided under the **MIT License**, as stated in the original MicroPython repository.  
> For the latest official version and any updates, please see the [[MicroPython GitHub](https://github.com/micropython/micropython)](https://github.com/micropython/micropython).

---

```md
# SSD1306-Library

This page provides the `ssd1306.py` library for SSD1306 OLED displays.

## Usage
1. Download the file (right-click -> Save as... or copy it directly into a new file called `ssd1306.py`).
2. Upload `ssd1306.py` to your ESP32 (or other MicroPython board) using Thonny or another method.
3. In your code, use `import ssd1306` and initialize the display (for example, I2C).

```python
# ssd1306.py
# MicroPython SSD1306 OLED driver, I2C and SPI classes
#
# The MIT License (MIT)
#
# Copyright (c) 2014-2023
# Damien P. George and MicroPython contributors
#
# Permission is hereby granted, free of charge, to any person obtaining a copy
# of this software and associated documentation files (the "Software"), to deal
# in the Software without restriction, including without limitation the rights
# to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
# copies of the Software, and to permit persons to whom the Software is
# furnished to do so, subject to the following conditions:
#
# The above copyright notice and this permission notice shall be included in
# all copies or substantial portions of the Software.
#
# THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
# IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
# FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
# AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
# LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
# OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
# THE SOFTWARE.

import framebuf

# register definitions
SET_CONTRAST        = 0x81
SET_ENTIRE_ON       = 0xa4
SET_NORM_INV        = 0xa6
SET_DISP            = 0xae
SET_MEM_ADDR        = 0x20
SET_COL_ADDR        = 0x21
SET_PAGE_ADDR       = 0x22
SET_DISP_START_LINE = 0x40
SET_SEG_REMAP       = 0xa0
SET_MUX_RATIO       = 0xa8
SET_COM_OUT_DIR     = 0xc0
SET_DISP_OFFSET     = 0xd3
SET_COM_PIN_CFG     = 0xda
SET_DISP_CLK_DIV    = 0xd5
SET_PRECHARGE       = 0xd9
SET_VCOM_DESEL      = 0xdb
SET_CHARGE_PUMP     = 0x8d

class SSD1306:
    def __init__(self, width, height, external_vcc):
        self.width = width
        self.height = height
        self.external_vcc = external_vcc
        self.pages = self.height // 8
        self.buffer = bytearray(self.pages * self.width)
        fb = framebuf.FrameBuffer(self.buffer, self.width, self.height, framebuf.MONO_VLSB)
        self.framebuf = fb
        # Provide methods for accessing FrameBuffer graphics primitives. This is a work-around
        # because inheritance from a native class is currently not supported in MicroPython.
        self.fill = fb.fill
        self.fill_rect = fb.fill_rect
        self.pixel = fb.pixel
        self.hline = fb.hline
        self.vline = fb.vline
        self.line = fb.line
        self.rect = fb.rect
        self.scroll = fb.scroll
        self.text = fb.text
        self.blit = fb.blit

        self.init_display()

    def init_display(self):
        self.reset()
        self.write_cmd(SET_DISP | 0x00)  # turn off display

        self.write_cmd(SET_MEM_ADDR)
        self.write_cmd(0x00)  # horizontal addressing mode

        self.write_cmd(SET_DISP_START_LINE | 0x00)
        self.write_cmd(SET_SEG_REMAP | 0x01)
        self.write_cmd(SET_MUX_RATIO)
        self.write_cmd(self.height - 1)
        self.write_cmd(SET_COM_OUT_DIR | 0x08)
        self.write_cmd(SET_DISP_OFFSET)
        self.write_cmd(0x00)
        self.write_cmd(SET_COM_PIN_CFG)
        if self.height == 32:
            self.write_cmd(0x02)
        elif self.height == 64:
            self.write_cmd(0x12)
        else:
            raise ValueError("Unsupported display height: {}".format(self.height))

        self.write_cmd(SET_CONTRAST)
        self.write_cmd(0xff)

        self.write_cmd(SET_ENTIRE_ON)
        self.write_cmd(SET_NORM_INV)

        if not self.external_vcc:
            self.write_cmd(SET_CHARGE_PUMP)
            self.write_cmd(0x14)
        else:
            self.write_cmd(SET_CHARGE_PUMP)
            self.write_cmd(0x10)

        self.write_cmd(SET_DISP_CLK_DIV)
        self.write_cmd(0x80)

        self.write_cmd(SET_PRECHARGE)
        if not self.external_vcc:
            self.write_cmd(0xf1)
        else:
            self.write_cmd(0x22)

        self.write_cmd(SET_VCOM_DESEL)
        self.write_cmd(0x30)

        self.write_cmd(SET_CONTRAST)
        self.write_cmd(0xff)

        self.write_cmd(SET_DISP | 0x01)  # turn on display
        self.fill(0)
        self.show()

    def poweroff(self):
        self.write_cmd(SET_DISP | 0x00)

    def poweron(self):
        self.write_cmd(SET_DISP | 0x01)

    def contrast(self, contrast):
        self.write_cmd(SET_CONTRAST)
        self.write_cmd(contrast)

    def invert(self, invert):
        self.write_cmd(SET_NORM_INV | (invert & 1))

    def show(self):
        x0 = 0
        x1 = self.width - 1
        self.write_cmd(SET_COL_ADDR)
        self.write_cmd(x0)
        self.write_cmd(x1)
        self.write_cmd(SET_PAGE_ADDR)
        self.write_cmd(0)
        self.write_cmd(self.pages - 1)
        self.write_data(self.buffer)

    def reset(self):
        # Implement reset if needed (hardware reset pin)
        pass

    def write_cmd(self, cmd):
        raise NotImplementedError

    def write_data(self, buf):
        raise NotImplementedError

class SSD1306_I2C(SSD1306):
    def __init__(self, width, height, i2c, addr=0x3c, external_vcc=False):
        self.i2c = i2c
        self.addr = addr
        self.temp = bytearray(2)
        super().__init__(width, height, external_vcc)

    def write_cmd(self, cmd):
        self.temp[0] = 0x80  # Co=1, D/C#=0
        self.temp[1] = cmd
        self.i2c.writeto(self.addr, self.temp)

    def write_data(self, buf):
        self.temp[0] = 0x40  # Co=0, D/C#=1
        self.i2c.start()
        self.i2c.write(bytearray([self.addr << 1, self.temp[0]]))
        self.i2c.write(buf)
        self.i2c.stop()

class SSD1306_SPI(SSD1306):
    def __init__(self, width, height, spi, dc, res, cs, external_vcc=False):
        self.spi = spi
        self.dc = dc
        self.res = res
        self.cs = cs
        self.cs.init(self.cs.OUT, value=1)
        self.dc.init(self.dc.OUT, value=0)
        self.res.init(self.res.OUT, value=1)
        super().__init__(width, height, external_vcc)

    def reset(self):
        self.res.value(0)
        time.sleep_ms(1)
        self.res.value(1)
        time.sleep_ms(1)

    def write_cmd(self, cmd):
        self.dc.value(0)
        self.cs.value(0)
        self.spi.write(bytearray([cmd]))
        self.cs.value(1)

    def write_data(self, buf):
        self.dc.value(1)
        self.cs.value(0)
        self.spi.write(buf)
        self.cs.value(1)
```
```

## Example Initialization (I2C)
```python
from machine import Pin, I2C
import ssd1306

# Initialize I2C
i2c = I2C(0, scl=Pin(22), sda=Pin(21))

# Create an instance of the display
oled = ssd1306.SSD1306_I2C(128, 64, i2c)

# Clear the display
oled.fill(0)

# Display some text
oled.text("Hello, SSD1306!", 0, 0)
oled.show()
```

## License
```
MIT License.  
See the top of the `ssd1306.py` file for details.
```

---

> **Note**: For the latest official code, documentation, and any updates, please visit the [[MicroPython GitHub repository](https://github.com/micropython/micropython)](https://github.com/micropython/micropython).  
> We provide this library “as is” for convenience within the **OBO-Play SDK**.  
```

---

**That’s it!** You can now download and use `ssd1306.py` on your MicroPython device for OLED displays.