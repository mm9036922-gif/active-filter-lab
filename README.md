# Active Filter Lab

An interactive single-page workbench for active op-amp filters, built for the Electronic Circuits 3 course. Everything runs in the browser - no installation, no libraries, no build step.

**Live demo:** https://mm9036922-gif.github.io/active-filter-lab/

![Sallen-Key low-pass on the bench](docs/sallen-key-lowpass.png)

## What it does

- **Rotary knobs, not sliders.** Every adjustable control is a knob you drag in a circle, turn with the mouse wheel, or set with the arrow keys. Click a knob's value to type an exact number.
- **Five active topologies:** first-order active low-pass, first-order active high-pass, Sallen-Key low-pass, Sallen-Key high-pass and multiple-feedback band-pass. The Sallen-Key stages also run in fourth order as a cascade of two Butterworth sections.
- **Any component value, any unit.** Tap a printed value on the schematic and set that one part to any number you type, in ohm, kilo-ohm or mega-ohm, or in pico, nano, micro or farad. Nothing is snapped or rounded; values outside the standard series are marked `custom` in the design sheet and used exactly as typed.
- **Schematic that redraws itself** for the chosen topology and prints the values the design just produced. On a phone the schematic keeps its real size and pans and zooms instead of shrinking to fit.
- **Bode plot** with magnitude and phase, ideal against a real op-amp (LM741, TL072, OPA2134), a plus/minus 5 percent tolerance cloud and the minus 3 dB crossings marked.
- **Oscilloscope** showing input against filtered output in the time domain, with rail clipping and slew-rate limiting drawn when the amplifier cannot keep up.
- **Harmonic spectrum** of the generator's exact Fourier lines before and after the filter - no FFT, no leakage, no windowing - with THD at the input and after the filter.
- **Engineer numbers** under the plots: the measured roll-off in dB per decade, the filter order, and the THD of the current waveform.
- **Presentation mode** with six guided steps and large next/back buttons, and a **share link** that encodes the whole design into the URL.
- **Theory section** with every derivation the page runs on, so each number can be checked by hand.

![Bode plot and harmonic spectrum](docs/bode-and-spectrum.png)

## First order against second order

The order of a filter sets the slope **after** the cutoff, and it works the other way round **before** it. A single pole gives -20 dB/decade; two poles give -40. In the passband the second-order Butterworth response is flatter, so at the same cutoff the first-order stage is the one that is further down:

| Frequency | 1st order | 2nd order Butterworth (Q = 0.707) |
| --- | --- | --- |
| 0.5 f0 | -0.97 dB | -0.26 dB |
| f0 | -3.01 dB | -3.01 dB |
| 2 f0 | -6.99 dB | -12.30 dB |
| 10 f0 | -20.04 dB | -40.00 dB |

A higher order buys a steeper stopband and a flatter passband, not more attenuation everywhere. The page draws both shapes and measures the slope one decade into the stopband.

## Topologies and design equations

| Topology | Order | f0 | Gain |
| --- | --- | --- | --- |
| Active low-pass | 1 | 1 / (2 pi R1 C1) | K = 1 + R2/R3 |
| Active high-pass | 1 | 1 / (2 pi R4 C2) | K = 1 + R5/R6 |
| Sallen-Key low-pass / high-pass | 2 | 1 / (2 pi R C) | K = 3 - 1/Q |
| Multiple-feedback band-pass | 2 | (1 / 2 pi C) sqrt((R1+R3)/(R1 R2 R3)) | H0 = R2 / 2R1 |

![First-order active low-pass](docs/active-lowpass-1st-order.png)

## Design sheet

![Design sheet](docs/design-sheet.png)

Every part is listed with the ideal value the mathematics asks for, the value actually chosen, and the error that standard values cost. A 1 percent resistor and a 5 percent film capacitor are assumed when the tolerance cloud is switched on.

## How to use

Open `index.html` in any modern browser, or visit the live demo. Pick a topology, turn the cutoff, Q and gain knobs, and watch the schematic, the Bode plot, the scope and the design sheet follow. The presets at the top of the bench are a quick way to reach a voice-band low-pass, a first-order low-pass, a narrow band-pass and a subsonic high-pass.

Q is parked on the two first-order topologies, because a single pole has no quality factor to set.

## Files

- `index.html` - the whole workbench: markup, styles and scripts in one file.
- `docs/` - screenshots used in this README.
- `Active-Filters-Report.pdf` - the written report for the course.
- `LICENSE` - all rights reserved.

## Contact

The live page carries Facebook, WhatsApp and Call buttons on the right-hand side.

Built as a course project for Electronic Circuits 3, Thebes Academy.
