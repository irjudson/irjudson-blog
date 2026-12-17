The vendor software for a laser engraver defines most owners' experience of the machine — and it is less load-bearing than it looks.

The Gweike G3 Ultra's control program had documented defects on our bench: a crash that lost unsaved drawings, an on-screen 10% that reached the board as 14.9%, and a saved parameter that changed by itself. Its undocumented USB protocol was recovered in one day — from packet recordings, a decompile of the vendor's own DLL, a published reverse-engineering effort, and direct probes of the board. A replacement control program burned its first mark the day after.

Branding Iron is 8,513 lines of Dart in 36 files, written with Claude Code in Flutter. Verification was byte-against-byte with the vendor's jobs: same commands, same order, positions within 0.02 mm. On the bench it has stopped a burn halfway on command, run a 25-setting stone test card in 28 seconds, and engraved a coaster logo in 2 minutes 47 seconds.

What the bench work wanted most:

→ A camera underlay — the machine photographs the bed, the job sits on it to scale, with a focus readout in millimeters.
→ Presets with provenance — every material row is labeled proven-here (citing its run), adjusted-from-vendor (stating why), or untested. Sharpest adjustment: vendor says 30 kHz for the diode; this machine marks at 3000.
→ A network stop that needs no key.

Limits, plainly: no rotary, conveyor, lift or dotted photos yet; the fiber laser's aim is verified only in a central region; it is in-house tooling, not a release.

The platform point: one toolchain — Claude Code, Flutter, Dart — covers this Windows bench controller and, in a separate project, an app that runs on macOS, Linux and iPhone. The hard part is no longer the software. It is knowing what the machine actually does.

The protocol work, the verification and the numbers are in the article:
https://irjudson.org/software/hardware/2026/12/29/branding-iron-g3-ultra-control-app.html

#Flutter #Dart #ClaudeCode #ReverseEngineering #LaserEngraving
