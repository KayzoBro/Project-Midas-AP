# Changelog

## [Unreleased]

## [1.0.1] - 2026-12-12

### Archipelago

- The client speaks Archipelago 0.6. The game name is `Project Midas - GE 007`. A dossier unlocks a mission, and a clear sends the check.
- Install `projectmidas.apworld` and generate a new seed. A seed from before this version has no Covert Modem, and Aztec's disk is still named Explosive Floppy. Restart Universal Tracker after replacing the world.
- With Mission Tools off, Dam on 00 Agent needs a Covert Modem. Caverns does not need a Timed Mine. Archives does not need the Watch Magnet. Train still needs the Watch Laser. Aztec's disk is Guidance Data and only equips on Aztec.
- On Streets, pedestrians stay unarmed. On Frigate, hostages stay unarmed. Guards who appear during a mission get a rolled weapon. Hand grenades are not rolled.
- A dropped connection keeps checks the room has not stored yet, including an objective or a cheat time finished while the socket is down, and sends them when the link returns.
- A shared weapon inventory can be generated again. The starting gun counts, so Universal Tracker lists reachable checks.
- The legal screen and the login show v1.0.1. Survival is still in the build. Its folder row is hidden.

### Port

- Weapon FOV keeps the gun at its normal size at any field of view. Also added: HUD scale, an armor pickup HUD, an FPS counter, a setting help box, and a random blood color.
- Audio can mute when the window is unfocused. Controllers can keep working in the background. Aim + Down can be stopped from crouching.
- Look up/down settings for mouse and keyboard, bindable watch up/down keys, and Fast Pause.
- Project64 save files can be read.
- Auto aim centres when aim is pressed. The Dam truck no longer gets stuck. Bond no longer gets stuck on guards and objects at high frame rates.
- Gunfire audio no longer crackles, and audio can start on systems where it stayed silent. The crosshair no longer moves in big steps. Aim, sniper zoom, debris, glass and screen animations no longer stutter at high frame rates.
- The wide HUD no longer drifts. Classic Mode works on the end credits, and its N64 anti-aliasing no longer turns the other Classic Mode parts off. Zoom and lean work with N64-style pads.
- Level scripts start after the intro swirl is skipped. The watch inventory no longer skips items. Target time cheats save with Unlock All.
- The port builds with GCC 15, and startup no longer uses as much memory.
