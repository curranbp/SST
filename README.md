# SST — Solid-State Transformer Trainer

An interactive, single-page training tool that explains how solid-state transformers (SSTs) work.

Open `index.html` in a browser (or enable GitHub Pages on `main`). No build step or dependencies; the only external resource is Google Fonts.

## Tabs
- **AC → AC (direct)** — matrix-type SST: block diagram, waveforms, bidirectional-switch schematic, trade-offs, quiz.
- **AC → DC → AC (three-stage)** — active rectifier, dual active bridge, inverter; load-driven phase shift, DC-link ripple and hold-up, ZVS readout.
- **SST with DC output** — MVAC to an 800 V DC bus: build options, conversion-chain efficiency, droop sharing, three-phase ripple cancellation, DC protection.
- **DC SST vs battery PCS** — where isolation happens, battery-voltage window, round-trip efficiency, which fits where.
- **Economics** — AC-output and DC-output baselines and alternatives: cost of losses, savings, PV, NPV and payback.
- **Why the core shrinks** — Faraday's law, area product, material limits (steel, nanocrystalline, ferrite), sizing calculator.
- **Dual active bridge** — schematic, phasors, SPS/EPS/DPS explorer, power curve, soft-switching map, equations, references.
- **Devices & cell stacking** — cascaded-cell calculator, third-harmonic injection, BIL, device classes and example parts.
- **Grid integration & protection** — three-phase structure, control architecture, fault-current gap, insulation/BIL, standards.
- **Losses & practicalities** — efficiency vs load, DAB vs resonant DCX, practical engineering, deployments.
- **TAM** — analyst forecasts compared, bottom-up TAM/SAM/SOM model for DC-output SSTs.

Default values marked as illustrative or assumptions should be replaced with your own data. Sources are listed in each tab.
