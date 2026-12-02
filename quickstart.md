# Quickstart

One page. Read it at the start, then go to your project's guide.

## What you have

A Raspberry Pi with a Grove Base Hat on top, a bag of sensors, and a USB
speaker. One kit per team, every kit identical. You will also need **your own
laptop** — there is no monitor or keyboard for the Pi.

Bring a small magnet if you want to use the magnetic switch. The kit does not
include one.

## 1. Power on, and read your screen

Check the small OLED display is in a socket marked **I2C**, then plug the Pi
in. The red light stays on; the green one flickers while it boots. Give it
about forty seconds.

Then the screen tells you who your kit is and how to reach it:

```
kit-0199
b8:27:eb:77:54:cc

ssh hack@
10.233.228.59
```

The first line is your kit's name, derived from the board itself -- no two
kits in the room share it. The second is its **wifi MAC address**, and step 2
is about that. Write both down, because the screen is yours to use the moment
you start building and that text will be the first thing you overwrite.

If you want it back later:

```bash
sudo systemctl start kit-banner
```

If it says `no network yet`, give it another half minute, then ask an
organiser -- that one is ours to fix, not yours.

Do all your sensor plugging and unplugging **with the power off**. Connecting
a sensor to a live bus can leave it stuck until the next reboot, and you will
spend that reboot blaming the sensor.

## 2. Register your kit, or nothing can reach it

**Do this before anything else.** Until it is done, your kit answers a ping
and refuses every connection, which looks exactly like a broken board.

From a laptop or phone **on eduroam**, go to **wireless.ohio.edu**, sign in
with your OHIO account, and register the MAC address from the middle line of
your screen. There is no limit on how many devices you can register and it
takes about a minute.

Your kit stays on `OHIO University Guest`. What registration changes is the
pool it sits in: guest clients cannot open connections to each other, and a
registered device lands where they can.

Two things people get wrong:

- **Register the MAC on the screen**, which is the wifi one. The kit has a
  second MAC for its ethernet socket, both start `b8:27:eb`, and the ethernet
  one does nothing here.
- **Your own laptop has to be on eduroam too**, not on guest, or you are back
  on the wrong side of the same filter.

The bottom line of the screen will change once registration takes effect,
because your kit moves to a new address. The screen redraws itself. If it has
not changed after a couple of minutes, power-cycle the kit.

## 3. Get a terminal on the Pi

Type what the screen says now, from a terminal on your own laptop --
PowerShell on Windows, Terminal on a Mac:

```bash
ssh hack@10.233.228.59       # the address from your screen
```

**Use the address, not the name.** `kit-0199.local` is easier to remember and
it will not work here: campus guest wifi does not pass the multicast that
`.local` names need. Measured, not guessed. The name works on a home network
or over a cable, which is why your screen shows you the address instead.

Everything else in this guide is typed into that terminal. **Your code lives on
the Pi, not on your laptop** -- see `editing-code.md` for the three ways to work
that way, from "just use nano" to driving the Pi from your own editor.

There is nothing to compile and nothing to cross-compile. It is all Python, and
Python runs where it lands.

`cheat-sheet.md` is the whole library on one page. Keep it open.

## 4. Check the kit before writing any code

```bash
cd ~/hackathon-kit
python3 tools/verify_kit.py -i
```

**The `-i` is the whole point.** Without it the checker can only tell you the
Pi can *talk* to the hardware. With it, it asks you to turn the knob, press the
button, cover the light sensor, and watches the numbers follow.

That difference matters more than it sounds. An unplugged analog port reads
about half scale and a disconnected pin reads the same as a button nobody is
pressing, so a sensor that is not there produces a perfectly plausible number.
Only moving something and seeing the number move proves anything.

Read the marks as:

| | |
| --- | --- |
| `[+]` | working |
| `[!]` | responds, but not proven — usually "re-run with `-i`" |
| `[x]` | broken, missing, or in the wrong socket |

**Fix every `[x]` before you write a line of code.** A wiring fault that
reaches your program looks exactly like a bug in your program, and you will
spend an hour in the wrong file.

## 5. Try one part on its own

There is a one-file script for every part in the kit, in `examples/`. Each one
does the smallest thing that works and prints what it sees:

```bash
python3 examples/knob.py                      # turn it, watch the number
python3 examples/display.py "hello world"     # any text you like
```

`examples/README.md` lists all fourteen with the socket each one uses. They are
worth five minutes before you design anything, and they are the fastest way to
settle "is it my wiring or my code?" later — copy one and build on it.

## 6. Pick something to build

Three worked examples, each with its own guide in `docs/`:

| Project | What it does | Hardest part |
| --- | --- | --- |
| **Theremin** | Hand distance becomes pitch | Nothing much — start here if you want something working fast |
| **Tamper monitor** | Alerts your phone when something is moved, opened or heated | Deciding what counts as an event |
| **Polygraph** | Reads skin response, pulse and muscle activity | The sensors are genuinely messy |

**Or build something else.** These are worked examples, not a menu. The kit
senses distance, light, temperature, humidity, movement, magnetism, a knob, a
button, and three kinds of body signal; it can answer with sound, light, a
small display, and a message to your phone. If you have a better idea, build
that. The examples exist so nobody starts from a blank page.

## 7. Two rules that shape every idea

**Nothing can connect *in* to your Pi.** Not your laptop, not your phone. Your
Pi can send data out to the internet, and that works fine, but nothing can
reach it from outside. So no project can rely on another device connecting to
it — no web page you visit, no app that polls it. Send data *out* instead.
`outbound-only.md` shows how, and is worth reading on day one if your idea
involves a phone.

**You have three `I2C` sockets and that is the scarcest thing in the box.**
The display, the accelerometer and the temperature sensor each need one. Plan
around it before you design something needing a fourth.

## When something does not work

1. Re-run `verify_kit.py -i`. Most problems are a cable, and it will say so.
2. Check the socket label on the Hat, not the one you meant to use.
3. Run that part's script from `examples/`. If it works there and not in your
   code, the wiring is fine and the problem is yours — which is worth knowing.
4. `Ctrl-C` stops any running program.
5. `troubleshooting.md` is organised by symptom.

## Where to look next

| File | For |
| --- | --- |
| `assembly.md` | Seating the Hat, what each socket is |
| `examples/` | One short script per part, to test it or to build on |
| `editing-code.md` | Four ways to get your code onto the Pi |
| `project-*.md` | Your project, start to finish |
| `outbound-only.md` | Getting a message to your phone |
| `troubleshooting.md` | When something misbehaves |
