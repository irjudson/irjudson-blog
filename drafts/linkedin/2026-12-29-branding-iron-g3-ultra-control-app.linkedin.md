When the control program shipped with a laser engraver was examined in bench use, three defects were documented: a crash in which unsaved drawings were lost, an on-screen 10% that reached the board as 14.9%, and a saved parameter that changed by itself.

The machine is a Gweike G3 Ultra. Its undocumented USB protocol was recovered in one day, from packet recordings, a decompile of the vendor's own DLL, a published reverse-engineering effort, and direct probes of the board. A replacement control program, Branding Iron, made its first burn on the following day.

The program is 8,513 lines of Dart in 36 files, written with Claude Code in Flutter. Its jobs were verified byte-against-byte with the vendor's: same commands, same order, positions within 0.02 mm. On the bench, a burn was stopped halfway on command, a 25-setting stone test card was run in 28 seconds, and a coaster logo was engraved in 2 minutes 47 seconds.

Three features were added in response to bench requirements:

→ A camera underlay: the bed is photographed by the machine's own camera and the job is laid on it to scale, with a focus readout in millimeters.
→ Presets with provenance: every material row is labeled proven here (citing its run), adjusted from vendor values (stating why), or untested. Largest adjustment: 30 kHz in the vendor's table; 3000 kHz on this machine.
→ A network stop that requires no key.

Several limitations apply. Rotary, conveyor, lift and dotted photos are not implemented; the fiber laser's aim is verified only in a central region of the work area; the program is in-house tooling, not a release.

One toolchain — Claude Code, Flutter, Dart — covers this Windows bench controller and, in a separate project, an application that is run on macOS, Linux and iPhone.

The protocol work, the verification and the numbers are described in the article:
https://irjudson.org/software/hardware/2026/12/29/branding-iron-g3-ultra-control-app.html

#Flutter #Dart #ClaudeCode #ReverseEngineering #LaserEngraving
