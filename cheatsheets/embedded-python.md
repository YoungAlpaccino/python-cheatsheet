# Embedded Python Cheatsheet

Where Python meets hardware: **MicroPython/CircuitPython** on microcontrollers, and
**full Python on a Raspberry Pi**. Plus the protocols (GPIO, I2C, SPI, UART) you'll wire up.

---

## Which Python runs where?

| Platform | Runtime | Best for |
|---|---|---|
| **Raspberry Pi** (Linux SBC) | Full CPython | Projects needing the full ecosystem, cameras, networking |
| **ESP32 / Pico / STM32** | **MicroPython** | Cheap, low-power microcontrollers; Wi-Fi (ESP32) |
| **Adafruit boards** | **CircuitPython** | Beginner-friendly; board appears as a USB drive |
| **Tiny / hard-realtime** | C/C++ (not Python) | When you need µs timing or kilobytes of RAM |

> Rule of thumb: **Raspberry Pi = full Python**. **Microcontroller = MicroPython/CircuitPython**
> (a slim Python that runs on the bare metal, no OS).

---

## MicroPython quickstart (ESP32 / Raspberry Pi Pico)

Flash the firmware, then talk to the board's REPL over USB.

```bash
pip install esptool mpremote          # tooling on your PC
# Flash (ESP32 example):
esptool.py --port COM3 erase_flash
esptool.py --port COM3 write_flash 0x1000 esp32-firmware.bin
mpremote                              # open the live REPL on the board
mpremote cp main.py :                 # copy a file onto the board
```

`main.py` runs automatically on boot. `boot.py` runs first (use for setup/Wi-Fi).

---

## GPIO — digital in/out

### MicroPython

```python
from machine import Pin
import time

led    = Pin(2, Pin.OUT)              # onboard LED on many ESP32s
button = Pin(0, Pin.IN, Pin.PULL_UP)  # pull-up: reads 1 idle, 0 pressed

while True:
    led.value(not button.value())     # LED on while button held
    time.sleep_ms(50)
```

### Raspberry Pi (full Python — use gpiozero, it's the friendliest)

```python
from gpiozero import LED, Button
from signal import pause

led = LED(17)            # BCM pin numbering
button = Button(2)

button.when_pressed  = led.on
button.when_released = led.off
pause()                  # keep the program alive for events
```

---

## PWM — dimming, motors, servos

```python
from machine import Pin, PWM

pwm = PWM(Pin(2))
pwm.freq(1000)           # 1 kHz
pwm.duty_u16(32768)      # 50% brightness (0–65535 on most ports)
```

Servos want ~50 Hz; map your angle to a duty cycle. On a Pi, `gpiozero.PWMLED` /
`gpiozero.Servo` wrap this for you.

---

## Reading sensors

### Analog (ADC) — e.g. a potentiometer or LDR

```python
from machine import ADC, Pin
adc = ADC(Pin(34))               # ESP32 ADC-capable pin
raw = adc.read_u16()             # 0–65535
voltage = raw / 65535 * 3.3
```

> Note: the Raspberry Pi has **no analog input** — add an external ADC (e.g. MCP3008 over SPI).

### I2C — most digital sensors (temperature, IMU, OLED)

```python
from machine import I2C, Pin
i2c = I2C(0, scl=Pin(22), sda=Pin(21), freq=400_000)
print(i2c.scan())                # list device addresses on the bus
data = i2c.readfrom_mem(0x76, 0xF7, 8)    # read 8 bytes from a register
```

### SPI — fast peripherals (displays, SD cards, ADCs)

```python
from machine import SPI, Pin
spi = SPI(1, baudrate=10_000_000, sck=Pin(18), mosi=Pin(23), miso=Pin(19))
cs = Pin(5, Pin.OUT)
cs.value(0); spi.write(b"\x01"); resp = spi.read(2); cs.value(1)
```

---

## UART / Serial (GPS, modems, board-to-board)

```python
from machine import UART
uart = UART(1, baudrate=9600, tx=Pin(17), rx=Pin(16))
uart.write(b"AT\r\n")
if uart.any():
    print(uart.read())
```

From a PC talking to any serial device, use **pyserial**:

```python
import serial                      # pip install pyserial
ser = serial.Serial("COM3", 115200, timeout=1)
ser.write(b"hello\n")
print(ser.readline())
```

---

## Wi-Fi on the ESP32 (MicroPython)

```python
import network, time
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect("SSID", "password")
while not wlan.isconnected():
    time.sleep(0.5)
print("IP:", wlan.ifconfig()[0])
```

From here you can use `urequests` (HTTP) or `umqtt` (MQTT) to push sensor data to the cloud —
the foundation of most IoT projects.

---

## Timing & power

```python
import time
time.sleep(1)            # seconds
time.sleep_ms(500)       # MicroPython: milliseconds
time.sleep_us(50)        # microseconds
t = time.ticks_ms()      # monotonic ms counter
time.ticks_diff(time.ticks_ms(), t)    # safe elapsed time (handles rollover)

# Deep sleep to save battery (ESP32)
import machine
machine.deepsleep(60_000)   # sleep 60s, then reboot from scratch
```

For non-blocking timing, avoid `sleep` in loops — track `ticks_ms()` and act when enough time
has passed, so the CPU stays responsive.

---

## Gotchas specific to embedded

- **RAM is tiny.** No giant lists; stream data, use `bytearray`, and `import gc; gc.collect()`.
- **Not all CPython libs exist.** MicroPython ships slim variants (`utime`, `ujson`, `urequests`).
- **Pin numbering differs** — BCM vs board vs GPIO labels. Check your board's pinout diagram.
- **3.3V logic** on most boards; feeding 5V to a GPIO can fry it. Use level shifters.
- **Blocking code blocks everything** (no OS). Keep loops short or use `uasyncio`.
- **Brown-outs:** motors/LEDs drawing current can reset the board — use a proper power supply.

---

## Further reading

- [MicroPython docs](https://docs.micropython.org)
- [CircuitPython / Adafruit Learn](https://learn.adafruit.com)
- [gpiozero docs](https://gpiozero.readthedocs.io) (Raspberry Pi)
- [pyserial docs](https://pyserial.readthedocs.io)
