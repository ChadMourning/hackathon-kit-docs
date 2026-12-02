# Designing for outbound-only networking

At the venue, teams get internet **out**, and inbound is unreliable enough
that nothing should depend on it.

> **Measured correction, 30 November.** The sentence above used to read
> "nothing **in**", and "campus wifi isolates clients", stated as fact. Both
> are wrong. A laptop and a kit **both on OHIO University Guest**, both
> through the portal, reach each other fine: ICMP, ARP, SSH, `scp`, a held
> session. A laptop on eduroam reaches a kit on guest too. **There is no
> client isolation.**
>
> The observation that produced the claim was real -- ping fine, TCP hanging
> -- but the kit was *behind the captive portal* at the time, which drops an
> unauthenticated client's TCP while passing ICMP. Reproduced deliberately and
> then fixed by accepting the portal. `remote-workflow.md` has the full
> post-mortem; `wifi-portal.md` has the measurements and their limits.
>
> **This does not change the design below, and the design is why.** Every
> project is local or pushes outbound, so none of them cared whether inbound
> worked -- and that is the property worth keeping with one afternoon of
> evidence, one access point and two days to go. Inbound is now a convenience
> for *getting code onto a kit*, not something a project may rely on.

This is a constraint to design around, not a problem to fix on the day.

## What it does and does not break

| Project | Affected? |
| --- | --- |
| Polygraph | No -- entirely local, sensors to screen |
| Theremin | No -- entirely local, sensors to speaker |
| Tamper Monitor | **Yes** -- "alerts over Wi-Fi" assumed device-to-device |

Only the Tamper Monitor needs rethinking. Its original description -- alerting
when shaken, opened, too hot or exposed to light -- is fine. What breaks is the
delivery: a Pi cannot reach a laptop or phone on the venue network.

## The fix: push outbound, let the service deliver

Instead of the Pi serving an alert that something fetches, the Pi *sends* the
alert to a service on the internet, and the service pushes it to a phone. Every
connection is outbound, which is the one thing that always works.

### ntfy.sh -- the recommended default

No account, no API key, no SDK. One HTTP POST:

```bash
curl -d "Case opened at 14:32" ntfy.sh/hackkit-team7
```

Install the ntfy app on a phone, subscribe to `hackkit-team7`, and that command
makes the phone buzz. From Python:

```python
import requests

def alert(topic, message, title="Tamper Monitor", priority="high"):
    requests.post(
        f"https://ntfy.sh/{topic}",
        data=message.encode("utf-8"),
        headers={"Title": title, "Priority": priority, "Tags": "warning"},
        timeout=10,
    )
```

Topics are public to anyone who knows the name, so teams should pick something
unguessable and put nothing sensitive in the message. For a hackathon that is a
fine trade for zero setup.

### Alternatives

| Option | Setup | Notes |
| --- | --- | --- |
| Discord webhook | Create webhook in a channel | Teams often already have a server; POST JSON |
| Slack webhook | Workspace admin needed | Same shape as Discord |
| Pushover | Account, one-off fee | Nicer app, worth it if a team already uses it |
| Email via SMTP | App password, TLS | Fiddly on the day; avoid unless a team insists |

A team that wants a dashboard rather than notifications can push readings to a
free service and open the page on a laptop -- still outbound-only, because both
devices talk to the service rather than to each other.

## Three things to test before the event

**Is outbound HTTPS to the service actually allowed?** Guest networks usually
permit 443 anywhere, but "usually" is not "verified". Run the one-line `curl`
above from a Pi on the venue network and watch for the phone to buzz.

**Is TLS being intercepted?** This is the one that will actually bite, and it
is already happening on campus. Observed 2026-11-24 from a Pi on OU guest
wifi:

```
$ curl https://deb.debian.org/
curl: (60) SSL: no alternative certificate subject name matches
      target hostname 'deb.debian.org'

$ openssl s_client -connect deb.debian.org:443 | openssl x509 -subject -issuer
subject=C=US, ST=Ohio, O=Ohio University, CN=*.net.oit.ohio.edu
issuer=C=US, O=InCommon, LLC, CN=InCommon RSA OV SSL CA 3
```

The network answers for *every* host with Ohio University's own certificate.
An unregistered device is parked in a walled garden, so `requests.post` to
ntfy.sh raises `SSLError` and every alert silently dies. `apt` fails the same
way, and NTP is blocked alongside it.

Note the shape of the error, because it distinguishes the two traps:

| Error | Cause |
| --- | --- |
| certificate subject name does not match | interception / captive portal |
| certificate is not yet valid, or has expired | the clock is wrong (below) |

**The fix is registration, not code.** Do not tell students to pass
`verify=False` -- it trains the wrong instinct and will not survive a venue
that blocks the port outright. The kits' MAC addresses need to be registered
with whoever runs the venue network *before* the event. For twenty devices
that is a conversation to start early, and it is worth confirming that a
registered device gets unintercepted egress on 443 rather than merely a
working browser.

Check from a Pi on the actual venue network:

```bash
curl -sI https://ntfy.sh | head -1        # want: HTTP/2 200
openssl s_client -connect ntfy.sh:443 </dev/null 2>/dev/null \
  | openssl x509 -noout -issuer           # want a public CA, not a local one
```

**Does the clock set itself?** The Pi 3B+ has no real-time clock, so it boots
believing it is whenever the image was built. It fixes this over NTP -- and if
the network blocks NTP, the clock stays wrong, **TLS certificate validation
fails, and every HTTPS request errors out**. That failure reads like a network
problem and sends people debugging in the wrong direction for an hour.

Check on arrival:

```bash
timedatectl              # want: "System clock synchronized: yes"
curl -sI https://ntfy.sh | head -1
```

If NTP is blocked, set the clock by hand and move on:

```bash
sudo date -s "2026-11-14 09:00:00"
```

## Why this is better anyway

A judge watching a demo sees a phone light up in the presenter's hand. That is
a more convincing finish than a line of text on a laptop the audience cannot
see -- and it works from anywhere with signal, including a corridor demo away
from the kit.

Worth writing the student guide around the push version rather than presenting
it as a workaround.
