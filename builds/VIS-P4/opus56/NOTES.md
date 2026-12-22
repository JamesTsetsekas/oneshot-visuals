**Assumptions**
- Before t = 5.0 the passenger is already walking behind the doorway (same speed, clipped), so they are centred in it at 5.0.
- The ramp plate is 7 units thick; feet step up onto it.
- The passenger passes in front of the lantern.
- Bob is 2.6 units under way, 0.8 moored.
- The far-end ramp stays raised.
- Warm glints near the quay stand in for the lantern's reflection.

**Checked (macOS, headless Chromium)**
- `?t=0` equals `?t=12`; file, root and sub-path renders match.
- No console messages or external requests.
- Planted-foot drift under 1 unit.
- 60 fps over one loop, Apple M1.

**Not verified**
- Windows, a visible browser window, other GPUs, the 100 ms first-frame limit.

**Known defects**
- Hat height is about 173; the pom-pom reaches 178.
- In very wide windows the artboard's side edges stay faintly visible.
