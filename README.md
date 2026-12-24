# Freehand-Formations
LAN Freehand Formations — SupComFA (LOUD) mod for drawing custom unit formations with ALT + Right-Drag, with smart role sorting and flip support.

Draw a line, a circle, or whatever questionable geometry you come up with. Your units spread out along the shape you draw.

**Supreme Commander: Forged Alliance with LOUD** · **v0.9.0 RC2** · By [LAN Revolution](https://lanrevolution.com)

Select land units, naval units, aircraft, or a mix. Hold **Alt** and drag with the **right mouse button**. The cyan dots preview the destinations. Release to move.

## Installation

1. Open **Releases** on this repository and download `LAN_Freehand_Formations-0.9.0-rc2.zip` under **Assets**. Choose the mod ZIP instead of GitHub’s automatic source archives.
2. Close the game. If you’re upgrading, move the previous `LAN_Freehand_Formations` or `SmartFormationLineMove` folder out of `LOUD/usermods/`.
3. Extract the ZIP into `LOUD/usermods/`. Check that `mod_info.lua` is directly inside `LOUD/usermods/LAN_Freehand_Formations/`.
4. Open the lobby’s Mod Manager and enable **LAN Freehand Formations**. LOUD displays this release as **Version 16**.

**Multiplayer** — Everyone in the match needs the same mod version and configuration.

## Controls

| Control | What it does |
| --- | --- |
| **Alt + right-drag** | Draw a formation. Release the right button to move. |
| **F** | Flip facing while drawing in Smart Tactical mode. |
| **Left-click** or **Esc** | Cancel the drawing. |
| **Shift** | Hold when releasing the right button to queue the move. |
| **Ctrl + Alt + F** | Switch land and naval units between Smart Tactical and Freehand. |
| **Ctrl + Alt + C** | Toggle travel pacing for land and naval units. |
| **Ctrl + Alt + L** | Let the next right-drag draw without Alt. Press again to disarm. |

## How placement works

- **Smart Tactical** groups land and naval units by role. Tanks lead, shields follow, and artillery stays farther back.
- **Freehand** spreads units along your drawing. Aircraft always use this mode.
- **Mixed selections** work with one drag. At a shoreline, land-only units use the longest dry stretch, ships use the longest suitable stretch of water, and aircraft use the full line.

Destinations may shift near obstacles. Units without a suitable spot keep their orders. If a unit dies while you draw, you can finish with the survivors.

## Sharing & Permissions

From all of us on the LAN Revolution Team, have fun and enjoy the mod!

You're welcome to share the mod with others by linking to our official GitHub repository. We also have them showcased on our main website.

If you'd like to redistribute, modify, or include the mod in another project, please reach out to the [LAN Revolution Team](https://lanrevolution.com) for written permission beforehand. We simply ask that the original credits remain intact.

Thank you for your support!

Copyright © 2026 LAN Revolution Team
