# One script per part

The smallest thing that works, for every part in the kit. Each file does one
thing, prints what it sees, and is short enough to read in full before you run
it.

Use them two ways: as a **test** when you are not sure a part works, and as a
**starting point** when you want it in your own project — copy the file, rename
it, build on it.

```bash
cd ~/hackathon-kit
python3 examples/knob.py          # any of them, from the repo root
```

Everything is `Ctrl-C` to stop.

## Sensors

| Script | Socket | What you should see |
| --- | --- | --- |
| `light.py` | A4 | The number falls a long way when you cover it |
| `knob.py` | A2 | A sweep from 0 to 100 as you turn it |
| `gsr.py` | A0 | A move within a second or two of a sharp breath in |
| `emg.py` | A6 | A rise while the muscle is clenched. Read the file first |
| `button.py` | D16 | A line per press and release |
| `magnet.py` | D22 | A line when a magnet comes near. **You need a magnet** |
| `pulse.py` | D5 | A rate after a few seconds of holding still |
| `distance.py` | I2C | Millimetres, roughly 30 to 1200 |
| `climate.py` | I2C | Temperature, and humidity that jumps when you breathe on it |
| `tilt.py` | I2C | One axis near 1.0 g, and a magnitude that stays near 1.0 |

## Outputs

| Script | Socket | What you should see |
| --- | --- | --- |
| `display.py` | I2C | Whatever text you pass it, left on the screen |
| `led.py` | D18 | Blinks, then a smooth fade |
| `buzzer.py` | PWM | Notes. Loud. Only works in the PWM socket |
| `speaker.py` | USB | A note sliding up through the USB speaker |

## The display takes any string

```bash
python3 examples/display.py "hello world"
python3 examples/display.py "line one" "line two"    # one argument per line
date | python3 examples/display.py                   # or pipe it in
python3 examples/display.py --clear                  # blank it
```

Five lines of about twenty-one characters fit. The text stays up after the
script exits, because the display holds its own image — which is why `--clear`
exists, and why you can use it as a status readout from a shell script.

## If one of these does nothing

That is the point of them: a part that fails here is a wiring problem, and a
part that works here but not in your code is a problem in your code. You have
just halved the search.

- **Nothing printed at all, from a `D` socket script.** A digital input with
  nothing connected reads exactly like a button nobody is pressing, so the
  sensor is almost certainly not in the socket the file names.
- **A number that never changes, from an `A` socket script.** An empty analog
  port reads about half scale — a plausible-looking number from nothing at all.
- **`Nothing answered: No I2C device at address: 0x29`.** It is not in a socket
  marked `I2C`, or not pushed all the way in.
- **`GPIO busy`.** A previous run is still holding the pin. `pgrep -af python3`,
  then `kill` it — without `-9`, so it can release the pin on the way out.

Then `docs/troubleshooting.md`, which is organised by symptom.

## These are not the project code

Each one is deliberately the minimum. The three worked projects do more, and
the modules in `hackkit/` carry the corrections that matter once a sensor is
doing real work — the EMG envelope rectifies before it averages, the distance
filter rides through dropouts, the temperature reading is checksummed. If you
are building something that has to keep working, import those rather than
copying the loop out of an example here.
