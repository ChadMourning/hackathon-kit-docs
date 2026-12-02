# Cheat sheet

Everything the kit's own library does, on one page. For how to wire a part, see
`assembly.md`; for when it misbehaves, `troubleshooting.md`.

Fastest possible check that a part works at all:

```bash
python3 examples/light.py        # one short script per part, fourteen of them
```

## Two import rules

**Three classes are not in `hackkit` itself.** This is the single most common
mistake, and the error message (`cannot import name 'Display'`) does not
explain itself:

```python
from hackkit import HatADC, GSR, EMG, HeartRate, BeatTracker, Baseline  # yes
from hackkit.display import Display          # NOT from hackkit
from hackkit.sht40 import SHT40              # NOT from hackkit
from hackkit.accelerometer import Accelerometer   # NOT from hackkit
```

**If your file is not in the repository root**, put this above your imports --
every script in `examples/` starts with it:

```python
import sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).resolve().parents[1]))
```

## Parentheses, or not

Mixed, unfortunately. These are **properties** -- no `()`:

| | |
| --- | --- |
| `HeartRate` | `.bpm` `.beats` |
| `SHT40` | `.celsius` `.fahrenheit` `.humidity` |
| `Baseline` | `.smoothed` `.resting` `.delta` |
| `HatADC` | `.device_id` `.name` |
| `Accelerometer` | `.device_id` |
| `BeatTracker` | `.count` |

Everything else is a method and needs `()`. **The one that will catch you:**

```python
heart.bpm          # HeartRate -- a property, no brackets
tracker.bpm()      # BeatTracker -- a method, brackets
```

Same name, two call styles, because one reads a sensor and the other is maths
you drive yourself. If a number prints as `<bound method ...>`, this is why.

## Everything closes the same way

All seven classes are context managers, which is the tidiest form:

```python
with HatADC() as adc:
    print(adc.ratio("A2"))
```

Otherwise call `.close()` in a `finally:`. A Grove device left open can stay
locked until the next reboot.

## Analog, any of the four sockets

```python
from hackkit import HatADC

adc = HatADC()
adc.ratio("A2")        # 0.0 - 100.0, percent of full scale  <- use this one
adc.raw("A2")          # 0 - 4095
adc.millivolts("A2")   # against the 3.3 V reference
adc.present()          # True if the Hat answers
```

Only `A0 A2 A4 A6` exist. An empty port reads **about half scale**, which looks
exactly like data -- see `troubleshooting.md`.

## The body sensors: calibrate, then read

```python
from hackkit import GSR, EMG

gsr = GSR()                     # A0
gsr.calibrate(seconds=5.0)      # sit still; this becomes "normal"
gsr.sample()                    # one reading, 0-100
gsr.baseline.delta              # signed distance from normal  <- the useful one

emg = EMG()                     # A6
emg.calibrate(seconds=5.0)
emg.envelope()                  # effort: ~0 at rest, rising as you clench
```

`calibrate()` blocks for its five seconds. Direction is not guaranteed --
measure which way your own sensor moves before you rely on the sign.

## Heart rate, D5

```python
from hackkit import HeartRate

heart = HeartRate()             # or HeartRate(pin=5, window=10.0)
heart.bpm                       # None until there are enough beats to be honest
heart.beats                     # beats seen in the window
```

`bpm` of `None` is not a failure; it means "not enough yet". Only
`beats` staying at 0 means nothing is arriving.

## The screen

```python
from hackkit.display import Display

screen = Display()
screen.lines("kit-0199", "", "ready")   # up to FIVE lines, ~21 characters each
screen.clear()
screen.close(blank=False)               # leave the text up after you exit
```

A sixth line is dropped rather than drawn half off the bottom. The OLED holds
its own image, so `close(blank=False)` leaves your text on screen with nothing
running -- which is how the boot banner works.

## Temperature and humidity

```python
from hackkit.sht40 import SHT40

sensor = SHT40()
celsius, humidity = sensor.read()   # one conversation with the chip
sensor.celsius                      # or one at a time
sensor.humidity
```

`read()` checks the sensor's CRC and raises `CRCError` on a corrupted reading;
pass `check_crc=False` to skip it. `CRCError` subclasses `OSError`, so one
`except OSError` catches both a bad reading and a missing sensor.

## Tilt and movement

```python
from hackkit.accelerometer import Accelerometer

sensor = Accelerometer()
x, y, z = sensor.read()      # g on each axis
sensor.magnitude()           # about 1.0 at rest, whichever way up
```

A shake is `magnitude()` departing from 1.0 in either direction.

## Distance -- not in hackkit

The time-of-flight sensor is used raw, so its one trap is yours to handle:

```python
import board, busio, adafruit_vl53l0x

i2c = busio.I2C(board.SCL, board.SDA)
sensor = adafruit_vl53l0x.VL53L0X(i2c)

mm = sensor.range
if mm == 8190:               # OUT OF RANGE, and it raises nothing
    ...
```

**8190 is a literal value, not an exception**, and it turns up scattered
through 5-8% of otherwise good readings. Useful range is roughly 30-1200 mm.
Filter it or your average is meaningless. `examples/distance.py` shows one way.

## Buttons, switches, LED, buzzer -- plain gpiozero

```python
from gpiozero import DigitalInputDevice, PWMLED, TonalBuzzer
from gpiozero.tones import Tone

button = DigitalInputDevice(16, pull_up=False)   # D16 -- pull_up=False matters
switch = DigitalInputDevice(22, pull_up=False)   # D22, magnetic switch
button.when_activated = lambda: print("pressed")
button.when_deactivated = lambda: print("released")

led = PWMLED(18)             # D18
led.value = 0.5              # dimmable, 0.0 - 1.0
led.blink()

buzzer = TonalBuzzer(12)     # the PWM socket, GPIO12
buzzer.play(Tone(440))       # 220-880 Hz ONLY; outside that raises ValueError
buzzer.stop()
```

`pull_up=False` is not optional: Grove buttons drive the pin **high** when
pressed, and the default would invert every event. A disconnected pin also
reads LOW, exactly like an unpressed button.

Then `from signal import pause` and `pause()` to sit and wait for callbacks.

## Sound through the USB speaker

```python
import sys
sys.path.insert(0, "projects/theremin")
from tone import Tone, find_usb_audio_device
```

Real audio rather than a buzzer -- any frequency, and it can glide.

## Which socket is which

| Part | Socket |
| --- | --- |
| GSR | `A0` |
| Rotary knob | `A2` |
| Light | `A4` |
| EMG | `A6` |
| Heart rate (ear clip) | `D5` |
| Button | `D16` |
| LED | `D18` |
| Magnetic switch | `D22` |
| Buzzer | `PWM` (GPIO12) |
| Screen, climate, distance | any socket marked `I2C` -- there are three |

`A`, `D` and `I2C` sockets take the same plug and are millimetres apart. A part
in the wrong kind of socket reports nothing and breaks nothing.

## The maths, with no hardware

Useful for testing your own logic on a laptop; neither touches the Pi.

```python
import time
from hackkit import Baseline, BeatTracker

b = Baseline(smooth=10)
b.add(51.2)
b.set_resting()          # "normal" is now 51.2
b.add(55.0)
b.delta                  # 1.9 -- a property, no brackets

t = BeatTracker(window=10.0, min_beats=4)
now = time.monotonic()
for i in range(5):
    t.add(now + i * 0.8)     # beats 0.8 s apart
t.count                  # 5   -- property
t.bpm(now=now + 3.2)     # 75.0 -- a METHOD here, unlike HeartRate.bpm
```

Those are the real numbers from running it.

`import hackkit` touches no hardware and needs nothing installed, which is why
`tests/test_signals.py` runs anywhere.
