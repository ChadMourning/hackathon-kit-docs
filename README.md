# Hackathon sensor kit

Documentation for the Raspberry Pi sensor kits — IEEE 100th Anniversary,
2 December 2026, Ohio University.

## Start here

**[quickstart.md](quickstart.md)** — one page. Power on, read your screen,
register your kit, get a terminal, check the hardware, pick something to
build. If you read nothing else, read this.

Your kit will not be reachable until you register its wifi MAC — that's step
2, and it takes about a minute.

## While you build

| | |
| --- | --- |
| **[cheat-sheet.md](cheat-sheet.md)** | The whole `hackkit` library on one page. Keep it open. |
| **[assembly.md](assembly.md)** | What plugs in where, and why the port types are not interchangeable. |
| **[editing-code.md](editing-code.md)** | Four ways to get your code onto the Pi. Nothing is compiled, so nothing is cross-compiled. |
| **[examples/](examples/README.md)** | One short script per part. Both a test and a starting point. |

## When something doesn't work

**[troubleshooting.md](troubleshooting.md)** — organised by symptom, and the
page most likely to save you an hour. Every entry in it is something that
actually went wrong while these kits were being built, including the things we
never got working.

The one rule behind half of it: **a reading that looks right and isn't.** An
unplugged analog port reads about half scale. A disconnected pin reads exactly
like a button nobody is pressing. Neither looks broken — they look like data.

## The three worked examples

Build one of these, or ignore them entirely and build your own. They exist so
nobody starts from a blank page.

- **[project-theremin.md](project-theremin.md)** — wave your hand, make sound.
- **[project-polygraph.md](project-polygraph.md)** — heart rate, skin response, muscle activity.
- **[project-tamper-monitor.md](project-tamper-monitor.md)** — notices when something is disturbed.

## One design constraint

**[outbound-only.md](outbound-only.md)** — your Pi can reach the internet, but
don't build anything that depends on another device reaching *it*. Send data
out to a service that pushes to your phone instead.

## Judged on

Creativity, sophistication, usefulness. Teams of up to five. Judging must be
finished by 3:30, and takes about five minutes per team.

Stuck, or something is broken? Find Prof. Mourning, Prof. Kaya, or any judge.
