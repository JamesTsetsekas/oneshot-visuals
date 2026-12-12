# The Last Ferry

I chose a Scandinavian-style harbour, a sliding cabin door and a 0.64-second stride. The swell eases to zero while moored so the ramp stays level. The lamp reflects in the nearest visible water beside the pier.

Headless Chrome loaded the local file with no reported errors or external resources. The SVG matched exactly at 0 and 12 seconds. Separate screenshots showed slight pixel-level variation. Sampling at 60 Hz measured less than 0.001 unit of stance drift across 14 foot plants.

Earlier runs peaked at 90.2 and 41.6 ms per frame. After reducing redundant SVG updates, the final 24.5-second run at 1600 × 900 averaged 111 fps and peaked at 41.8 ms. Performance on the review GPU and static-server hosting were not verified.
