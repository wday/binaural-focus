# Binaural Focus

Single-file offline WebAudio harmonic drone and strict L/R binaural beat generator designed for deep focus, downshifting intensity, and external distraction masking.

Open [`index.html`](index.html) directly in any modern browser (stereo headphones required).

## Architecture

- **Strict L/R Binaural Core:** Dedicated left ($f_0 - \Delta f / 2$) and right ($f_0 + \Delta f / 2$) sine oscillators routed through a `ChannelMergerNode(2)` completely dry (bypassing reverb) so interaural phase coherence stays intact, plus an optional `2×` octave beat assist for low fundamentals (e.g., `64 Hz`).
- **Just-Intonation Harmonic Drone Camouflage:** Locked to $f_0$ (`1 : 2 : 3 : 4.5 : 6`) through a slow-breathing dual lowpass so the carrier fuses into a warm cello/organ drone rather than sticking out as a clinical test tone.
- **Non-Locking Upper-Interval Stereo Drift:** 6 upper just-intonation shimmer partials (`3×`, `4.5×`, `5×`, `6×`, `7×`, `9×`) modulated by native audio-thread LFOs at incommensurate ratios (`× 1.618` swell, `× 1.414` stereo pan, subtle pitch wander) feeding a soft `0.41s / 0.59s` stereo cross-delay—runs smoothly even when the browser tab is backgrounded.
- **8-Second Diffuse Non-Metallic Cloud Reverb:** Native `ConvolverNode` using a synthesized decorrelated stereo Gaussian-noise impulse response with a `110 ms` bloom fade-in, progressive air-absorption lowpass damping (`2.8 kHz → 380 Hz`), and sub-mud highpass (`~55 Hz`).
- **Carrier-Notched Ambient Bed:** Optional `Surf` / `Brown` / `Pink` / `No Noise` floor with an automatic notch filter centered at $f_0$.
- **Smooth Ramp & Timer:** Optional smoothstep ramp from a downshift frequency (e.g., `8 Hz`) up to `14 Hz` or `18 Hz` over 15–30 minutes, plus gentle 8-second fade-out timer (`Space` to start/pause).

## Psychoacoustic Note

Headphones are required for genuine binaural beats. Empirical literature finds modest, individual-dependent EEG entrainment effects; much of the practical benefit comes from a low-salience masking bed that dampens external room transients without lyrical or rhythmic cognitive load. Use the **Drone Only (`0 Hz`)** preset to A/B test whether the beat itself helps you.
