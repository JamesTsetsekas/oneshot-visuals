# Notes: Glasshouse at Blue Hour

**Assumptions**
- Pond radius 1.0 is the water; the 0.12 rim lies outside it, flush with the floor.
- Lantern centres sit at z = 1.6.
- The wall's top rail casts a band parallel to the wall, displaced 2.24 along +x.
- Floor edge and beds clip the pools.
- Lake and meadow fill below the horizon; edges fade to the page colour.

**Checked (headless Chromium, macOS)**
- Identical pixels from file, server root and sub-path; no console messages or extra requests; no scrollbars at 640x360.
- Blurred brightness peak is inside the glasshouse.
- Fronds cover about 8.5% and do not touch the glasshouse.

**Not verified**
- Chrome on Windows 11; formal HTML validation.

**Known defects**
- Lantern 1 hides part of the tree pot and trunk (fixed positions).
- Plant shadows are simplified and ignore other plants.
