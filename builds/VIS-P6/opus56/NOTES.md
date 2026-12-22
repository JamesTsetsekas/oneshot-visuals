**Assumptions**
- The page starts at rest. Integrator: RK4, dt = 1/480 s.
- R also releases held bobs.
- Space always pauses, even with a button focused; Enter presses that button.
- The hint disappears on the first grab. Several fingers can hold several bobs.
- Colour saturates at ±3 rad/s. Rail segments brighten with twist. Faint lines are recent wave shapes.
- `window.rippleRail` exposes read-only state.

**Checked in headless Chrome, macOS**
- Within 1e-6 of a separate RK4 reference after 10 s (30, 60, 144 Hz).
- Undamped energy drift under 0.001% over 120 s.
- Controls, dragging, emulated touch, six viewports, clean console.
- 60 fps at 1600x900, longest frame 17 ms.

**Not verified**
- Windows, Segoe UI, laptop GPU, visible browser, real touch or pen.

**Known defects**
- End bobs can swing past the stage edge.
- Violent drags tangle the thread.
