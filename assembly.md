# Assembling your kit

For competitors. Work through this once at the start and you will not have to
think about wiring again.

Budget about fifteen minutes. Nothing here needs tools.

## Before you touch anything

**Power the Pi down and unplug it.** The 40-pin header is not hot-pluggable.
Seating a board on a live header can short two pins together through the
connector as it goes on, and the Pi will not warn you first.

```bash
sudo poweroff          # wait for the green LED to stop flickering
```

Then pull the power cable out. "Shut down" is not "unpowered" -- a Pi that has
halted still has 5 V on the header.

Touch something metal and grounded before handling the boards. Carpet and dry
air do real damage to I2C chips, and the failure is usually partial rather than
obvious, which is worse.

## 1. Seat the Grove Base Hat

The Base Hat is the board with all the white four-pin sockets on it. It sits on
top of the Pi, covering it almost completely.

Hold the Hat above the Pi so its black socket strip lines up over the Pi's
40 pins, then **press straight down, evenly, with a thumb at each end.**

What correct looks like:

- **No exposed pins at either end.** This is the mistake to actually worry
  about. A 2x20 socket on a 2x20 header will happily go on one or two
  positions off-centre, leaving bare pins sticking out at one end and two
  empty socket holes at the other. Everything then sits at the wrong voltage.
  Look along both ends before powering on.
- **The Hat is level**, not tilted up at one end. Rock it gently and press
  again if it is.
- **The socket is flush**, with no gap between the plastic and the pin
  shoulders.

If it feels like it needs real force, stop and look at the alignment rather
than pushing harder. Bent GPIO pins are repairable with tweezers but it is a
miserable twenty minutes.

**Fit a standoff if your kit came with them.** One, in a corner diagonally
opposite the header, is enough to stop the board flexing when you push Grove
cables into the far side. That flex is what works a connector loose halfway
through a session, which then reads as a sensor that "randomly stopped
working". Four is tidier; one is sufficient.

Do not plug any sensors in yet. Power up and confirm the Hat alone works
first -- see step 4. If something is wrong, an empty Hat tells you exactly
what; a Hat with eight sensors on it tells you very little.

## 2. Grove ports are not interchangeable

Every socket on the Hat is physically identical, and they are **not**
electrically identical. This is the single most common way to lose an hour.

| Port label | Carries | What belongs here |
| --- | --- | --- |
| `A0` `A2` `A4` `A6` | Analog voltage, read by the Hat's ADC | Sensors that produce a varying voltage: rotary angle, light, GSR, EMG |
| `D5` `D16` `D18` `D22` `D24` `D26` | One digital pin, on or off | Button, magnetic switch, LED, ear-clip heart rate |
| `I2C` (several, interchangeable) | The shared I2C bus | OLED, accelerometer, distance, temperature/humidity |
| `PWM` | A pin that can generate tones | Buzzer |
| `UART` | Serial | Nothing in this kit |

Two things follow from this:

**An I2C device works in any I2C port.** They share one bus, so it genuinely
does not matter which of them you use. Addresses keep the devices apart, not
wiring.

**An analog sensor in a digital port reads as nothing at all,** and it will not
announce the mistake. It is not damaged, it is just not connected to anything
that can measure it. The same applies in reverse.

The sockets are keyed, so a Grove cable only goes in one way round. If it
resists, it is upside down.

## 3. Where each sensor goes

| Sensor | Port |
| --- | --- |
| GSR (galvanic skin response) | `A0` |
| Rotary angle sensor | `A2` |
| Light sensor v1.2 | `A4` |
| EMG detector | `A6` |
| Ear-clip heart rate sensor | `D5` |
| Button | `D16` |
| Red LED | `D18` |
| Magnetic switch | `D22` |
| Buzzer | `PWM` |
| OLED display | any `I2C` |
| Accelerometer | any `I2C` |
| Time-of-flight distance | any `I2C` |
| Temperature / humidity | any `I2C` |

**`D24` and `D26` are deliberately left empty.** Nothing in the kit uses them,
so that is where anything you add of your own goes.

This table and the checker share one source of truth: the port constants at the
top of `tools/verify_kit.py`. If you deliberately move a sensor, change it
there too, or the checker will report a fault that is not real.

## 4. Check your work

```bash
cd ~/hackathon-kit
python3 tools/verify_kit.py
```

Add `-i` to test the sensors properly. Without it the checker can only see
whether devices are *present*; with it, it asks you to turn the dial, press the
button and hold the magnet to the switch, and watches the values change. That
difference matters -- a disconnected digital pin reads exactly like a connected
one that nobody is touching, so read-only mode deliberately refuses to call
those a pass.

Reading the output:

| Mark | Meaning |
| --- | --- |
| `[+]` | Working, and actually verified |
| `[!]` | Could not be verified either way -- usually means re-run with `-i` |
| `[x]` | Broken or absent. Read the "What to do next" section |
| `[-]` | Skipped, because something it depends on already failed |

The `[-]` marks are informative rather than bad news: all four analog sensors
skip when the Base Hat is missing, because nothing analog can work without it.
Fix the cause and the skips resolve themselves.

## 5. When something does not show up

**Nothing at all responds.** The checker says `I2C bus is silent`. One unseated
Hat explains this; five simultaneously broken sensors does not. Power down and
redo step 1, paying attention to the exposed-pins check.

**One I2C device is missing.** Reseat its Grove cable at both ends -- these pop
loose more easily than they look. Then confirm it is in an `I2C` port and not
an analog one.

**One analog sensor reads a constant value.** Check it is in an `A` port.
A sensor in a digital port reads flat forever.

**Everything passes but a project misbehaves.** That is a software problem, not
a wiring one, and this guide is done with you. Keep going.
