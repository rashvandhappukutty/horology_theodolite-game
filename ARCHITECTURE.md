# Architecture — G0618: Horology Theodolite

## Subsystems in `g0618_horology_theodolite.html`

1. **`HorologyAudio`:** Web Audio API synthesizer generating step ticks, conveyor rides, vernier ratchet clicks (`playRotateScope`), laser lock-in hums + 3rd-beat reversal clunks (`playPulseLaser`), snap crashes, and win arpeggios.
2. **8-Way Compass Raycast (`DIRS`, `traceTheodoliteSight`):** Casts a ray from a Theodolite node across `0` chasm cells until hitting a solid tile (`> 0`) or boundary.
3. **Undo Stack (`undoLastPulse`):** Snapshots `viaducts`, `conveyorPolarity`, `pulseCount`, `player` grid coordinates, and all `theodoliteDirs`.
4. **Canvas Renderer (`draw`, `drawBackgroundGear`):** Renders rotating movement cogs, engraved brass platforms, animated directional conveyors, cyan hard-light viaducts, sighting reticles, blued-steel coils, and the Horologist Automaton.
