# GateCraft (Lite) — Digital Logic Simulator

Interactive fixed-grid digital logic simulator built strictly in **vanilla HTML, CSS, and JavaScript** with zero external graph libraries.

**Live Demo:** https://tejasyadav963-boop.github.io/gatecraft-lite/

## Features
- **Checkpoint 1 — Workspace & Wiring:** Place, drag (24px grid snap), delete, and wire `AND`, `OR`, `NOT`, `XOR`, `INPUT`, `LED`, and `CLOCK` components with inline ANSI/IEEE SVG symbols.
- **Checkpoint 2 — Feedback-Safe Tick Engine:** Double-buffered `stepSimulation()` loop with Play, Pause, Single-Step, and adjustable tick speed, plus animated signal pulses on `HIGH (1)` wires.
- **Checkpoint 3 — Persistence & Presets:** Auto-saves to `localStorage`, supports JSON export/import with ID-collision protection (`syncNextIds()`), and includes one-click **Half Adder** and **SR-Latch** presets.
- **Bonus:** `CLOCK` pulse generator and a live square-wave **Timing Diagram** (`<canvas>` oscilloscope).

## README Questions

### Question 1: Two ticks of an SR-Latch in `stepSimulation()` & why the second buffer matters
In `stepSimulation()`, I build two temporary maps before mutating anything: `wireStateByToPin` (snapshot of the previous tick's wire values) and `nextStates` (each gate's newly computed output).

On the **SR-Latch** preset (`g1` INPUT=1, `g2` INPUT=0, cross-coupled NOR made from `g3/g4` and `g5/g6`):
- **Tick 1:** `wireStateByToPin` reads all wires as `0`. `g3` (`OR`) reads `(0, 0)` -> `nextStates.set("g3", 0)`, `g4` (`NOT`) reads `0` -> `1`, `g5` (`OR`) reads `(0, 0)` -> `0`, `g6` (`NOT`) reads `0` -> `1`. Only *after* every gate is evaluated are `gate.value` and `wire.value` updated.
- **Tick 2:** `wireStateByToPin` now sees the settled outputs from Tick 1 (`g1->g3` is `1`, `g4->g5` is `1`, `g6->g3` is `1`). `stepSimulation()` computes the next tick cleanly into `nextStates` and commits them together.

If I updated `wire.value` directly inside the gate loop instead of using `nextStates`, later gates in the array would read **half-updated values from the current tick** while earlier gates read values from the **previous tick**. That creates order-dependent glitches, oscillation, or unstable states in cross-coupled feedback circuits like an SR-Latch.

### Question 2: Gate deletion cleanup & preventing ID collisions after JSON import
- **Deleting a gate (`deleteGate(gateId)`):** I remove the gate from the `gates` array, delete its DOM node (`document.getElementById(gateId).remove()`), remove its waveform history (`waveHistory.delete(gateId)`), and filter out every attached wire from `wires` (`w.fromGateId !== gateId && w.toGateId !== gateId`). Then I clear `pendingFromPin` if the user was mid-wire from that gate, call `updateVisuals()` to redraw the SVG wire layer with zero dangling lines, and call `saveState()`.
- **Preventing ID collisions after JSON import (`syncNextIds()`):** Whenever `loadCircuitData(data)` imports a `.json` file, `syncNextIds()` scans the numeric suffix of every imported `gate.id` and `wire.id`, finds the highest values (`maxG`, `maxW`), and sets `nextGateNum = Math.max(nextGateNum, maxG + 1)` and `nextWireNum = Math.max(nextWireNum, maxW + 1)`. Any new gate or wire created afterward is guaranteed a fresh, non-colliding ID.
