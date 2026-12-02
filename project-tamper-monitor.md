# Project: Tamper Monitor

Put the Pi in or beside something you care about, and have it tell you the
moment anybody interferes with it -- picked up, tilted, opened, warmed, or
exposed to light.

A good middle project: the sensors are the most reliable in the kit, and the
interesting work is in deciding what counts as an event rather than in getting
a signal at all.

## What this is, and what it is not

It was called an asset tracker at first, which oversold it. There is no GPS in
this kit and no cellular radio, so nothing here can tell you *where* anything
is. What it can tell you is **what
has happened to it** -- picked up, tilted, opened, warmed, exposed to light --
and push that out to your phone within a second or two.

What it does instead is watch one spot and report interference. The Pi does
not travel with the thing it is protecting. It sits in or on the thing you are protecting -- a case,
a cupboard, a drawer, a bike shed -- plugged into mains and Wi-Fi, and it
tells you the moment somebody interferes with it. Range is not a constraint
because nothing moves.

**If you do want it portable**, the Pi needs a USB power bank. A laptop port
will not do it: a Pi 3B+ idles around 400 mA and peaks over an amp, while a
typical USB-A port offers 500-900 mA, so it will brown out under load and
corrupt the card in the process. A 10000 mAh bank runs one for several hours.
There is no power bank in the kit, so bring your own if portability matters to
your demo.

## Parts

Numbers match the master parts list, so this doubles as a picking list.

| # | Part | Port | Role |
| --- | --- | --- | --- |
| 1 | Grove Base Hat for Raspberry Pi | GPIO header | Everything else plugs into this |
| 5 | Grove 3-Axis Accelerometer (LIS3DHTR) | any `I2C` | Movement and orientation |
| 17 | Grove Magnetic Switch (reed only -- bring a magnet) | `D22` | Lid open or closed |
| 15 | Grove Temperature & Humidity Sensor (SHT40) | any `I2C` | Environment |
| 16 | Grove Light Sensor v1.2 | `A4` | Light inside a closed box means it is not closed |
| 6 | Grove Red LED | `D18` | Armed / disarmed indicator |
| 4 | Grove Button | `D16` | Arm and disarm |
| 3 | Grove Buzzer | `PWM` | Local alarm |
| 2 | Grove OLED Display 0.96" | any `I2C` | Status |

I2C addresses: accelerometer `0x19`, SHT40 `0x44`.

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

One power-down, nine parts, one check at the end. This assumes a bare Base Hat
with nothing in it, which is how the kit arrives.

> **Coming from one of the other projects?** Take out anything not on the list
> below before you start -- the GSR, EMG, ear clip and rotary knob all belong
> to the polygraph, and the distance sensor to the theremin. Step 4 explains
> why the distance sensor in particular cannot simply stay. Leave the GSR and
> EMG electrodes attached to their cables if you plan to go back; the snap
> electrodes are single-use and peeling them off costs you a set.

1. **Shut the Pi down and unplug it.** Run `sudo shutdown -h now`, wait for the
   green light to stop flickering, then pull the power. Connecting anything to
   a live I2C bus can leave the bus wedged until the next reboot, and you will
   spend that reboot blaming a sensor.

2. **Seat the Base Hat on the Pi's 40-pin header** if it is not already on.
   See `assembly.md` -- the hazard is getting it off by one row of pins, which
   looks fine and works not at all.

3. **Plug the two analog and digital sensors into their own sockets:**

   | Part | Socket |
   | --- | --- |
   | Light sensor v1.2 | `A4` |
   | Magnetic switch | `D22` |

   **The magnetic switch needs a magnet that is probably not in your kit.**
   The Grove part is the reed switch only -- it closes when a magnet comes
   near, and the magnet is yours to supply. Any small one works: a fridge
   magnet, a magnet out of a dead speaker, a neodymium disc. Without one the
   switch cannot be tested or used at all, so find one before you need it.

   In use, the magnet goes on the lid and the switch on the body of whatever
   you are protecting, close enough that closing the lid brings them within
   about a centimetre.

4. **Plug the three I2C parts into the three `I2C` sockets:** the OLED display,
   the accelerometer and the temperature/humidity sensor. Any socket, any
   order -- I2C devices identify themselves by address, so the Pi does not
   care which is which.

   **This project uses all three, and that is worth knowing in advance.** It is
   the only one of the three projects that fills the I2C bus. If you want to
   add another I2C device later -- the distance sensor from the theremin, say
   -- there is nowhere to put it, and there is no hub in the kit. Plan
   extensions around that rather than discovering it on the afternoon of the
   second day.

5. **Plug in the three output and control parts:**

   | Part | Socket |
   | --- | --- |
   | Button | `D16` |
   | Red LED | `D18` |
   | Buzzer | `PWM` |

6. **Push every plug fully home.** You should feel each one stop. Nine
   connectors is enough that one half-seated plug is likely, and a half-seated
   plug looks exactly like a seated one.

7. **Power the Pi back on and check the lot:**

   ```bash
   cd ~/hackathon-kit
   python3 tools/verify_kit.py -i
   ```

   You want `[+]` against `0x3C` the display, `0x19` the accelerometer and
   `0x44` the temperature sensor, and the interactive run will ask you to cover
   the light sensor and hold the magnet to the switch.

   **The checker can tell you more here than on the other two projects.** Three
   of these sensors are on `I2C`, where a device either answers at its address
   or it does not -- there is no plausible-looking number to mistake for a
   working sensor. A `[+]` against `0x44` really does mean the temperature
   sensor is there. Only the light sensor and the magnetic switch need the
   interactive run, because those two sit on ports that read something whatever
   is attached to them.

8. **Find the magnet's working gap.** Hold the magnet to the switch, watch the
   checker register it, then pull it slowly away and note where it stops. That
   distance is your tolerance, and it is smaller than most people expect.
   Knowing it now saves you a demo where the lid looks shut and the sensor
   disagrees.

### If something does not show up

- **Only two I2C devices responding?** You have three I2C parts and three
  sockets, so one of them is not in. If you came from another project, the
  likely answer is that the distance sensor is still occupying a socket and
  the temperature sensor never went in.
- **Check the socket label**: `A4` for the light sensor, `D22` for the
  magnetic switch. Read the label on the Hat rather than counting along the
  row, or using whichever socket the cable reaches comfortably.
- **The magnetic switch reads nothing**: first, do you actually have a magnet?
  The Grove part is the reed switch alone and the kit may not include one.
  With a magnet in hand, touch it directly to the switch body before
  concluding anything is wrong -- the working gap is small.
- **The light sensor reads about half scale and never moves**: that is the
  signature of an unconnected analog port, not a dark room. Cover it with your
  hand while watching `python3 tools/watch_analog.py A4` -- a working sensor
  swings a long way between covered and uncovered.
- **Do not put a rotary knob in `A2`** if you add one. The Hat's analog
  channels influence the ones above them, and `A2` sits below `A4`, so a knob
  at the end of its travel will shift the light sensor's reading by about ten
  percent and quietly move whatever threshold you chose for "the box is open".
  Use `A6`.

## Alerts have to go outwards

This is the one design constraint you cannot work around, so plan for it from
the start.

At the venue your Pi gets internet **out** and nothing **in**. Other devices on
the network cannot reach it -- not your laptop, not your phone. So the Pi
cannot host a page for you to check, and it cannot message your phone directly.

Instead the Pi *sends* an alert out to a service on the internet, and that
service pushes a notification to your phone. Every connection is outbound,
which is the one thing that always works.

The simplest option needs no account and no API key:

```bash
curl -d "Case opened" ntfy.sh/pick-something-unguessable
```

Install the ntfy app, subscribe to the same topic, and that command makes your
phone buzz. See `outbound-only.md` for the Python version and the
alternatives.

**Pick an unguessable topic name.** Anyone who knows it can read your alerts
and send fake ones, so do not put anything sensitive in the message.

**Test this early**, before you build anything on top of it. If the venue
network intercepts HTTPS, the call fails with a certificate error rather than a
timeout, and that is a problem to discover on day one, not during your demo.
`outbound-only.md` explains how to tell the difference.

## How it works

**Not written yet** -- this section gets filled in as the project is built, so
that it describes what the code actually does rather than what it was expected
to do. See `build-log.md` for progress.

## Things worth knowing before you start

**The accelerometer always reads about 1 g.** Gravity never switches off, so a
stationary sensor is not reading zero. What you want is the *change* in total
acceleration, or the deviation from whatever it read while sitting still. The
upside is a free correctness check: the total magnitude must come out near 1.0
whichever way up the board is, so if it does not, your scaling is wrong rather
than the physics.

**You cannot integrate it to get distance.** This is the single most tempting
idea in the project and it does not work. Acceleration integrates to velocity
and velocity to position, so in principle you can track movement -- but the
sensor's noise and bias integrate too, and the position error grows with the
*square* of time. Measured on a kit accelerometer lying completely still, with
its average subtracted first to simulate perfect calibration:

| elapsed | apparent movement |
| --- | --- |
| 1 s | 0.04 m |
| 5 s | 0.09 m |
| 10 s | 0.46 m |

Half a metre in ten seconds, for a sensor that never moved, under conditions
kinder than you can achieve live -- you cannot subtract an average you have
not finished measuring. A minute of it is hundreds of metres. This is why
inertial navigation needs expensive sensors *and* an external reference like
GPS to correct the drift.

It is still worth half an hour of your time, because watching it fail teaches
more than being told. And there is a version that does work: integrate the
*size* of the acceleration above some threshold, and you get a "how much has
this been jostled" score. That is not distance and does not pretend to be, but
it is exactly what a tamper monitor wants -- a number that rises while
something is being carried and sits still when it is not.

**Choose your threshold with the box closed.** A threshold tuned on a bare
board on a desk will fire constantly once it is inside a box being carried.

**One event, one alert.** A naive loop sends an alert on every pass while a
condition holds, which means a phone buzzing fifty times a second and a topic
nobody wants to subscribe to. Alert on the *transition* into a state, then stay
quiet until it clears.

**The clock may be wrong.** The Pi has no battery-backed clock, so if it cannot
reach a time server it boots believing it is whenever the image was made.
Timestamps in your alerts will be nonsense. Check with `timedatectl` before
trusting them.

## Ideas for taking it further

- **Log events locally too.** The network may be down when something happens;
  a file on the SD card is not.
- **Add a grace period.** Fifteen seconds after the lid closes before arming,
  so you can put it down without alerting yourself.
- **Classify the movement.** Distinguish a bump from being carried from being
  dropped, using how long the acceleration lasts rather than only its size.
- **Show status on the OLED.** Armed, disarmed, last event and when.
- **Use the button to arm and disarm**, with the LED showing which state it is
  in. Makes the demo self-explanatory without narration.
- **Report temperature trends,** not just thresholds. "Warming steadily" is
  more useful than "is above 30 degrees".

## If something does not work

`troubleshooting.md` is organised by symptom. The three most likely here:

- **The alert never arriving** -- two different causes that look identical,
  a captive network or something waiting to connect *in*. See *A message to
  your phone never arrives*.
- **The magnetic switch never triggering** -- the Grove part ships without a
  magnet. Any fridge magnet works. See *A button or switch never registers*.
- **The light threshold drifting after you add a knob** -- a sensor at an
  extreme in a lower analog port pulls the higher ones with it. See *A port you
  left empty is reporting a value*.
