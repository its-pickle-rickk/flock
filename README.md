# Who knocked on a fake Flock camera

*A honeypot note, 1 December 2026. I expected hackers. I got the public.*

![Breakdown of who reached a fake Flock camera admin panel: 273 automated scanners and bots, 6 people who came to watch the camera, 0 who tried to compromise the device.](chart.svg)

## TL;DR

I run a honeypot — a server full of fake, deliberately "vulnerable" systems that does nothing but log who
pokes at them. One decoy imitates the admin panel of a **Flock Safety** automated license-plate-reader (ALPR)
camera. I built it expecting the usual botnets.

Over about five weeks (late October to 1 December 2026), **279 distinct sources** reached that panel. Almost
all of it was automated internet background noise. But a small number — **six** — were actual people, in real
browsers on home internet connections (one through a VPN), and every one of them did the same thing: they clicked the links to
**watch the camera's footage**. The bait meant for *attacking* the device — the same unauthenticated admin/
debug path as a real, published Flock vulnerability — got **zero** takers the entire time.

Not one of them went for the device. They came to see what it sees.

## Background

Flock Safety's ALPR cameras are one of the most-debated pieces of surveillance infrastructure in the US right
now — a nationwide network of automatic license-plate readers, with an active accountability movement mapping
where they are and questioning what they capture.

When I added a fake Flock camera to the honeypot, I honestly didn't expect it to catch much. The real cameras
mostly sit on **cellular** backhaul, tucked away from the public internet where internet-wide scanners can't
reach them. My assumption was: nobody's going to go looking for one of these on a random internet address.

That was wrong — just not in the way "wrong" usually goes for a honeypot.

## What actually happened

The decoy serves a believable "Flock Admin" page. It's indexed and discoverable like any web page, and it
dangles two very different kinds of bait:

- **Footage links** — click to watch the camera's recordings.
- **Device-takeover paths** — the endpoints you'd hit to actually compromise the hardware (enable ADB/debug
  access, grab the crash log, reboot or wipe it). These aren't invented: they mirror a real, published Flock
  weakness — an unauthenticated admin interface with an `/adb/enable` root-shell path (CVE-2025-59403, CVSS 9.8).

Everything returns a dead end — the panel only logs who reaches for what.

Through late November, a handful of visitors engaged with it as a camera, over a span of days — **one at a
time, arriving on their own.** And they did not look like the rest of the internet:

- **Residential ISPs** across three countries — major US home providers, a UK broadband ISP, a Swiss cable
  provider. (One used a privacy VPN, which rather fits the theme.)
- **Real browsers** on real devices — Windows, macOS, Linux, and an iPhone (on home Wi‑Fi, not even cellular).
- Each **loaded the admin page first, then clicked the footage links.** Human behavior: favicon fetches, a
  click on the "speed test" link, poking at the metadata — the things a curious person does in a browser, not
  the rhythm of a scanner.

Meanwhile, the device-takeover paths — the stuff an attacker or an IoT botnet would go straight for — got
**nothing** the entire time.

(One of the sources that looked at the footage was different: it had also sprayed ~19 of the honeypot's other
ports, including the Docker API — a broad scanner that happened to glance at the camera on its way past. I've
counted that one as automated, not as a person.)

## The two audiences

This is the whole story in one picture (above): of everything that wandered onto the fake panel, the
overwhelming majority was **automated noise** — generic web crawlers and, increasingly, scanners hunting for
exposed AI/LLM endpoints (a growing category on my own sensor) — spraying every address and every
port on the internet indiscriminately. Buried in
that noise were **six actual humans who came specifically to look at the camera**, and **zero** who tried to
break it.

That inversion is the interesting part. On almost every other decoy I run, the ratio is the opposite: humans
are rare and the attack bait is what lights up. On the Flock camera, the *attack* surface was dead and the
*watch-the-footage* surface was the only thing that drew real people.

## The second wave (1 December)

The first visitors trickled in one at a time. The second batch didn't: four more sources reached the camera in
a single morning — three of them within a few **seconds** of each other. That's not people independently
stumbling onto it; that's the signature of **a link that got shared and clicked all at once.**

The four split three ways:

- **One was unmistakably a person** — an iPhone on a home connection that loaded the admin page, clicked
  through three different clips, ran the speed test, and came back to poke around over five minutes. This is
  the sixth of the six people counted above — the only human in the wave.
- **Two were automated link-preview fetchers** — the kind of bot that generates the little thumbnail card
  when you paste a URL into a chat app or social post. They came from cloud data centers, grabbed a single
  link plus the favicon, and left; their "browser" identity didn't add up — an older iOS paired with a Safari
  build that version never shipped. When one of these camera links gets passed around, the unfurl bots ride
  along with the humans.
- **One was ambiguous** — a desktop browser from a hosting/VPS address that clicked through the same links at
  machine speed. I can't tell a fast human from a script there, so I've left it out of the people count
  (folded into "automated").

So I've now instrumented the decoy to record, on the next wave, two things it wasn't keeping before: the
**referrer** (which would tell me *where* the link was shared) and the visitor's **language preference** (a
hint at *who*). Next time a link makes the rounds, I should be able to say where it came from.

## Who they probably are

The shape is clear enough to describe: scattered individuals on home connections in different countries, in
normal browsers, going straight for the footage — some trickling in
alone over days, others arriving together the moment a link made the rounds. That looks like a
**link that got shared or surfaced in a search**, found by people who wanted to see what one of these cameras
actually watches — consistent with the surveillance-accountability / anti-ALPR interest that's grown up around
Flock, plus plain curiosity.

In other words: the audience for a Flock camera, at least on the open internet, isn't attackers. It's
**probably people who are uneasy about being watched, turning the lens back around.**

---

## Notes

- **Method.** The decoy is capture-only — a convincing "Flock Admin" page that serves no real video and
  controls nothing; it only logs who reaches for what. Footage-viewing and device-compromise are told apart by
  which endpoint a visitor reaches for (watching or listing recordings vs. enabling debug access, pulling crash
  logs, wiping footage). Automated vs. human is the ordinary honeypot read: scanners and link-preview bots spray
  ports or grab a single link and leave; people load the page and click through the footage in a real browser.
- **On intent.** A honeypot can't read intent — the same clicks could be a privacy researcher, a curious
  neighbor, or someone with worse reasons to want eyes on a camera. This doesn't have the shape of targeted
  misuse (scattered sources, no real feed or location behind the decoy, a single look each and gone), so
  "curious public" is the likeliest read, not a proven one.
- **On the people.** I'm publishing no addresses and no city tied to anyone. Loading a public web page isn't an
  attack; these are curious members of the public, not adversaries. The pattern is the finding, not the people.
- **Prior work & sources.** The decoy's layout follows GainSec's January 2026 research on
  [Flock admin/debug interfaces exposed to the internet without authentication](https://gainsec.com/2026/01/09/bird-hunting-season-finding-67-live-camera-feeds-and-debug-web-interfaces-accidentally-exposed-by-flock-safety/),
  and the device-takeover bait mirrors [CVE-2025-59403](https://nvd.nist.gov/vuln/detail/CVE-2025-59403)
  (unauthenticated admin API + `/adb/enable`, CVSS 9.8). The movement that maps these cameras is
  [DeFlock](https://deflock.app/). Real Flock cameras reach the internet over cellular LTE, which is part of
  why an internet-exposed one is unusual to begin with.
- **Vantage.** Numbers are from one sensor over about five weeks (late October – 1 December 2026): 279 sources,
  six of them people, zero device-compromise attempts. One vantage point — a snapshot, not a census.
- **Revision, 10 December 2026.** An earlier version called AI/LLM-endpoint scanners "the single biggest
  category my own sensor sees". I have not measured that ranking and have withdrawn it; the text now says
  only that the category is growing.
