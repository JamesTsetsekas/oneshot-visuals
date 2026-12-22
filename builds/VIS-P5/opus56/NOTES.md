Assumptions
- Month totals stay as clear nights in Deviation mode.
- Sequential scale spans 0 to 31; diverging scale spans -15 to +15.
- Small triangles mark values 10 or more nights below the site mean, in both modes.
- Clicking pins without moving keyboard focus.
- Escape keeps the site selection. Filtering out a focused or selected site clears that state; pins survive.
- Deviation differences use unrounded means (may be 0.1 off the printed figures).

Checked in headless Chrome on macOS
- All values, totals and readouts; sorts, filters, pins; animation length.
- Layout from 1280x720 to 1920x1080, also with Arial and Verdana.
- Text contrast; file and server loading.

Not verified
- Windows 11 and Segoe UI, a visible browser, screen readers, laptop GPU speed, colour-blindness simulation, or real viewers.

Known defects
- The readout covers neighbouring values, never the one being read.
