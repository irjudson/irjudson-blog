---
title: "Branding Iron: Replacing a Laser's Vendor Software with Flutter, Dart and Claude Code"
date: 2026-12-29
categories: [Software, Hardware]
tags: ["laser", "flutter", "dart", "claude-code", "reverse-engineering", "usb", "buffalo-jump-forge"]
description: "The Gweike G3 Ultra's control protocol was recovered from USB recordings in a day; a Flutter/Dart replacement burned its first mark the day after."
image:
  path: /assets/img/posts/branding-iron/coaster.jpg
  alt: "A slate coaster engraved with the Buffalo Jump Forge mark by the Branding Iron control program"
---

**Summary.** The Gweike G3 Ultra laser engraver ships with a Windows control program, GLaser, whose defects were documented in bench use: a crash that lost unsaved drawings, an on-screen power percentage that differs from the value sent to the board, and a saved parameter that changed by itself. Its USB protocol was recovered from packet recordings and a decompile in a day of bench work, and a replacement control program — Branding Iron, 8,513 lines of Dart in 36 files, written with Claude Code — burned its first mark the following day. Its output was verified byte-against-byte with the vendor's: same commands, same order, positions within 7 galvo counts (0.02 mm). Added were a camera underlay with a focus readout, presets labeled by what has been proven on this machine, and a network stop; dotted photos, rotary, conveyor and lift control are not yet implemented.

## Background

The G3 Ultra carries two lasers: a 60 W MOPA fiber source at 1064 nm and a 40 W diode at 450 nm, over a work area the manual lists as 175 × 175 mm (the program drives 170 × 170). It is driven over USB from a Windows machine running the vendor's GLaser, or LightBurn.

Bench records from commissioning the machine accumulated a list of GLaser behaviors worth escaping:

- Clicking one menu item with a 50-object drawing open crashed the program (stack overflow in Qt5Gui.dll) and the unsaved drawings were lost.
- Blue power set to 10% on screen went to the board as 38 of 255 — 14.9%. The percentage shown is not the percentage sent.
- A saved test-card square changed from 30 kHz to 200 kHz by itself between sessions; every square now gets read back immediately before a run.

None of these behaviors is unusual for vendor control software; together they motivated a replacement.

## Recovering the Protocol

The replacement needed the USB protocol, and the protocol was not documented. It was recovered in a day, on December 16, from four sources:

- **Packet recordings.** USBPcap on the control laptop recorded GLaser's traffic for framing, preview and small jobs on both lasers.
- **The vendor's own binaries.** GLaser's `executor.dll`, decompiled, names its laser commands.
- **A published reverse-engineering effort.** The [mrcarve-m1-pro-macos](https://github.com/Onigam/mrcarve-m1-pro-macos) project documents a newer framed BSL protocol that this board turned out to speak; two commands differ from those notes on this machine.
- **Direct probes.** The board answered device-info and state queries with framed, checksummed replies, echoing each question's code.

Two mechanical findings mattered as much as the command set: the board's pipes must be read 512 bytes at a time (12-byte reads fail), and a single output pin selects which laser fires. The first burn was made by the replacement program one day later, on December 17, and was stopped halfway by its STOP control. Stopping was tested before completion was, because stopping is the safety-critical function.

## The Program

Branding Iron is a Flutter/Dart Windows application. A job is prepared by opening a picture or SVG, selecting a material preset, previewing, and starting. During Preview the machine's pointer is driven around the real outline continuously; the job may be dragged on screen, and the light follows on the work. Pictures are converted to line art or fills; SVG elements the program skips (text, embedded images, clips) are named on screen rather than silently dropped.

Verification against the vendor was direct: the program's jobs were recorded over USB and compared with GLaser jobs for the same 40 × 20 mm art on both lasers — same commands, same order, positions within 7 counts, which is 0.02 mm. On the bench it has run a first blue burn stopped mid-job, a full 10 mm square, a 5 mm white square on a black metal card with the fiber source, a stone test card of 25 settings in 28 seconds, and a coaster logo of 2 minutes 47 seconds, each with a run note.

![A black metal card on the machine bed with the fiber laser's pointer, and the finished 5 mm white square](/assets/img/posts/branding-iron/red-square.png)
_The first fiber-laser burn by the program: a 5 mm white square on a black metal card (run 2026-12-17-red-square-our-program)._

![A slate coaster engraved with the Buffalo Jump Forge mark](/assets/img/posts/branding-iron/coaster.jpg)
_The coaster logo run, 2 minutes 47 seconds, centered by a Preview ring to within about 0.3 mm (run 2026-12-17-coaster-coin-2)._

Three features were added in response to bench requirements:

- **See the work.** The G3's own camera photographs the bed and the picture is laid under the job, to scale, with a readout of whether the work is in focus and by how many millimeters it is off. About 10 seconds.
- **Presets with provenance.** Materials are listed in three bands: proven on this machine (each row names its run), Gweike's published values adjusted by what bench runs showed (the adjustment stated), and Gweike's values untested here. The largest adjustment: 30 kHz is specified in Gweike's blue-laser rows, while marks are produced on this machine at 3000 kHz — at 30 kHz, no single line was visible in the bench runs.
- **A network interface.** The program serves a small HTTP API: load a job, change settings and placement, watch status — and stop. Stop requires no key. Starting a burn works only at the machine.

![A slate test card of 25 numbered squares, light grey at low energy and melted gold at high energy](/assets/img/posts/branding-iron/stone-test-card.jpg)
_The 25-setting stone test card, run in 28 seconds. Contrast grows with energy until the stone melts and turns gold (run 2026-12-17-stone-test-card)._

## The Platform Point

The program was written with Claude Code in Flutter and Dart. The same stack, in a separate project, produces an application that is run on macOS, Linux and iPhone against a home server. A Windows bench controller and a cross-device personal application are covered by one toolchain; only the build command differs per platform.

The components that historically made vendor control software difficult to replace — a UI toolkit, protocol plumbing, platform ports — were the least expensive part of this work. The greater part of the effort was spent establishing what the machine actually does, which is why every preset row in the program cites the bench run that supports it.

## Limitations

- Dotted-photo engraving, the rotary, the conveyor and the lift are not implemented. Focusing is still done in the vendor program before a run.
- The fiber laser's aim is verified against the vendor's only in a central region of the work area; outside it the correction is computed, not yet measured.
- Pulse width is not sent, because no recorded vendor job with a tested setting sent it.
- The HTTP interface is plain HTTP, for a home network.
- The program is in-house tooling for Buffalo Jump Forge, not a release.

## Conclusion

The control protocol of a consumer laser engraver was recovered in one day from USB recordings, a decompile and published notes, and a replacement control program was burning on the following day, verified to 0.02 mm against the vendor's output. Within the same week, the program carried features derived from this machine's own bench evidence. The toolchain — Claude Code for the work, Flutter and Dart for the program — is the one used for desktop and phone applications; by it, a laser engraver is treated as one more target.
