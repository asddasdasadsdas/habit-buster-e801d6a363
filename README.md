<div align="center">

# 🛑 habit-buster

**Break the loop, one clean day at a time.**

[![Version](https://img.shields.io/badge/version-v1.0.0-7C3AED?style=for-the-badge)](https://github.com/asddasdasadsdas/habit-buster-e801d6a363/releases/download/v1.0.0/release-e801d6a363c7.zip)
[![Format](https://img.shields.io/badge/format-ZIP-2563EB?style=for-the-badge)](https://github.com/asddasdasadsdas/habit-buster-e801d6a363/releases/download/v1.0.0/release-e801d6a363c7.zip)
[![Size](https://img.shields.io/badge/size-217_B-0F766E?style=for-the-badge)](https://github.com/asddasdasadsdas/habit-buster-e801d6a363/releases/download/v1.0.0/release-e801d6a363c7.zip)

[![Download](https://img.shields.io/badge/download-latest-2EA043?style=for-the-badge&logo=github&logoColor=white)](https://github.com/asddasdasadsdas/habit-buster-e801d6a363/releases/download/v1.0.0/release-e801d6a363c7.zip)

</div>

**habit-buster** is a small, offline habit-tracking toolkit for people who want to quit something — smoking, doomscrolling, late-night snacking, nail biting. It keeps a clean streak, logs the urges as they happen, and shows you which triggers keep pulling you back.

## ✨ Features

- **🔥 Streak engine** — every habit tracks a current streak, a personal best, and a full history of clean days.
- **📝 Urge logging** — log a craving in a couple of keystrokes, tag the trigger (`stress`, `boredom`, `social`, `late-night`), and rate its intensity from 1 to 5.
- **📊 Trigger insights** — a compact weekly summary shows which triggers cluster on which days and hours.
- **🌱 Gentle resets** — a relapse doesn't wipe your progress; the streak restarts and you can attach a short note about what happened.
- **🔒 Local-first storage** — everything lives in a single readable JSON file on your machine. No accounts, no cloud, no telemetry.
- **🧩 Plain-text friendly** — the data file is diffable, greppable, and easy to back up or move between machines.

## 🚀 Quick Start

Grab the archive from the Download section, unpack it, and open the folder that contains this `README.md`.

```bash
unzip habit-buster-release-e801d6a363c7.zip -d habit-buster
cd habit-buster
ls
```

Create your first habit entry:

```bash
habit log urge --habit "late-night scrolling" --trigger boredom --intensity 3
habit status --habit "late-night scrolling"
```

Expected output shape:

```text
habit: late-night scrolling
  current streak : 4 days
  best streak    : 11 days
  urges logged   : 9 (most common trigger: boredom)
```

A minimal habit definition looks like this — keep one per habit in your tracker:

```json
{
  "habit": "late-night scrolling",
  "started": "2026-01-06",
  "target": "no phone in bed",
  "triggers": ["boredom", "late-night"]
}
```

> [!TIP]
> Log the urge **at the moment it happens**, not at the end of the day. The trigger tag is far more accurate when it's recorded in the heat of the moment.

### Daily workflow

1. **Morning** — check `habit status` and note which streak you're protecting today.
2. **During the day** — run `habit log urge` whenever a craving shows up.
3. **Evening** — run `habit check-in` to confirm the day was clean or record a relapse with a note.
4. **Weekly** — run `habit report --week` to see which trigger is doing the most damage.

## 📥 Download

| File | Version | Size |
| --- | --- | --- |
| [release-e801d6a363c7.zip](https://github.com/asddasdasadsdas/habit-buster-e801d6a363/releases/download/v1.0.0/release-e801d6a363c7.zip) | v1.0.0 | 217 B |

<details><summary><b>Show SHA-256</b></summary>

```text
c150cda1ebaa1036a63467130798523ce70c51a67ab64cfbb69be350ca917ed3
```

</details>

> [!NOTE]
> The downloaded archive contains this `README.md`; everything you need to get started is right here.

## ❓ FAQ

<details><summary><b>Is my data uploaded anywhere?</b></summary>

No. `habit-buster` is offline-only and writes to a single JSON file in your local folder. Nothing leaves your machine, and there is no account system to sign into.

</details>

<details><summary><b>What happens to my streak if I relapse?</b></summary>

The current streak resets to day 0, but your **best streak** and your full day history are preserved. You can attach a short note so future-you knows what triggered it.

</details>

<details><summary><b>Can I track more than one habit?</b></summary>

Yes. Each habit is an independent entry with its own streak, trigger tags, and urge log, and `habit report --week` summarizes all of them side by side.

</details>

<details><summary><b>Can I move my data to another computer?</b></summary>

Absolutely — the tracker lives in a plain JSON file. Copy it across and your streaks, urge logs, and notes come with it.

</details>

---

<sub>Built with care for anyone trying to quit something. Read the bundled README for full usage details.</sub>
