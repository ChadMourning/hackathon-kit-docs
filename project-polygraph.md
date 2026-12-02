# Project: Polygraph

Read signals from a person's body -- skin conductance, heart rate, muscle
activity -- and display them live. Ask someone questions and watch the traces
move.

The hardest of the three, because biological signals are genuinely messy. Build
one of the others first if you want something working quickly.

## A word on what this is not

A real polygraph does not detect lies, and neither will this. It detects
arousal: being startled, concentrating, or feeling put on the spot all look
identical to being untruthful. That is exactly why polygraph evidence is
inadmissible in most courts.

This makes a better project, not a worse one. Building something that visibly
responds to a person and then explaining *why its obvious interpretation is
wrong* is a stronger demo than pretending it works. Judges notice.

## Parts

Numbers match the master parts list, so this doubles as a picking list.

| # | Part | Port | Role |
| --- | --- | --- | --- |
| 1 | Grove Base Hat for Raspberry Pi | GPIO header | Everything else plugs into this |
| 8 | Grove GSR (Galvanic Skin Response) Sensor | `A0` | Skin conductance -- changes with sweat |
| 9 | Grove Ear-clip Heart Rate Sensor | `D5` | One pulse per heartbeat |
| 10 | Grove EMG Detector | `A6` | Muscle electrical activity |
| 11 | Extra disposable snap electrodes | -- | Spares for #10; they are single-use |
| 5 | Grove 3-Axis Accelerometer (LIS3DHTR) | any `I2C` | Detect fidgeting and movement |
| 7 | Grove Rotary Angle Sensor (P) | `A2` | Sensitivity or threshold control |
| 6 | Grove Red LED | `D18` | Flash on each heartbeat |
| 4 | Grove Button | `D16` | Mark a question, or start a session |
| 3 | Grove Buzzer | `PWM` | Audible cue |
| 2 | Grove OLED Display 0.96" | any `I2C` | Live traces |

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

One power-down, every part, one check at the end. This project uses more of the
kit than the other two -- nine parts -- so work through the list rather than
reaching for whichever cable is nearest.

**Do all the wiring with nobody attached to anything.** Electrodes, straps and
the ear clip go on a person at step 9, once the Pi is up and the checker is
happy. There is no hazard in doing it the other way round; it is simply that
debugging a wiring fault is much harder with a volunteer tethered to the board.

**Two notes on the EMG before you start.** Put its electrodes on a forearm or a
calf -- not across the chest, and not on anyone with a pacemaker or any other
implanted electronic device. And the snap electrodes are single-use: they stop
sticking once peeled, so do not open them while you are still plugging cables
in. Item 11 is a spare pack, not an unlimited one. There are three of them, and
getting them on correctly has a section of its own below.

1. **Shut the Pi down and unplug it.** Run `sudo shutdown -h now`, wait for the
   green light to stop flickering, then pull the power. Connecting anything to
   a live I2C bus can leave the bus wedged until the next reboot, and you will
   spend that reboot blaming a sensor.

2. **Take out anything from another project that is not on the list below.**
   Nothing here conflicts with the theremin's distance sensor, so that one can
   stay if you like -- this project needs only two of the three `I2C` sockets.
   The tamper monitor's light sensor and magnetic switch are on ports this
   project does not use either, so they are harmless. Remove them anyway if
   you would rather not wonder later which cable is which.

3. **Plug in the three analog sensors.** Each goes in one specific socket:

   | Part | Socket |
   | --- | --- |
   | GSR (galvanic skin response) | `A0` |
   | Rotary angle sensor | `A2` |
   | EMG detector | `A6` |

   The Hat has four analog sockets and all of them accept any plug, with no
   error if you get it wrong -- just a sensor that reads nothing meaningful.

   Worth knowing, since this project is the one where it could matter: the Hat
   scans its analog channels in order and carries a little charge between them,
   so `A2` influences `A6` slightly. Measured here it is about 0.6% of full
   scale, which is noise next to anything the EMG does, so you can ignore it --
   but take your EMG baseline with the knob roughly where you intend to leave
   it, rather than winding it end to end afterwards.

4. **Plug in the three digital parts.**

   | Part | Socket |
   | --- | --- |
   | Ear-clip heart rate sensor | `D5` |
   | Button | `D16` |
   | Red LED | `D18` |

5. **Plug the buzzer into `PWM`.** It has its own socket, labelled, and it is
   the only thing that goes there.

6. **Plug the OLED display and the accelerometer into any two `I2C` sockets.**
   Either way round; there are three sockets and I2C devices identify
   themselves by address, so the Pi does not care which is which.

7. **Push every plug fully home.** You should feel each one stop. Nine
   connectors is enough that one half-seated plug is likely, and a half-seated
   plug looks exactly like a seated one.

8. **Power the Pi back on and check the lot:**

   ```bash
   cd ~/hackathon-kit
   python3 tools/verify_kit.py -i
   ```

   The `-i` matters more here than anywhere else in the kit. Three of these
   sensors sit on ports that read a plausible-looking number whether or not
   anything is attached, so only the interactive run -- which asks you to
   operate each one and watches the value follow -- can tell you they work.

   It will ask you to press the straps onto two fingers, clench the muscle
   under the EMG electrodes, clip the ear sensor on, turn the knob and press
   the button. Do each one properly; a half-hearted press proves nothing.

   One caveat, honestly flagged: the movement thresholds for the GSR and EMG
   checks have not yet been measured against real sensors, only the knob's and
   the light sensor's have. If one of those two reports a failure that you
   think is wrong, it may be the threshold rather than the sensor. Watch the
   raw number instead and judge for yourself:

   ```bash
   python3 tools/watch_analog.py A0 A6
   ```

9. **Now attach the sensors to a person.**

   - **GSR:** two straps, two fingers of the same hand. There is a knob on the
     board that needs setting -- see below.
   - **Ear clip:** on an earlobe, not a fingertip. It needs several seconds to
     settle and loses the pulse if the wearer moves or talks.
   - **EMG:** three electrodes, not two. See below -- it is the only part of
     this that is genuinely fiddly.

10. **Check you can actually see a heartbeat:**

    ```bash
    python3 tools/watch_pulse.py
    ```

    Hold still and wait. It needs four beats before it will report a rate at
    all, and it tells you which of "no beats", "not enough beats" and "a rate"
    it is currently in. If it shows nothing after ten seconds, try
    `--pin 16` and tap the button in a steady rhythm instead: if that reports a
    rate, the beat-timing code is fine and the problem is the clip or its
    contact.

11. **Record a baseline before you interpret anything.** Every one of these
    signals is meaningless in absolute terms -- one person's resting skin
    conductance is nothing like another's, and the same person differs between
    morning and afternoon. Sit still for five seconds, capture that as normal,
    and work in deviations from it. The code does this for you; the point is
    not to skip it and then wonder why your numbers mean nothing.

### Applying the EMG electrodes

There are **three** electrodes. Two read the muscle as a pair, and the third is
a reference the other two are measured against.

**Ignore the lead colours, including any instructions you find online.**
Seeed ships this sensor with two different cables, and the colours are not
merely renamed between them -- they are remapped, with red and black swapping
places:

| older cable | newer cable |
| --- | --- |
| red | black |
| white | blue |
| black | red |

Seeed's own note says the two "functions are completely identical, only the
colors are different". So a tutorial saying "red goes on the muscle" is a coin
flip, and the two colours most likely to be confused are exactly the two that
swap. Work it out on your own kit instead -- it takes about a minute.

1. **Clean and dry the skin** where the electrodes will go. Skin oil is the
   most common reason a perfectly good electrode reads nothing.

2. **Stick two electrodes on the muscle belly**, about 2-3 cm apart, lined up
   along the direction the muscle fibres run. The forearm muscle that moves
   when you clench your fist is the easiest one to find and the easiest to
   demonstrate.

3. **Stick the third on a bony spot nearby** -- the point of the elbow, or the
   knob of the wrist. Somewhere with as little muscle under it as possible.

4. **Connect any two leads to the muscle pair and the remaining one to the
   bony electrode.** Which two you choose does not matter yet; that is what
   step 5 settles.

5. **Find out whether you guessed right.** With the Pi running:

   ```bash
   python3 tools/watch_analog.py A6
   ```

   Clench the muscle hard for two seconds, relax for two, and repeat. Press
   `Ctrl-C` and read the swing it reports.

   - **A large swing** -- the number clearly moves when you clench and settles
     when you relax -- means the lead on the bony electrode is the reference
     and you are done.
   - **Almost no swing**, or a number that drifts without tracking your
     clenching, means the reference lead is on the muscle instead. Move a
     different lead to the bony electrode and try again.

   There are only three leads, so there are only three things to try and you
   will usually hit it first or second time. Label the reference lead with a
   twist of tape once you find it, because the next person will not know
   either.

**Swapping the other two does not matter.** The pair is differential, so
exchanging them inverts the signal, and the code takes the size of the
deviation rather than its direction. If you find the reference and the readings
look sensible, there is nothing further to get right.

**If nothing works at all**, before suspecting the board: re-stick the
electrodes. A peeled-and-replaced electrode has roughly half the grip and
several times the contact resistance, and contact dominates everything else in
this project.

### Applying the GSR straps

Two velcro straps, each with a metal contact, on **two fingers of the same
hand**. Index and middle is the usual pair, on the non-dominant hand so your
volunteer can still do something with the other one.

1. **Metal against the pad of the finger**, the fleshy side, not the nail.

2. **Snug, not tight.** This is the single biggest thing you control. Contact
   pressure changes the reading more than any question you could ask, so a
   strap that slowly tightens or works loose will swamp whatever you are
   trying to measure. Fasten it once and leave it alone.

3. **Wait a minute before trusting anything.** The reading drifts steadily for
   the first minute or so as the skin under the contacts warms up and starts
   to perspire slightly. That drift is not your volunteer getting nervous, it
   is the sensor settling. Take your baseline after it, not during it.

4. **Set the knob on the sensor board.** The GSR module has a small
   potentiometer on it, and it is there because people differ enormously --
   the same circuit that sits mid-range on one person pins at an end on
   another. Watch the reading and turn it until a resting hand sits somewhere
   near the middle of the range:

   ```bash
   python3 tools/watch_analog.py A0
   ```

   Aim for something like 40-60%. There are two reasons, and the second is
   specific to this kit. The obvious one is headroom: pinned at 0% or 100%,
   the interesting part of the signal is clipped off and no amount of clever
   code gets it back. The less obvious one is that `A0` is the **lowest**
   analog channel, and the Hat's crosstalk runs from lower channels to higher
   ones -- so a GSR pinned at an extreme does not just lose its own signal,
   it drags the knob on `A2` and the EMG on `A6` with it.

5. **Find out which way it moves**, because it is probably not the direction
   you expect. Seeed are explicit that this sensor measures *resistance*
   rather than conductance, and the two run opposite ways: more sweat means
   less resistance. So a startle response may well show up as the number going
   **down**.

   Do not take my word for it or theirs -- it takes ten seconds to check on
   your own kit. With `watch_analog.py A0` running, have your volunteer take a
   sharp breath in and hold it. That is a reliable way to provoke a response,
   and you will see which way the trace moves. Whichever it is, that direction
   is "more aroused", and now you know the sign of everything else you build.

**Nothing to get wrong with the wiring itself.** Unlike the EMG, the two
straps are interchangeable -- there is no reference electrode and no polarity.
If the sensor reads something sensible and moves when it should, it is right.

### If something does not show up

- **Check the socket label first, every time.** `A0` GSR, `A2` knob, `A6` EMG,
  `D5` ear clip, `D16` button, `D18` LED, `PWM` buzzer. Read the label on the
  Hat rather than counting along the row or using whichever socket the cable
  reaches comfortably. This is the cause more often than everything else here
  put together.
- **Does the checker still report `0x04 Grove Base Hat`?** If the whole I2C bus
  has gone quiet, the problem is the Hat or how it sits on the GPIO header, not
  any single sensor. The checker says so explicitly when it sees an empty bus.
- **Reseat the cable** at both ends -- pull it right out and push it back,
  rather than nudging it.
- **A body sensor that reads a steady number and never moves** is almost always
  contact, not wiring. Before changing anything electrical, take it off and put
  it back on properly.
- **The EMG is the fussiest part of the kit.** Expect to spend most of your
  debugging time on it, and remember that two working sensors make a better
  demo than three flaky ones.

## How it works

Three signals read in a loop, drawn as traces, with a button to mark the moment
you asked something. The sensing is the easy part; deciding what counts as a
response is the project.

Start here:

```bash
cd ~/hackathon-kit
python3 projects/polygraph/plot.py
```

### Why it looks dead at first

The commonest reaction to these sensors is that they do not work. They almost
certainly do. A skin response is roughly **one to three percent** of the
sensor's full range, so on a 0-100% axis it is a flat line -- and if you sit
still and watch the raw number, nothing will happen, because nothing is
supposed to.

`plot.py` scales each trace to its own recent range instead, which turns that
flat line into something you can read.

It will not scale all the way down, though, and that is deliberate. Scale a
genuinely flat signal to its own minimum and maximum and you magnify the noise
floor until it fills the screen, so a disconnected sensor produces a dramatic
and completely fictional trace. Each trace has a floor and prints `flat` when
the real range is smaller than it. **`flat` means nothing is happening**, which
is information rather than a fault.

### The three signals

**Skin (`A0`)** is slow. It responds over seconds, not milliseconds, so the
signal is in the trend and not in any individual sample. It is also the one
that carries most of what this project detects.

**Muscle (`A6`)** is fast -- an alternating signal roughly in the 20-500 Hz
band, centred on a resting level -- and is shown as an *envelope*: how far it
is deviating, regardless of direction.

The order of those two operations is the whole thing, and it is easy to get
backwards. **Rectify each sample first, then average.** Smoothing the signal
and then measuring how far the smoothed value has moved sounds like the same
operation and is not: it averages a signal that swings equally either way, so
the result is near zero however hard you clench. That bug was in this code,
and it reported a muscle doing real work as `0.1` while the raw channel was
carrying sixteen times the variance of an empty one.

**Pulse (`D5`)** comes from the median interval between beats rather than a
count of them, so one missed beat does not halve the reading. The LED flashes
on each detected beat -- watch it rather than the number, because that is how
you tell a bad reading from a bad algorithm.

### Running a session

1. **Sit the subject down and let the sensors settle.** A full minute. The
   first thirty seconds of any GSR trace is the skin warming under the
   contacts, not the subject's state of mind.

2. **Take the baseline** -- `plot.py` does this for you at startup. Nobody
   talks during it.

3. **Ask a few boring questions first.** What day is it, what colour is the
   table. These are controls: they tell you what *this person's* response to
   simply being asked a question looks like, which is never zero. Someone who
   spikes at "what day is it" will spike at everything.

4. **Press the button as you ask each real question**, not after. The marker
   needs to line up with the stimulus.

5. **Wait.** A skin response peaks somewhere between one and five seconds after
   the question, so leave eight or so before the next one. Rushing produces
   responses you cannot attribute to anything.

6. **Read the peak, not the instant value.** After each marked question the
   display shows the largest change since the marker. That number is the
   response.

### The demo that actually works

Asking someone to lie and watching for it is a bad demo, because it mostly does
not work and your audience will suspect you of cherry-picking. Do this instead:

1. The subject picks a number from one to five and keeps it to themselves.
2. You ask, in order: "Is it one?" "Is it two?" and so on.
3. They answer **no** to every single one. One of those answers is a lie, and
   crucially, you do not know which.
4. Mark each question with the button and compare the five peaks.

Their number usually shows the largest response. This works far better than
lie-detection framing, and the reason why is the interesting part: it is not
detecting the lie. It is detecting **recognition**. Hearing your own number
produces a response whether you lie about it or not -- you would see the same
spike if they answered honestly.

That distinction is worth putting in your presentation, because it is the
difference between a party trick and understanding what you built. The
technique is real and has a name -- the Concealed Information Test -- and it is
the one polygraph-adjacent method with genuine scientific support, precisely
because it tests for knowledge rather than for deception.

### When a sensor genuinely is not working

Separate "flat because nothing is happening" from "flat because it is broken",
because they look identical:

- **Skin:** have the subject take a sharp breath in and hold it while you watch
  `python3 tools/watch_analog.py A0`. That reliably provokes a response within
  a few seconds. No movement at all means check the strap contact, then the
  knob on the sensor board.
- **Muscle:** run `plot.py` and clench hard for two seconds. The muscle trace
  should jump visibly and report a range in the tens of percent -- measured on
  a working setup, resting twitches alone gave 41%. A trace that stays near
  zero while you clench means the reference electrode is in the wrong place;
  see "Applying the EMG electrodes" above. Note that the *raw* channel is a
  poor test, because it is noisy at rest whether or not the electrodes are on
  anybody: an 8% raw range tells you nothing by itself.
- **Pulse:** `python3 tools/watch_pulse.py`, and compare it against a watch or
  a finger on your wrist. It is the one sensor here with an easy ground truth,
  so use it.

## Things worth knowing before you start

**Every one of these sensors needs skin contact, and contact dominates the
signal.** A loose electrode produces larger swings than any question you could
ask. Before concluding anything about your code, check the contact.

**Absolute values mean nothing.** One person's baseline skin conductance is
wildly different from another's, and the same person differs between morning
and afternoon. Only *changes from that person's own baseline* carry
information. Record a baseline for a few seconds first and work in deltas.

**GSR is slow.** Skin conductance responds over seconds, not milliseconds. If
you sample it fast and plot every sample you will see noise; the signal is in
the trend.

**The ear clip needs stillness and patience.** It takes several seconds to
settle and loses the pulse if the wearer moves or talks. Count pulses over a
window rather than trying to time individual beats, and expect to discard
readings.

**EMG is the fussiest, and we could not get a convincing response from it
during the build.** That is worth saying plainly so you do not assume you are
doing something wrong: with correct wiring, verified code and a textbook
placement on the bicep, clenching never produced a clear repeatable signal.
The things we did not get round to trying, best first: use the **forearm**
rather than the bicep, since those muscles are shallower and nearly every EMG
tutorial uses them; try a different lead as the reference; and use fresh
electrodes, because contact resistance climbs sharply once one has been peeled
and restuck.

If you are short on time, two working sensors beat three flaky ones. The GSR
and the heart rate sensor are both reliable, and the number-guessing demo
needs only the GSR, so a polygraph built on two signals is a complete
project rather than a compromised one.

## Ideas for taking it further

- **Plot a baseline band.** Shade the normal range on the display so deviations
  are visible at a glance rather than needing interpretation.
- **Flash the LED on each heartbeat.** Immediate, legible feedback that the
  sensor is working -- and the single easiest way to tell a bad reading from a
  bad algorithm.
- **Score the response.** Combine the three signals into one number and show it
  rising and falling. Be explicit in your demo about what it does not mean.
- **Make it a game.** Two players, one asks questions, the audience guesses
  from the traces. Far more engaging than a static display.
- **Log a session.** Save the traces and replay them afterwards, so you can
  develop against recorded data instead of recruiting a volunteer every time.
  This will save you more time than anything else on this list.

## If something does not work

`troubleshooting.md` is organised by symptom. This project has the kit's
most awkward sensors, so start there rather than in your code:

- **The GSR pinned at one end** -- the board has its own trimmer and setting it
  is not optional. See *An analog sensor is stuck at one end*.
- **The GSR moving the opposite way to what you expect** -- it measures
  resistance, not conductance. See *The GSR moves the wrong way*.
- **The muscle sensor showing nothing** -- read *The EMG shows nothing* before
  you spend an afternoon on it. We could not get a convincing response from it
  while building the kits, and that section says what we would try next.
- **No heartbeat** -- the beat timing can be tested with the button instead of
  the ear clip, which tells you immediately whether it is the code or the
  contact. See *The ear clip reports no beats*.
