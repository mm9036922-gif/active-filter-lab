# Active Filter Lab

An interactive single-page workbench for active op-amp filters, built for the Electronic Circuits 3 course. Everything runs in the browser - no installation, no libraries, no build step.

**Live demo:** https://mm9036922-gif.github.io/active-filter-lab/

## What it does

- **Rotary knobs, not sliders:** every adjustable control is a knob you drag in a circle, turn with the mouse wheel, or set with the arrow keys. Click a knob's value to type an exact number.
- **Four active topologies:** Sallen-Key low-pass, Sallen-Key high-pass, multiple-feedback band-pass and an active twin-T notch, in second order or fourth order (cascaded Butterworth pair).
- **Real component values:** the design engine picks the nearest E6 capacitor and E24 resistor, shows the ideal value, the chosen part and the error it costs.
- **Schematic that redraws itself:** the circuit on the bench follows the topology and prints the values the knobs just designed.
- **Bode plot:** magnitude and phase, ideal versus a real op-amp (LM741, TL072, OPA2134), a plus/minus 5 percent tolerance cloud, and the minus 3 dB crossings marked.
- **Oscilloscope:** input against filtered output in the time domain, with rail clipping and slew-rate limiting drawn when the op-amp cannot keep up.
- **Harmonic spectrum:** the generator's exact Fourier lines before and after the filter - no FFT, no leakage, no windowing.
- **Theory section:** every derivation the page runs on, so each number can be checked by hand.

## Screenshots

![The workbench: signal source, active filter and live readout, all driven by rotary knobs](docs/01-workbench.png)

![Schematic redrawn with the designed component values](docs/02-schematic.png)

![Bode plot with the tolerance cloud and the generator frequency marked](docs/03-bode.png)

![Design sheet: ideal values, chosen E24/E6 parts and the error each one costs](docs/04-design-sheet.png)

## How to use

Open `index.html` in any modern browser, or visit the live demo link above. Pick a topology, turn the cutoff, Q and gain knobs, and watch the schematic, the Bode plot, the scope and the design sheet follow. The presets at the top of the bench are a quick way to see a voice-band low-pass, a 50 Hz notch, a narrow band-pass and a subsonic high-pass.

Built as a course project for Electronic Circuits 3, Thebes Academy.
