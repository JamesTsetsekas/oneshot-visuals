**Conflict:** the binding coordinates make the linkage about 290 units wide (18%), so it cannot span 40% of the artboard. I kept the coordinates. The span is met only by counting the 660-unit sole plate (41%). The right half is quiet bed.

**Assumptions:** Q's stud ends at the crank, so the long links pass over it, briefly hiding it. The O, Q and P labels sit above the links. The ±60 labels sit slightly off their ticks. Where the trail retraces itself, the newest pass shows.

**Checked (headless Chromium, macOS):** 120 frames, joint and length error below 0.002 units; `?t=0` equals `?t=6`; file, root and sub-path renders identical; no console output or scrollbars; about 60 fps.

**Not verified:** Windows Chrome, its fonts, a mid-range GPU, a visible browser, the 100 ms limit.

**Known defects:** links intermittently cover dial labels; at ±60 the pointer tip is hidden, with one barb visible.
