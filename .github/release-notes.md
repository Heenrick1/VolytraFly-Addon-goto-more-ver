**This is updated code from NoSleepSmoke's original Volytra Goto:** https://github.com/NOSLEEPSMOKE/volytra-goto
All of the flight logic is NoSleepSmoke's work. This release carries it over to Minecraft 26.1.x, 26.2 and 26.3, with one jar per version.

## Which jar do I download?

| Your Minecraft version | Download this jar |
| --- | --- |
| 26.1, 26.1.1 or 26.1.2 | `volytra-goto-1.1.0+mc26.1.2.jar` |
| 26.2 | `volytra-goto-1.1.0+mc26.2.jar` |
| 26.3 | `volytra-goto-1.1.0+mc26.3.jar` |

## You also need (for the same Minecraft version)

- Fabric Loader and Java 25
- [Meteor Client](https://meteorclient.com)
- [VolytraFly](https://github.com/Volizray/VolytraFly-Addon/releases) 0.1.2

Put the Volytra Goto jar in your `.minecraft/mods` folder next to Meteor Client and VolytraFly. Then use `.vgoto x z` in game to fly somewhere (`.vgoto stop` to stop).

## Good to know

- It logs you out when it arrives (turn off `logout-on-arrival` if you don't want that) and digs through blocks when there's no way round (`mine-through-walls`).
- It's a hacked-client module: only use it on servers whose rules allow it.
- Flight testing was done by NoSleepSmoke on 1.21.11; the 26.x builds use the same logic.

## Changes in this version

- Builds for Minecraft 26.1.x, 26.2 and 26.3 from one codebase.
- 26.3 fixes: the arm swing while digging and the minimised-window check now work with 26.3's changes.

Licence: GPL-3.0, the same as the original.
