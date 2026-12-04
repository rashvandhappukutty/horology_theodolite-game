# G0618: Horology Theodolite

A standalone 2D HTML5 Canvas sightline strategy game set inside a brass-and-ruby pocketwatch escapement. Guide the Horologist Automaton to the Crown Jewel Exit by aiming Theodolite Transit Scopes across void chasms to project hard-light Laser Viaducts.

## Running the Game

Open `g0618_horology_theodolite.html` directly in any modern desktop or mobile browser (no build step required; uses Tailwind CDN and Google Fonts).

## Controls & Sighting Console

- **Move Automaton:** `W/A/S/D` or `Arrow Keys`, or click an adjacent walkable tile
- **Select Theodolite Node:** `Tab`, click a Theodolite on the grid, or press `◄ NODE`
- **Rotate Transit Scope:** `Q` (counter-clockwise) / `E` (clockwise), console aim buttons, or click a direction on the canvas
- **Project Laser Viaduct:** `Space` / `Enter` or `⚡ PROJECT VIADUCT`
- **Undo Last Pulse:** `Z` or `↶ UNDO`
- **Restart Chamber:** `R` or `↻ RESTART`

## Core Mechanics & Hazards

- **Tile Types:** `0` Void Chasm (impassable unless bridged), `1` Brass Platform, `2` Gear-Belt Conveyor, `3` Theodolite Transit Node, `4` Optical Anchor Prism, `5` Crown Jewel Exit
- **Every-3rd-Pulse Escapement Reversal:** Each Theodolite activation increments `pulseCount`. On every 3rd pulse (`pulseCount % 3 === 0`), `conveyorPolarity` flips between `+1` and `-1`, reversing all conveyor belts
- **Slipping Mainspring Coils:** Blued-steel coils patrol between endpoints (`c1,r1` to `c2,r2`); colliding with one triggers failure

## Chambers & Scoring

| Stage | Chamber | Grid | Par Pulses | Coils |
|---|---|---|---|---|
| 1 | Balance Bridge Calibration | 9×6 | 3 | 0 |
| 2 | Mainspring Escapement Finale | 10×7 | 3 | 2 |
| 3 | Tourbillon Cage Alignment | 10×7 | 3 | 2 |
| 4 | Chronometer Split-Seconds | 11×7 | 4 | 3 |
| 5 | Grand Complication Masterwork | 11×8 | 4 | 3 |

**Score Formula:** `1000 + max(0, (parPulses + 3 - pulseCount) * 120) + max(50, round((45 - elapsedTime) * 12))`
