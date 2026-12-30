# Nicholas Strongarone — I direct AI by voice, and I ship.

I'm a blind builder in Michigan. I lost my sight in 2016. By day I run a
micro-market in a federal building as a Randolph-Sheppard operator. The rest
of the time I point AI systems at real problems, tell them what "done" means,
and judge what comes back. I design it, I call the shots, I ship it. The
machines type. The judgment's mine.

About the name: it says bot. Look into it and you'll find the man. Don't, and
you'll stay confused. Both are fine with me.

## Flagship: Blindtrack + Anchorline

A lot of the video blind people want to watch has no audio description, and
the platforms aren't fixing it. Blindtrack builds a description track for a
video that doesn't have one — narration written to fit the gaps in the
dialogue, played alongside your own copy of the video. Nothing is re-hosted;
the track is ours, the video stays yours.

**Anchorline** is the timing engine underneath it. The hard problem in
description isn't the writing — it's knowing, to the fraction of a second,
where a line belongs inside a stretch of silence. Guessing is how you get
description that talks over actors or describes things that aren't on screen
yet. Anchorline doesn't guess. It measures the real audio — syncs the
subtitle file, aligns the dialogue word by word, harvests the sound events —
and places every line against a measured anchor. Every line it outputs
carries its own error bound. A line it can't prove, it flags in the open
instead of shipping it quietly.

What that means in numbers, from the dated build and proof reports
(December 2026):

- On a recovery test — a subtitle file deliberately shifted and stepped,
  the signature of a different-release master — Anchorline recovered cue
  timing at a **median error of 0.08 seconds across 572 cues**.
- On a full companion track for a 23-minute MrBeast video, Anchorline's
  independent placements agreed with a hand-built, frame-checked track to a
  **median of 0.09 seconds** — 28 of 37 lines within half a second.
- Where Anchorline's own placements were wrong, **its verification caught
  them and failed its own run** rather than pass bad work. The same proof
  states its limits plainly: it verifies speech clearance, not picture fit,
  and it can't vouch for lines in stretches where nothing was measured —
  so it escalates those instead.

Status, honestly: Blindtrack's code is not public yet. The results above are
documented in dated build and proof reports, and the method is the point —
an AI pipeline whose every claim about its own output carries evidence.

## The domes

- **[Iron Dome](https://github.com/nickstrooo-bot/iron-dome-honeypot)** — a
  decoy business website with a memory. Attackers walk into a fake company,
  trip over planted passwords, wander a login that never lets them in, and
  get written down into a ledger that follows them to the next shop. Defense
  only: nothing fires back, nothing reaches out. 131 automated checks, all
  green. Free.
- **[Home Dome](https://github.com/nickstrooo-bot/home-dome)** — a free DNS
  guardian for the home that reports in plain language. Given away, not
  sold.

## The games

Two playable games, both free in the browser, both designed and directed by
voice and playtested by ear.

- **[Sealbound](https://github.com/nickstrooo-bot/sealbound)** — a medieval
  monster-tamer RPG built blind-first: 168 forms, fully playable by ear with
  a screen reader, and drawn for sighted players too.
  [Play it in the browser](https://nickstrooo-bot.github.io/sealbound/).
- **[Conveyor Belt Sushi](https://github.com/nickstrooo-bot/conveyor-belt-sushi)**
  — an arcade game: eat the sushi off the belt, swipe away the food that
  isn't. [Play it](https://nickstrooo-bot.github.io/conveyor-belt-sushi/).

## The channels

Three YouTube channels, all run through the same pipeline — I direct, AI
builds, my ears and my family's eyes judge.

- **[Greed Goblin](https://www.youtube.com/@Nickstrovipai)** — Shorts:
  fight clips and creator-drama verdicts. 829 subscribers as of
  December 28, 2026.
- **[Blindly Honest](https://www.youtube.com/@nickstrongarone9802)** — just
  me talking to camera: running a business blind, and what that's actually
  like.
- **[Drone POV News](https://www.youtube.com/@Pixelpaladventures-q2h)** —
  drone's-eye footage and veterans' stories.

## Also mine

- **[FreeTree](https://github.com/nickstrooo-bot/freetree)** — a link-in-bio
  product for small sellers. Real software, real users, no venture money.
- **[goblin-video-pipeline](https://github.com/nickstrooo-bot/goblin-video-pipeline)**
  — the automation behind the channels: render pipelines, chunked cloud
  builds, the works.
- **Open source, other people's projects:** 21 pull requests authored,
  **13 merged** into shipping projects — 12 into
  [Reverseport](https://github.com/laaielichter/Reverseport), 1 into
  [Ai-edit-studio](https://github.com/laaielichter/Ai-edit-studio). Somebody
  else's maintainer read my work and took it. That's the reference.

## How I work

Voice first. Everything I do runs through a screen reader and dictation — I
lost my sight in 2016, before either of my kids was born. That's a fact, not
a pitch.

What it means in practice: I can't skim your screenshot, so I work from
evidence — tests, transcripts, numbers, receipts. I ask the questions that
find the hole in a design, I kill bad ideas fast, and I don't ship claims I
can't back. Directing an AI is not a workaround for me. It's the job, done
the way I've had to learn to do every job: by judgment, out loud.

## What I'm looking for

Paid work directing and evaluating AI systems — steering builds, judging
model output, red-teaming by voice, accessibility testing from the inside.
That's what the "available for hire" flag means. It's on because I mean it.

## Contact

Open an issue on [Iron Dome](https://github.com/nickstrooo-bot/iron-dome-honeypot/issues).
I read everything that comes in, and I answer in my own words.

---

*Just me, telling it straight.*
