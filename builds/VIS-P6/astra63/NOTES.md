Ripple Rail starts at rest. The nearest bob within 30 stage units wins a grab. One pointer controls one bob. Violet and amber show negative and positive angular velocity, saturating at ±2 rad/s. The lake reflections are stylized. Large swings can overlap or leave the artboard because the rods retain their specified length.

I checked the local file in headless Chrome with keyboard, mouse, emulated touch and pen, and several viewport sizes. The 1/480-second RK4 solver matched an independent finer-step reference within 0.0001 over four seconds for all six settings. Maximum relative energy drift was below 0.00001% over 30 simulated undamped seconds.

One optimized 1600×900 sample averaged 58.6 fps with a 35.5 ms longest frame. Performance varied during development. Physical devices, sustained performance on the target GPU, and static-server hosting were not verified.
