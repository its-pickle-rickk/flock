# Who knocked on a fake Flock camera

*A honeypot note. I expected hackers. I got the public.*

![Breakdown of who reached a fake Flock camera admin panel: 247 automated scanners and bots, 6 people who came to watch the camera, 0 who tried to compromise the device.](chart.svg)

## TL;DR

I run a honeypot — a server full of fake, deliberately "vulnerable" systems that does nothing but log who
pokes at them. One decoy imitates the admin panel of a **Flock Safety** automated license-plate-reader (ALPR)
camera. I built it expecting the usual botnets.

Over the weeks it's been up, **280 distinct sources** reached that panel. Almost all of it was automated
internet background noise. But a small number were **actual people** — real browsers, home internet
connections — and every one of them did the same thing: they clicked the links to **watch the camera's
footage**. The bait meant for *attacking* the device (enabling debug access, pulling the crash log) got
**zero** takers, the entire time.

Nobody wanted to hack the camera. They wanted to see what it sees.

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
  access, grab the crash log, reboot or wipe it).

Everything returns a dead end. No real footage exists, nothing is actually controllable; the panel only logs
who reaches for what.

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
exposed AI/LLM endpoints — that sprays every address and every port on the internet indiscriminately. Buried in
that noise were **six actual humans who came specifically to look at the camera**, and **zero** who tried to
break it.

That inversion is the interesting part. On almost every other decoy I run, the ratio is the opposite: humans
are rare and the attack bait is what lights up. On the Flock camera, the *attack* surface was dead and the
*watch-the-footage* surface was the only thing that drew real people.

## Update — a second wave (December 1)

The first visitors trickled in one at a time. The second batch didn't: four more sources reached the camera in
a single morning, three of them within a few **seconds** of each other. That's not people independently
stumbling onto it — that's the signature of **a link getting shared somewhere and clicked all at once.**

And the batch was revealing about *what* clicks a shared link:

- **One was unmistakably a person** — an iPhone on a home connection that loaded the admin page, clicked
  through three different clips, ran the speed test, and came back to poke around over five minutes.
- **Two were automated link-preview fetchers** — the kind of bot that generates the little thumbnail card
  when you paste a URL into a chat app or social post. They came from cloud data centers, grabbed a single
  link plus the favicon, and left; their "browser" identity didn't quite add up (a mobile browser version no
  real phone of that age ships). When one of these camera links gets passed around, the unfurl bots ride along
  with the humans.

So I've now instrumented the decoy to record, on the next wave, two things it wasn't keeping before: the
**referrer** (which would tell me *where* the link was shared) and the visitor's **language preference** (a
hint at *who*). Capture-only, as always — the page still does nothing but log. Next time a link makes the
rounds, I should be able to say where it came from.

## Who they probably are

I can't and won't put names to anyone. But the shape is clear enough to describe: scattered individuals on home
connections in different countries, in normal browsers, going straight for the footage — some trickling in
alone over days, others arriving together the moment a link made the rounds. That's the fingerprint of a
**link that got shared or surfaced in a search**, found by people who wanted to see what one of these cameras
actually watches — consistent with the surveillance-accountability / anti-ALPR interest that's grown up around
Flock, plus plain curiosity.

In other words: the audience for a Flock camera, at least on the open internet, isn't attackers. It's **people
who are uneasy about being watched, turning the lens back around.**

## A note on the people

I'm deliberately publishing **none of their addresses**, and no city tied to anyone. Loading a public-facing
web page is not an attack; these are curious members of the public, not adversaries, and I'm not going to burn
someone for being nosy about surveillance gear pointed at their street. The honeypot's job here isn't to catch
*them* — it's to show the **pattern**. The pattern is the finding; the individuals aren't.

## Method, briefly

- The decoy is capture-only: it serves a convincing page and logs requests. No real video, no real device
  control, nothing is ever executed.
- "Footage-viewing" vs "device-compromise" is separated by **what endpoint the visitor reaches for** — watching
  or listing recordings on one side, enabling debug access / pulling crash logs / wiping footage on the other —
  so the civilian footage-seekers are counted apart from any genuine device-hunter.
- "Automated" vs "human" is the ordinary honeypot read: scanners spray many ports with tool fingerprints and no
  browser behavior, and automated link-preview bots grab a single link and leave; the people show real-browser
  behavior — loading the admin page, clicking through the footage, favicon and speed-test fetches.

---

*Part of an ongoing small honeypot project. Numbers are from my own sensor and reflect one vantage point on the
internet; they're a snapshot, not a census.*
