# SST — Solid-State Transformer Trainer

An interactive, single-page training tool that explains how solid-state transformers work.

Open `index.html` in a browser (or enable GitHub Pages on `main`). No build step or dependencies; the only external resource is Google Fonts.

## Tabs
- **AC → AC (direct)** — matrix-type SST: block diagram, waveforms at each stage, bidirectional-switch schematic, trade-offs, quiz.
- **AC → DC → AC (three-stage)** — active rectifier, dual active bridge, inverter: live waveforms, power-flow direction, ZVS readout, schematic, trade-offs, quiz.
- **Dual active bridge** — schematic, phasor view, operating-point explorer (SPS / EPS / DPS), P–φ curve, soft-switching map, key equations, modulation and design notes, references.
- **Devices & cell stacking** — cascaded-cell (ISOP) calculator, one-phase stack diagram, multilevel staircase, alternative structures, device classes with example part numbers.

Example values are illustrative; check device datasheets for real designs.
