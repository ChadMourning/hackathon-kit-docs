# Troubleshooting

Organised by **symptom**, because that is how you meet a problem. Find the
thing you are seeing, not the part you suspect.

Everything here actually happened while the kits were being built. Where we
never got something fully working, it says so — if a sensor beat us for an
afternoon, you should know that before you spend one on it.

## Start here

Three things, in this order, before you debug anything else:

1. **Run the checker, with `-i`.**

   ```bash
   cd ~/hackathon-kit
   python3 tools/verify_kit.py -i
   ```

   Most faults are a cable, and it will usually say which one.

2. **Read the socket label on the board.** Not the socket you meant to use,
   and not the row you counted along to. `A2` and `D22` are a few millimetres
   apart and take the same plug.

3. **Power off before you replug anything.** Connecting a sensor to a live
   bus can leave it stuck until the next reboot, and you will spend that
   reboot blaming the sensor.

And one more, whenever the question is "is it my wiring or my code?":

```bash
python3 examples/<part>.py
```

There is one short script per part in `examples/`. If the part works there and
not in your program, the wiring is fine. That is half the search gone in one
command.

## Index

| If you are seeing | Go to |
| --- | --- |
| Every I2C sensor failing at once | [The whole bus is silent](#the-whole-bus-is-silent) |
| A number that looks fine but never changes | [A sensor reads a plausible number and does nothing](#a-sensor-reads-a-plausible-number-and-does-nothing) |
| A reading from a port with nothing in it | [A port you left empty is reporting a value](#a-port-you-left-empty-is-reporting-a-value) |
| An analog sensor pinned at 0% or 100% | [An analog sensor is stuck at one end](#an-analog-sensor-is-stuck-at-one-end) |
| A sensor that moves the wrong way | [The GSR moves the wrong way](#the-gsr-moves-the-wrong-way) |
| The muscle sensor doing nothing | [The EMG shows nothing](#the-emg-shows-nothing) |
| No heartbeat from the ear clip | [The ear clip reports no beats](#the-ear-clip-reports-no-beats) |
| A button or switch that never registers | [A button or switch never registers](#a-button-or-switch-never-registers) |
| `GPIO busy` or "already in use" | [GPIO busy](#gpio-busy) |
| One I2C sensor missing | [One I2C sensor is missing](#one-i2c-sensor-is-missing) |
| A blank display | [The display stays blank](#the-display-stays-blank) |
| Silence from the speaker | [No sound](#no-sound) |
| Distance readings jumping or stuttering | [The distance sensor jumps or stutters](#the-distance-sensor-jumps-or-stutters) |
| Distance wrong close up | [Close-up distances read far too low](#close-up-distances-read-far-too-low) |
| The buzzer not sounding | [The buzzer does nothing](#the-buzzer-does-nothing) |
| `pip` or `apt` failing, certificate errors | [Nothing will install](#nothing-will-install) |
| Ping works but `ssh` hangs forever | [The Pi answers ping, but SSH just hangs](#the-pi-answers-ping-but-ssh-just-hangs) |
| The screen is on but nothing answers | [The screen shows text but nothing responds](#the-screen-shows-text-but-nothing-responds) |
| A phone message that never arrives | [A message to your phone never arrives](#a-message-to-your-phone-never-arrives) |
| `ModuleNotFoundError` | [A library is missing](#a-library-is-missing) |

---

## The whole bus is silent

**Symptom.** Five separate I2C failures at once, each one telling you to
reseat a different sensor's cable.

**Cause.** Almost always the Base Hat itself is not seated. With no Hat,
nothing on the bus answers, and per-sensor advice points you at the wrong
thing five times over.

**Fix.** Power off. Press the Hat down onto the full length of the 40-pin
header — it should sit flat, not tilted on one corner. Power on and re-run the
checker. The checker notices this case and says `I2C bus is silent` once
instead of blaming five sensors.

**If the Hat is definitely seated**, I2C may be switched off in the operating
system. On the kit images it is already on, so you should only see this if you
have reflashed a card:

```bash
sudo raspi-config nonint do_i2c 0
sudo reboot
```

The reboot is not optional. Afterwards `/dev/i2c-1` must exist. (`/dev/i2c-2`
exists either way and is useless — it is the display bus, not the one your
sensors are on.)

## A sensor reads a plausible number and does nothing

**Symptom.** The checker shows a number. It looks completely reasonable. The
sensor is not actually attached, or not working.

**Cause.** This is the single most expensive trap in the kit, so it is worth
understanding rather than just working around.

- An **analog port with nothing in it** reads about half scale — we measured
  49.4%, 50.0%, 50.7% and 52.6% across four empty ports. That is exactly what
  a real sensor sitting in the middle of its range looks like.
- A **digital input with nothing in it** floats low, which is identical to a
  button nobody is pressing.

So a missing sensor produces a perfectly believable reading, and no error.

**Fix.** Change the physical world and watch the number follow. That is what
`-i` does, and it is the only honest test:

```bash
python3 tools/verify_kit.py -i          # the whole kit
python3 tools/watch_analog.py A0 A6     # any two analog ports side by side
```

`watch_analog.py` prints how far each port moved when you press Ctrl-C. If you
operate the sensor and its port moved less than a few percent, the sensor is
not on that port.

**The rule, stated once:** a check that reads a value without changing
anything cannot verify a sensor. It can only verify that the reading code
works. Treat `[!]` as "unproven", never as "fine".

## A port you left empty is reporting a value

**Symptom.** You have one sensor plugged in — say a knob on `A2` — and the
checker reports something like `A4 (expect Light sensor v1.2) — 60.2%` with
nothing in `A4` at all.

**Cause.** Crosstalk inside the Base Hat's ADC. It scans channels 0 through 7
continuously and carries a little charge from each channel to the next, so
**every channel is pulled toward the value of the channel below it**, with the
effect roughly halving each step. Measured on one hat with only a knob in
`A2`, nothing else plugged in anywhere:

| Channel | Knob at max | Knob at min |
| --- | --- | --- |
| A2 (the knob) | 99.9% | 0.0% |
| A2 pin 2 | 72.7% | 32.6% |
| **A4 (empty)** | **60.2%** | **48.4%** |
| A6 (empty) | 51.8% | 52.4% |
| A0 (empty) | 50.7% | 50.7% |

`A4` moved twelve points because a knob in a different socket moved. `A0`,
which is below the knob, did not budge.

**What to do about it.**

- Nothing, for the three worked projects — they are wired so that anything
  which can rail only contaminates ports they do not use.
- **If you add your own analog sensor, put anything that can sit at an extreme
  in the highest port available.** It then only pollutes channels nobody
  reads.
- **If you add a knob below a sensor you care about, expect the sensor to
  shift.** A knob in `A2` moves `A4` by about ten points, which is enough to
  move a light threshold you have tuned. Set your threshold with the knob
  where it will actually stay.
- Never conclude anything from a neighbouring port's value. Use
  `watch_analog.py` with both ports visible and operate one of them.

The checker warns about this whenever it sees a channel at either extreme.

## An analog sensor is stuck at one end

**Symptom.** An analog port reads 0.0% or 100% and never moves, or the
checker says `near zero` or `railed high`.

**Three different causes, in order of likelihood:**

1. **The sensor has its own gain control, and it is turned too far.** The
   **GSR board has a potentiometer on it**, and setting it is not optional —
   resting skin resistance varies enormously between people, and a setting
   that sits mid-range for one person pins at an end for the next. Hold the
   straps on, run `python3 tools/watch_analog.py A0`, and turn the trimmer
   until the reading sits somewhere in the middle. Do this **before** anything
   else in the polygraph, because `A0` is the lowest channel and a railed
   `A0` drags every other analog port with it.

2. **The sensor is legitimately at one end.** A potentiometer turned fully one
   way reads 0.0%, correctly. Operate it before you suspect the cable.

3. **Then, and only then, the cable.** Power off, reseat both ends, power on.

## The GSR moves the wrong way

**Symptom.** You expect the number to go up when someone is startled. It goes
down.

**Cause.** The board measures **resistance, not conductance**. More sweat
means less resistance. So arousal most likely reads as the number falling, and
anything you built assuming "up means stressed" is inverted.

**Fix.** Do not assume a direction — measure it, in ten seconds. Watch `A0`
and have someone take a sharp breath in and hold it, which provokes a response
reliably:

```bash
python3 tools/watch_analog.py A0
```

Whichever way the trace moves is "more aroused" for your setup. Write it down
and use that sign. We have deliberately not claimed a direction anywhere in
the code: `GSR.delta` is signed and uninterpreted.

## The EMG shows nothing

**Be warned before you start:** this is the one sensor we could not get a
convincing response from while building the kits. The code is verified — the
envelope reads 78 times higher on electrodes than on an empty channel, so it
is measuring a real signal and not amplifying noise — but a clench never
produced a clearly repeatable change for us. If it beats you, it is not
because you are doing it wrong.

**First, confirm the electrodes are coupling at all.** Three leads, two on the
muscle and one on a bony spot:

```bash
python3 tools/watch_analog.py A6
```

Clench and release. A large swing means you have it right; almost none means
the reference lead is not on the bone.

**Do not trust lead colours.** Seeed ship two versions of this cable and the
colours are *remapped* between them — red and black swap meaning. Tutorials
naming colours are a coin flip. There are only three leads, so try the
reference on each in turn; at most three attempts. Then put a piece of tape on
whichever one works. Swapping the other two is harmless: the pair is
differential, and exchanging them inverts a signal the code rectifies anyway.

**If it still will not respond**, in order of what is most likely to help:

1. **Use the forearm, not the bicep.** Make a fist and the flexors on the
   underside of your forearm are the ones that move. They are shallow and easy
   to isolate; the bicep sits under more fat. Nearly every EMG tutorial uses
   the forearm, and that is probably not an accident.
2. **Move a different lead to the bony spot.** See above — this is the
   cheapest thing left to try.
3. **Use fresh electrodes.** Contact resistance rises sharply once one has
   been peeled off and restuck.
4. **Prepare the skin.** Clean and dry, and not over hair.

**And if it beats you anyway:** two working sensors beat three flaky ones. The
GSR and the ear clip both work well, and the polygraph's concealed-information
demo runs on the GSR alone. A two-signal polygraph is a complete project.

## The ear clip reports no beats

**Symptom.** No pulse at all, or `no pulses detected` from the checker.

**Fix, in order:**

1. **Give it longer and hold still.** It takes several seconds to find a pulse
   at all. The checker allows fifteen seconds for this one sensor for exactly
   that reason. Movement swamps the signal.
2. **Reposition.** Earlobe or fingertip, firm but not tight. Too tight cuts
   off the flow you are trying to measure.
3. **Separate the sensor from the software.** The beat timing can be tested
   with no pulse involved at all — tap the button in a steady rhythm:

   ```bash
   python3 tools/watch_pulse.py --pin 16
   ```

   If tapping produces a plausible BPM and the ear clip does not, the code is
   fine and it is the clip or its contact. That halves the search immediately.

`watch_pulse.py` distinguishes "no beats at all" from "some beats, not enough
yet to report a rate" — different problems, so read which one you have.

One known limit: if the code loses every other beat, a true 120 bpm is
reported as 60. A rate that looks suspiciously like exactly half is worth a
second look.

## A button or switch never registers

**Symptom.** `never changed state`, or your code never sees a press.

**For the magnetic switch on `D22`: you probably do not have a magnet.** The
Grove Magnetic Switch is the reed switch alone — no magnet in the package. Any
small magnet works, including a fridge magnet. Find one before you need it. We
had the kits built before noticing this, so if your bag has no magnet, that is
expected rather than missing.

**For the button on `D16`:** power off, reseat both ends of the cable, and
check it is in a `D` socket. A digital input with nothing connected reads the
same as a button nobody is pressing, so the read-only checker cannot tell them
apart — only `-i`, which watches the pin while you press, can.

## GPIO busy

**Symptom.** A program dies immediately with `GPIO busy`, "device is already
in use", or a `gpiozero` lock error. It reads like a hardware fault. It is
not.

**Cause.** Another program still holds the pin. Usually a previous run that
was killed hard rather than stopped cleanly, which leaves the LED and button
claimed.

**Fix.**

```bash
pgrep -af python3        # find it
kill <pid>               # not kill -9: it needs to unwind to release the pins
```

Stop programs with **`Ctrl-C`**, which lets them release their pins. The
plotter handles being terminated as well, but anything killed with `-9` will
leave this mess behind.

## One I2C sensor is missing

**Symptom.** One device reports `no response` while the others are fine.

**Check these, in order:**

1. **Is it in an `I2C` socket?** There are only three, they are labelled
   `I2C`, and a sensor in an `A` or `D` socket is silent with no error of any
   kind. Four I2C parts (display, accelerometer, temperature, distance)
   compete for three sockets, so something has to come out.
2. **Is it fully seated?** Half-seated is silent, not noisy.
3. **Re-run `verify_kit.py`** rather than a scan you wrote yourself. This
   matters more than it sounds — see below.

**If you wrote your own bus scan and it found nothing:** your scan is probably
wrong. A bare read is not enough to find every device. The SHT40 **refuses** a
plain read, because it has nothing to return until it is told to measure, and
only answers a zero-length write:

| Address | `read_byte` | `write_quick` |
| --- | --- | --- |
| 0x44 SHT40 | **no answer** | **answers** |
| 0x19 accelerometer | answers | answers |
| 0x3C display | answers | answers |

`verify_kit.py` tries both. We lost time to exactly this — a hand-rolled
one-liner reported the temperature sensor as absent, twice, while the kit's own
checker had it right all along.

**The addresses, for your own code:**

| Address | Device |
| --- | --- |
| 0x04 | Grove Base Hat (the ADC) |
| 0x19 | Accelerometer (LIS3DHTR) |
| 0x29 | Distance sensor (VL53L0X) |
| 0x3C | OLED display |
| 0x44 | Temperature / humidity (SHT40) |

## The display stays blank

**Symptom.** Code runs, no error, nothing on the screen.

**An I2C write returning without error is not pixels lighting up.** The
display can be absent and your program perfectly happy.

**Fix.**

1. Confirm `0x3C` appears in the checker's I2C section. If it does not, see
   [One I2C sensor is missing](#one-i2c-sensor-is-missing).
2. Run the display's own test, which stays on screen until you stop it rather
   than flashing past while you are looking elsewhere:

   ```bash
   python3 tools/test_display.py              # live clock, counter, sensors
   python3 tools/test_display.py --patterns   # geometry, one keypress at a time
   ```

   The patterns are chosen to fail visibly: a border, text, the four corners, a
   moving bar, an inverted block. If some appear and others do not, say which —
   that is a different fault from a blank screen.

3. If you are drawing your own graphics, remember that nothing appears until
   you push the buffer to the screen. `Display.show()`, every frame.

## No sound

**Symptom.** `aplay` or a project runs with no complaint whatsoever, and you
hear nothing.

**Cause, nine times out of ten.** The Pi's default audio device is **HDMI**,
not your USB speaker. The sound played perfectly, into a cable nobody is
listening to. Silence with no error message is the signature of this, not of a
broken speaker.

**Fix.** Use the kit's tone code, which finds the USB card by name itself:

```bash
python3 projects/theremin/tone.py
```

If you are calling ALSA directly, name the device:

```bash
aplay -l                                   # find the USB card
speaker-test -D plughw:UACDemoV10,0 -t sine -f 440 -l 1
```

Address it by **name**, not by index — the index moves when USB devices
enumerate in a different order.

**If the Pi's side is confirmed and you still hear nothing**, the remaining
candidates are the speaker's own volume wheel and its USB power lead. Both
have caught us.

## The distance sensor jumps or stutters

**Symptom.** Readings are mostly sensible with occasional huge values, or a
note that stutters several times a second.

**Cause.** When the sensor sees nothing in range it returns the literal value
**8190** and raises no error. Worse, 8190 also turns up scattered between
perfectly good readings, in 5–8% of samples. So a single bad reading does not
mean your hand has gone.

**Fix.** Do not treat one bad sample as "nothing there". The kit's filter
rides through up to three consecutive bad samples on the last good value and
only reports silence on the fourth. If you are reading the sensor yourself,
discard 8190 and do the same.

Also expect roughly **20 mm of jitter** at the default settings, which is an
order of magnitude more than you would guess. Smoothing is not a nicety —
nothing is playable without it. The kit averages three readings, about 120 ms.

## Close-up distances read far too low

**Symptom.** Your hand is 90 mm away and the sensor says 25 mm.

**Cause.** A short measurement timing budget does not merely add noise around
the right answer — it reads **systematically low**. Measured against one fixed
target at a true 90 mm:

| Timing budget | Rate | Reads 90 mm as |
| --- | --- | --- |
| 20000 µs | 40 Hz | 7–25 mm |
| 34529 µs (default) | 25 Hz | 66 mm |
| 100000 µs | 10 Hz | 88 mm |
| 200000 µs | 5 Hz | 90–91 mm |

**Fix.** If the actual millimetres matter to your project, turn the budget up.
If you need speed and only care that the number rises and falls smoothly — a
theremin, a proximity trigger — the default is right and the near-end
compression is inaudible.

The theremin deliberately keeps the default and starts its playable range at
30 mm for this reason.

## The buzzer does nothing

**The buzzer only works in the `PWM` socket.** One socket, one part. It is
silent in any other socket, with no error.

Then:

```bash
python3 tools/test_outputs.py
```

which drives the LED and the buzzer in turn and asks you what you saw and
heard.

## Nothing will install

**Symptom.** `pip install` fails with a certificate error. `apt-get update`
fails with `Clearsigned file isn't valid, got 'NOSPLIT'` and, more helpfully,
`(does the network require authentication?)`. Meanwhile the Pi has an address,
a default route and working DNS, and looks online by every test short of
actually fetching something.

**Cause.** A captive portal. The network answers **every** request with its
own registration page instead of passing it to the host you asked for. The
certificate offered for `pypi.org` is the university's own.

**This is not the clock**, which is the usual suspect for TLS failures on a Pi
with no real-time clock, and we wasted an afternoon on it. Nor is it
under-voltage.

**What does not fix it:** turning off certificate verification. The portal is
not a proxy that will pass your traffic once trusted — it is answering instead
of the real host, so a trusted connection to it still returns a redirect
rather than a package index.

**"But it was working this morning."** Then it is still probably a portal,
because these sessions expire. On Ohio's guest network one survived three
reboots but not five days: the kit was fetching HTTPS cleanly seconds before a
reboot and was captive seconds after, with nothing changed at its end. Nothing
you did broke it. Re-accept it.

**Do not trust `nmcli` here.** On a kit where every HTTPS request was being
intercepted, `nmcli -terse -fields CONNECTIVITY general` still answered
`full`. That is why `wifi_login.py --check` fetches a URL whose answer it
already knows and compares, instead of asking NetworkManager.

**Fix.** If the network has a page you would normally click "accept" on, you
can do that from the terminal:

```bash
python3 tools/wifi_login.py --show      # read it first, changes nothing
python3 tools/wifi_login.py             # then accept
```

Give it the twenty seconds it asks for. The network takes a few seconds to
start passing traffic after the accept is posted, and the script waits that
out rather than declaring failure early.

`wifi-portal.md` covers that, including what to do if it asks for a username.

If there is no accept page, the device needs registering on the network, which
is not something you can do from the Pi -- ask an organiser. Everything the
three projects need is already installed, so you should not need the internet
to build.

## The Pi answers ping, but SSH just hangs

**Symptom.** `ping` to the Pi's address works, every packet comes back, and
then `ssh` sits there until it times out. No "connection refused", no
password prompt, nothing. A plain HTTP server on the Pi behaves the same way.

**Cause, nine times out of ten: the Pi is behind the wifi portal.** An
unauthenticated client gets ICMP but has its TCP dropped silently. The Pi is
on the network, has an address, and answers ping -- it simply is not allowed
to carry a connection yet.

**It is almost certainly not client isolation.** Measured on 30 November, a
laptop and a kit both on `OHIO University Guest` and both through the portal
reach each other over SSH and `scp` without trouble. This project spent a week
believing otherwise, on exactly the symptom above, because the kit had not
been accepted yet.

**Fix.** On the Pi itself -- keyboard, or a cable, since you cannot SSH in:

```bash
python3 tools/wifi_login.py --check     # "Behind a portal" confirms it
python3 tools/wifi_login.py             # accept, then try SSH again
```

**If it is not the portal**, the other two causes this project has actually
hit, both with the identical signature:

- **A `.local` name resolving to a stale address.** `ping` prints the address
  it resolved; read it. If it is a `169.254.x.x` and you are on wifi, that is
  a cached cable address. `ipconfig /flushdns` and use the IP from the screen.
- **The Windows link-local routing fault.** Windows puts a `169.254.0.0/16`
  on-link route on *every* adapter, so the lowest-metric one can steal
  traffic meant for a link-local address. Only affects `169.254.x.x`
  addresses, never a `10.x` one. See `remote-workflow.md`.

**The rule.** "Ping works but TCP hangs" has had three different causes here
and filtering was never one of them. Read the address ping actually resolved,
then check the portal, before blaming the network.

## The screen shows text but nothing responds

**Symptom.** The display still shows the kit's name and address, so the Pi
looks like it is running. But SSH times out, or `ping` reports
`Destination host unreachable`.

**Cause.** The screen is not evidence that anything is running. The OLED
controller holds its own framebuffer and keeps driving the panel for as long as
it has power, with nothing on the Pi involved. The banner is drawn once at boot
by a program that then exits -- deliberately, so the screen is free for your
project to use.

So text on that screen tells you exactly one thing: **the board has power.** It
does not tell you the Pi finished booting, is still running, or has not
crashed. A working kit, a halted kit and a crashed kit look identical. The red
power LED tells you the same thing and no more.

`sudo shutdown -h now` is the usual way into this. It stops the operating
system, but a Pi 3B+ has no circuit that can switch off its own 5 V input, so
the board stays powered and the screen stays lit with a now-useless address on
it. **There is no remote way back from a halt** -- the power has to be removed
and reapplied by hand.

**Telling the three cases apart.**

| What you see | What it means |
| --- | --- |
| `ping` replies | The Pi is up. If SSH still hangs, that is the portal -- see [The Pi answers ping, but SSH just hangs](#the-pi-answers-ping-but-ssh-just-hangs) |
| `Destination host unreachable`, or 100% loss | Not on the network at all: halted, powered off, or wifi down |
| Nothing on the screen, with power applied | A different problem -- see [The display stays blank](#the-display-stays-blank) |

Note that those first two are opposites and easy to confuse. A kit stuck behind
the wifi portal **answers ping** and refuses TCP. A kit that is off or halted
does not answer ping at all.

**Fix.** Pull the power, wait a couple of seconds, plug it back in. The screen
blanks the instant power goes, and the banner redraws about 45 seconds after
power returns, once the kit has an address. That sequence -- dark, then the
name and address again -- is evidence of a real boot. The text that was sitting
there before you pulled the plug was not.

## A message to your phone never arrives

**Symptom.** The code posts to a push service, reports success or reports
nothing, and no notification appears.

**Two separate causes, and they look identical:**

1. **The Pi has no real internet** — see
   [Nothing will install](#nothing-will-install). On a captive network the
   outbound call dies quietly.
2. **You are waiting for something to connect *in*.** Nothing can reach your
   Pi from outside: not your laptop, not your phone, not the team next to you.
   A web page served from the Pi is not reachable, however correct the code is.

**Fix.** Read `outbound-only.md` before you design around a phone. It has a
working example that needs no account and no API key. Send data *out* to a
service that pushes to your phone; never expect anything to poll the Pi.

## A library is missing

**Symptom.** `ModuleNotFoundError`.

**Fix.** The checker names the exact install command for anything it finds
missing, so run it first:

```bash
python3 tools/verify_kit.py
```

Everything the three worked projects need is on the kit image already, so this
usually means you are on a card you reflashed yourself, or you have imported
something the kit does not use. Installing needs working internet — see
[Nothing will install](#nothing-will-install).

If you install anything yourself, note that pip will refuse without
`--break-system-packages` on this OS, and that Blinka needs `gpiod` 2.2.2 or
newer while the OS ships 2.2.1.

---

## The one rule behind half of this page

Nearly every expensive problem in the kit has the same shape: **a reading that
looks right and is not.**

An empty analog port reads half scale. A disconnected input reads the same as
an unpressed button. A sensor in the wrong kind of socket is silent rather
than noisy. An I2C write that returns without error is not pixels on a screen,
and ALSA accepting audio is not sound leaving a speaker. A screen still showing
its boot banner is not a Pi that is still running. None of these produce
an error message. All of them produce something plausible.

Those last two are not sensors at all, which is the point: the shape is not
limited to the hardware. A kit stuck behind the wifi portal answers ping and
refuses SSH, and that looked like the venue isolating clients for a week.

So when you are stuck, stop reading values and start changing the world:

- Operate the sensor and watch the number — `watch_analog.py`, `-i`.
- Compare against a port with nothing in it, which tells you what "nothing"
  looks like today on this hat.
- Test the software against something you control, like the button, before
  blaming the sensor.
- And when the kit's own tool disagrees with a quick check you wrote, the
  quick check is wrong until proven otherwise. That one cost us two wrong
  answers in a row.
