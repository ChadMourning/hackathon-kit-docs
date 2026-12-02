# Project: Theremin

Make a sound whose pitch follows your hand. Move your hand closer and the note
rises; move it away and it falls. No contact, no buttons.

The easiest of the three to get working and the most fun to demo, which is why
it is a good first build.

## Parts

Numbers match the master parts list, so this doubles as a picking list.

| # | Part | Port | Role |
| --- | --- | --- | --- |
| 1 | Grove Base Hat for Raspberry Pi | GPIO header | Everything else plugs into this |
| 12 | Adafruit VL53L0X Time-of-Flight Distance Sensor | any `I2C` | How far away your hand is |
| 13 | Grove to STEMMA QT cable (100 mm) | -- | Connects #12 to a Grove port |
| 14 | Adafruit Mini External USB Stereo Speaker | USB | Plays the note |
| 7 | Grove Rotary Angle Sensor (P) | `A2` | Second control: volume, or pitch range |
| 4 | Grove Button | `D16` | Key: sound only while held |
| 3 | Grove Buzzer | `PWM` | Fallback output if the speaker misbehaves |
| 2 | Grove OLED Display 0.96" | any `I2C` | Show the distance and the note |

The distance sensor appears at I2C address `0x29`.

**Items 12, 13 and 14 are the only Adafruit parts in the kit.** Everything else
arrived from Seeed in Grove packaging, so if you are hunting through Grove bags
for the distance sensor you will not find it. Look for a small purple board
with `VL53L0X` printed on it and two 4-pin JST SH sockets.

The rotary sensor and button are genuinely part of this project rather than
extras -- a theremin with only one control is harder to play than it looks.

<!-- SHARED: _shared-setup.md -- edit there, then copy into every guide -->
> **Setup.** Identical in all three project guides. Skip ahead if you have
> already done this for another project.

Check the kit before you write any code:

```bash
cd ~/hackathon-kit
python3 tools/verify_kit.py -i
```

The `-i` matters. Without it the checker can only confirm that the Pi can
*talk* to the hardware; with it, it asks you to turn the dial, press the button
and cover the light sensor, and watches the values change. A disconnected
sensor reads exactly like a connected one nobody is touching, so only the
interactive run can honestly tell you a sensor works.

Fix anything it marks `[x]` before going further. A wiring fault that reaches
your code looks like a bug in your code, and you will spend an hour in the
wrong file.

Two things worth knowing now rather than later:

- **`Ctrl-C` stops a running program.** If a sensor or the display is left in a
  strange state, re-run the checker before assuming you broke something.
- **The Pi has no internet at the venue beyond outbound connections.** Nothing
  can reach *your* Pi from outside, so no project can rely on another device
  connecting to it. Sending data out is fine.
<!-- END SHARED -->

## Connecting everything

One power-down, all three sensors, one check at the end. Work through it in
order and do not power up in the middle -- connecting anything to a live I2C
bus can leave the bus wedged until the next reboot, and you will spend that
reboot assuming a part is faulty.

The distance sensor is the only thing here that does not plug straight into a
Grove port, which is exactly what the little adapter cable (#13) is for.

> **Coming from one of the other projects?** Take out anything not on the list
> below. The tamper monitor in particular fills all three `I2C` sockets, so one
> of its sensors -- the temperature sensor is the easy choice -- has to come
> out before the distance sensor has anywhere to go.

1. **Shut the Pi down and unplug it.** Run `sudo shutdown -h now`, wait for the
   green light to stop flickering, then pull the power.

2. **Find both ends of cable #13 and tell them apart.** One end is a wide flat
   4-pin plug about 8 mm across -- that is the **Grove** end. The other is much
   smaller, roughly 2.5 mm across -- that is the **STEMMA QT** end. They are
   not interchangeable and neither will fit the other's socket.

3. **Plug the small end into either socket on the distance sensor.** The purple
   VL53L0X board has two identical sockets on opposite edges. They are wired
   together, so it genuinely does not matter which you pick; the second one
   exists for chaining another sensor onward. The plug is keyed and only goes
   in one way.

4. **Plug the wide end into any `I2C` port on the Base Hat.** Any of the three
   is fine. **Do not use an `A` or `D` port.** It will not damage anything, but
   the sensor becomes completely invisible to the Pi, and this is the single
   most common way to lose twenty minutes on this project.

5. **Plug the rotary angle sensor into `A2`.** Not `A0`, `A4` or `A6`. The Hat
   has four analog sockets and they all accept the plug happily, so this is
   easy to get wrong and produces no error at all -- just a knob that does
   nothing. If you would rather use a different socket, change
   `ROTARY_CHANNEL` at the top of `distance.py` and `theremin.py` to match.

6. **Plug the button into `D16`.** Again, not any other `D` port. Same
   reasoning, and `BUTTON_PIN` in `theremin.py` is the constant to change if
   you want to move it.

7. **Push every plug fully home.** You should feel each one stop. This matters
   most for the tiny STEMMA QT connector, which is small enough that a
   half-inserted plug still looks seated -- and that is the most likely reason
   a sensor which should work does not.

8. **Check nothing is covering the distance sensor's windows.** The
   metal-topped module has two round windows: one sends out infrared light,
   the other watches for the reflection. Both need a clear view. If the board
   still has a protective film on it, peel it off now.

9. **Point it where your hand is going to be.** It measures straight out from
   the face of that metal module, in a fairly narrow cone. Aiming it upwards is
   the usual choice, so you can play with your hand above the board. Nothing
   else should sit within a few centimetres of the front of it -- including the
   edge of a case or a stray cable, both of which it will happily report as
   your hand.

10. **Power the Pi back on and check the lot in one go:**

    ```bash
    cd ~/hackathon-kit
    python3 tools/verify_kit.py -i
    ```

    You want `[+] 0x29 Time-of-flight distance (VL53L0X)`, and `[+]` for the
    knob and the button once you have turned and pressed them.

    **The `-i` is not optional**, and the knob and button are where that
    really bites. An empty analog port sits at about half scale and an
    unconnected digital pin reads the same as a button nobody is pressing, so
    a plain run cannot tell a working part from a missing one -- it reports
    both as unverified, which is the honest answer. The interactive run asks
    you to turn the knob and press the button, and watches the numbers follow.
    Turn the knob through its **whole** travel, stop to stop, not just a nudge.

11. **Play it:**

    ```bash
    python3 projects/theremin/theremin.py --volume-knob --key
    ```

    The knob sets volume and the note sounds only while the button is held.
    Drop either flag to leave that input out.

The Hat's `I2C` ports supply 3.3 V, which the distance sensor is built to
accept, so there is nothing to set or check on the power side. The knob and
button are on the same ports the Polygraph uses for the same two parts, so
nothing needs re-plugging when you move between those projects.

### If something does not show up

- **Check the port first, every time.** `I2C` for the distance sensor, `A2`
  for the knob, `D16` for the button. Read the label on the Hat rather than
  counting sockets along, and rather than using whichever one the cable
  reaches comfortably.
- **Reseat the cable**, pulling it fully out and pushing it back rather than
  nudging it. The STEMMA QT end especially.
- **Does the checker still report `0x04 Grove Base Hat`?** If the whole I2C bus
  has gone silent, the problem is the Hat or its seating on the GPIO header,
  not any individual sensor. The checker says so explicitly when it sees an
  empty bus.
- **Does `-i` see the knob or button move?** If it watches the value change,
  the hardware is fine and the problem is in your code. If it does not, stop
  looking at your code. This split is the entire reason the interactive mode
  exists.
- **A knob stuck near 50% that never moves** is the signature of an empty or
  wrong port, not a broken knob.
- **A button that never registers** is usually in a `D` port other than `D16`.
  A Grove button drives the pin *high* when pressed, which is why the code asks
  `gpiozero` for a pull-down; if you rewire it yourself and the logic comes out
  backwards, that is why.
- **Try the distance sensor's other socket.** Rare, but it costs ten seconds
  to rule out.

## How it works

Three steps in a loop: read a distance, turn that distance into a frequency,
play that frequency. The code is split the same way, so you can poke at any one
piece on its own:

| File | Does | Run it alone |
| --- | --- | --- |
| `distance.py` | Reads the sensor and smooths it | `python3 projects/theremin/distance.py --raw` |
| `tone.py` | Holds a note you can retune while it plays | `python3 projects/theremin/tone.py` |
| `theremin.py` | Joins them up and maps mm to Hz | `python3 projects/theremin/theremin.py` |

Running the middle one first is the single best way to save yourself time. If
you cannot hear a test tone, nothing you do to the sensor code will help.

### Reading a distance

The sensor sends out a pulse of infrared light and times how long the
reflection takes to come back. That gives you millimetres directly, with no
calibration, which is why it is a nicer input than it sounds.

Two things about it will bite you, and both are visible in `--raw` output:

**It returns 8190 when it has no valid measurement.** Not an error, not an
exception -- just 8190. And it does not only happen when nothing is in front of
the sensor; it turns up scattered between perfectly good readings, in about one
sample in fifteen. So treat it as a *missing* reading rather than a *far*
reading, and do not treat one of them as your hand having left.

**Each reading takes about 40 ms**, so you get roughly 25 per second. That is
set by the sensor's "timing budget", which you can change -- and here is the
part that is genuinely counter-intuitive. Shortening the budget does not simply
make readings noisier; it makes them *wrong in one direction*. Measured on one
of these kits against a fixed target at 90 mm:

| Timing budget | Rate | Noise | Reads a 90 mm target as |
| --- | --- | --- | --- |
| 20000 us | 40 Hz | 26 mm | **7-25 mm** |
| 34529 us (default) | 25 Hz | 22 mm | 66 mm |
| 50000 us | 18 Hz | 15 mm | 78-84 mm |
| 100000 us | 10 Hz | 9 mm | 88 mm |
| 200000 us | 5 Hz | 7 mm | 90-91 mm |

The default is kept, because a theremin does not need to know true
millimetres. It needs to be quick, and it needs the pitch to always move the
same way your hand does. The bias just squashes the near end of the range
slightly, and you will never hear it.

If you build something where the number itself matters -- a tape measure, a
height gauge -- that table is the reason to turn the budget up and accept
10 Hz.

### Smoothing

Raw readings wobble by around 20 mm with your hand held still. Mapped straight
to pitch that is a warble, not a note, so `distance.py` filters it:

- **A median of the last three readings, not an average.** This matters more
  than the window size. The sensor produces occasional wild samples, and one
  bad value drags an average across the whole window, which you hear as a
  chirp. A median ignores it completely.
- **A dropout is not a hand leaving.** An 8190 rides through on the last good
  value; only four in a row count as nobody playing. Treating one as silence
  makes the note stutter several times a second.
- **Three readings is 120 ms of lag.** Lengthen the window and it is quieter
  but visibly behind your hand. This is the trade-off you will spend the most
  time on, and there is no correct answer -- play it and decide.

### Turning millimetres into a pitch

The one piece of real maths, and it is two lines:

```python
fraction = (far - mm) / (far - near)   # 1.0 at the near end, 0.0 at the far
frequency = low * (high / low) ** fraction
```

That exponent is the whole trick. **Pitch is perceived as ratios, not
differences.** 220 to 440 Hz is one octave; so is 440 to 880. If you map
distance to frequency on a straight line, the first octave gets a few
centimetres of hand travel and the last one gets most of the range, and it
feels broken to play even though every number in it looks sensible.

With the exponential version, every octave takes the same amount of hand
travel. In the default 30-400 mm window that is 185 mm per octave, and the
halfway point of your reach is 440 Hz.

Near is high, as on a real theremin.

### Making the sound

`tone.py` runs a background thread that generates small blocks of samples and
writes them to `aplay`. The main loop just sets `.frequency` whenever it has a
new reading. Two details in there exist entirely to stop clicking, and both are
worth knowing because they come up in anything that generates audio:

- **The phase carries over between blocks.** Start each block's sine wave at
  zero and you get a discontinuity at every boundary -- an audible click,
  twenty-one times a second.
- **Volume changes are ramped across a block** rather than applied instantly.
  A step change in level is itself a click, which is why the note fades in
  rather than snapping on.

### Every optional input is off by default

`theremin.py` takes `--volume-knob` and `--key` rather than just using the
rotary sensor and the button if they happen to be there. That is not laziness.
An unplugged digital pin reads exactly like a button nobody is pressing, and an
unplugged analog port sits at about half scale. If the code assumed those parts
were present, a missing button would make the instrument permanently silent and
a missing knob would set the volume to a made-up number -- and both of those
look like broken audio, which is the last thing you want to be debugging.

## Things worth knowing before you start

**Distance readings are noisy -- around 20 mm of wobble** with your hand held
still, which is a lot more than you would guess from a sensor that reports
whole millimetres. Mapped straight to pitch that sounds like a warble rather
than a note. Smoothing is the difference between a toy and an instrument.

**Out-of-range is 8190, and it is not rare.** When the sensor cannot get a
measurement it returns 8190 rather than raising an error or reporting a large
distance. It happens when nothing is in front of it, but also at random, in
roughly one sample in fifteen, in the middle of a run of good readings. Decide
what silence means and handle that case explicitly, or your theremin will both
shriek at an empty room and stutter while someone is playing it.

**Linear mapping sounds wrong.** Pitch is perceived logarithmically, so mapping
distance to frequency on a straight line makes the low end feel cramped and the
high end feel stretched. Mapping to equal ratios instead sounds far better and
is one line of code.

**Point it at something far away before you start.** The sensor reports
whatever is in front of it, and that includes your desk, a cable, or the edge
of a case. If the pitch sits at one value and will not move, check what it can
actually see before suspecting your code.

**Sound goes to the USB speaker automatically.** The Pi has three audio
outputs and ALSA's default is HDMI, which is where a theremin's output goes to
die -- silently, with every number on screen still correct. The code finds the
USB card itself, so there is no flag to remember; `--device plughw:1,0` sends
it to the headphone jack instead if you want to compare. If you hear nothing at
all, the speaker has its own volume wheel and needs its USB lead plugged in.

## Ideas for taking it further

- **Quantise to a scale.** Snap the pitch to the nearest note in a major or
  pentatonic scale. Suddenly anyone can play it and it sounds deliberate.
- **Switch what the knob does.** Volume is the obvious choice, but it could set
  the pitch range instead, or how hard the quantising snaps. Try more than one.
- **Show what you are playing.** Put the note name on the OLED.
- **Record and loop.** Capture a few seconds of pitch data and replay it
  underneath what you are playing live.
- **Change the waveform.** A sine is pure and a little dull. Adding a few
  harmonics is a handful of lines and sounds dramatically richer.
- **Borrow a sensor from another project.** The light sensor (#16) or the
  accelerometer (#5) are sitting in the same box, and nothing stops a theremin
  responding to tilt.

## If something does not work

`troubleshooting.md` is organised by symptom. The three you are most likely to
meet on this project:

- **Silence, with no error at all** -- the Pi's default audio device is HDMI,
  not the USB speaker. See *No sound*.
- **The note stuttering several times a second** -- the distance sensor returns
  the literal value 8190 when it sees nothing, scattered between good readings.
  See *The distance sensor jumps or stutters*.
- **The knob doing nothing** -- an analog port with nothing in it reads about
  half scale, so a missing knob looks like a working one. See *A sensor reads a
  plausible number and does nothing*.
