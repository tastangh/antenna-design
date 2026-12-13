# 1.58 GHz Probe-Fed T-Shaped Microstrip Patch Antenna (ANSYS HFSS)

![Tool](https://img.shields.io/badge/Tool-ANSYS%20HFSS%2013.0-005A9C)
![Band](https://img.shields.io/badge/Center%20Frequency-1.58%20GHz-2E7D32)
![Substrate](https://img.shields.io/badge/Substrate-FR4%20(%CE%B5r%3D4.4)-6A1B9A)
![License](https://img.shields.io/badge/License-Unlicensed-lightgrey)

Coaxial probe-fed T-shaped microstrip patch antenna designed for 1.58 GHz (L1-band) operation on a 1.6 mm FR4-epoxy substrate (`εr = 4.4`, `tanδ = 0.02`), modeled and simulated in ANSYS HFSS 13.0. The T-shaped radiator is formed from a 40 mm x 40 mm Perfect-E patch with two symmetric 13 mm x 26 mm rectangular cutouts and is excited by a 50-ohm coaxial wave port at `(20 mm, 39 mm)`.

## Simulation Results

### 3D HFSS Geometry
![3D HFSS Geometry](docs/assets/hfss-3d-geometry.png)

### Return Loss (`S11`, 1–10 GHz)
![S11 Return Loss](docs/assets/s11-return-loss.png)

### 3D Total Gain & 2D Radiation Pattern
| 3D Total Gain (`dB(GainTotal)`) | 2D Radiation Pattern (`dB(rETotal)`) |
| :---: | :---: |
| ![3D Total Gain](docs/assets/gain-3d-pattern.png) | ![2D Radiation Pattern](docs/assets/radiation-pattern-2d.png) |

## Design Specifications & Simulated Performance

### Substrate & Geometric Parameters
Verified directly from [`sim/t-shaped-microstrip-patch-antenna.hfss`](sim/t-shaped-microstrip-patch-antenna.hfss) and [`docs/t-shaped-microstrip-patch-antenna-report.pdf`](docs/t-shaped-microstrip-patch-antenna-report.pdf):

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| Antenna Topology | T-shaped microstrip patch | `40 mm x 40 mm` base with two `13 mm x 26 mm` symmetric cutouts |
| Substrate Material | `FR4_epoxy` | `εr = 4.4`, `tanδ = 0.02`, `σ = 0.294 S/m` |
| Substrate Dimensions | `50 mm x 50 mm x 1.6 mm` | Spans `[-5, 45] mm` in X/Y, `[-1.6, 0] mm` in Z |
| Ground Plane (`toprak1`) | `50 mm x 50 mm` Perfect E | Finite ground at `z = -1.6 mm` with coaxial feed clearance |
| Patch Conductor (`yama1`) | Perfect E sheet | `z = 0 mm`, `14 mm` stem width, `40 mm` top bar width |
| Feed Mechanism | Coaxial probe (`Wave Port 1`) | Center `(20 mm, 39 mm)`, inner pin `r = 0.81 mm` (PEC), outer `r = 2.9 mm` (vacuum) |
| Radiation Boundary (`isima1`) | `50 mm x 50 mm x 15 mm` airbox | `Radiation` boundary on 5 faces (`z = -1.6 mm` to `13.4 mm`) |
| Solver Setup (`Setup1`) | `HfssDriven` at `1.58 GHz` | `MaxDeltaS = 0.02`, `MaximumPasses = 5`, `BasisOrder = 1` |
| Frequency Sweep (`Sweep`) | `1 GHz` to `10 GHz` (`Fast`) | `LinearCount`, `91` points (`100 MHz` step) |

### Simulated RF Metrics
| Metric | Value | Frequency / Condition |
| :--- | :--- | :--- |
| Target Center Frequency | `1.58 GHz` | Driven solution frequency |
| Return Loss (`S11`) at `1.58 GHz` | `-8.05 dB` | Reported in PDF Section 2 |
| Minimum `S11` (L1 Band) | `-8.47 dB` | `1.56 GHz` |
| VSWR (`dB(VSWR(1))` / Linear) | `7.16 dB` (~`2.28` linear) | At `1.58 GHz` (PDF reports `7.16` from `dB(VSWR(1))` plot) |
| Reported Bandwidth | `~3.5–4 MHz` | Narrowband response around L1 dip |
| Peak Total Gain (`dB(GainTotal)`) | `-5.84 dB` | Broadside (`+Z`), from 3D gain legend |

## Simulation Workflow

```mermaid
flowchart LR
    A["Geometry & Substrate<br/>FR4 50x50x1.6 mm, T-Patch"] --> B["Port & Boundaries<br/>Coax Wave Port 1, PerfE, Rad1"]
    B --> C["Adaptive Mesh & Sweep<br/>1.58 GHz, 1-10 GHz Fast"]
    C --> D["Post-Processing<br/>S11, dB(VSWR), GainTotal, rETotal"]
```

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── verify-links.yml
├── docs/
│   ├── assets/
│   │   ├── design-calculations.png
│   │   ├── gain-3d-pattern.png
│   │   ├── hfss-3d-geometry.png
│   │   ├── impedance-bandwidth.png
│   │   ├── patch-geometry-diagram.png
│   │   ├── radiation-pattern-2d.png
│   │   ├── s11-return-loss.png
│   │   └── vswr-plot.png
│   └── t-shaped-microstrip-patch-antenna-report.pdf
├── sim/
│   └── t-shaped-microstrip-patch-antenna.hfss
├── .gitattributes
├── .gitignore
└── README.md
```

## Prerequisites & How to Run

- **Software:** ANSYS HFSS 13.0 or newer (ANSYS Electronics Desktop / AEDT imports legacy `.hfss` projects).
- **Note on Results Cache:** Solver cache directories (`*.hfssresults/`, `*.aedtresults/`) are intentionally excluded via `.gitignore` to keep the repository lightweight.

To reproduce the simulation:
1. Open `sim/t-shaped-microstrip-patch-antenna.hfss` in ANSYS HFSS / Electronics Desktop.
2. In the Project Manager, expand `HFSSDesign1` -> `Analysis` -> `Setup1`.
3. Right-click `Setup1` and select **Analyze** to run the adaptive mesh at `1.58 GHz` and the `1–10 GHz` fast frequency sweep.
4. Expand `Results` to inspect the pre-configured `Geri Dönüş Kaybı (Return Loss)`, `Duran Dalga Voltaj Oranı (VSWR)`, `Kazanç Grafiği (GainTotal)`, and `Işıma Karakteristiği (rETotal)` plots.

## Design Notes & Limitations

- **Simulation-Only Validation:** All performance figures in this repository are derived from ANSYS HFSS finite-element simulation. No VNA S-parameter or anechoic chamber radiation measurements are included.
- **Impedance Matching & Gain:** At `1.58 GHz`, simulated `S11` is `-8.05 dB` (above the `-10 dB` threshold) and peak `GainTotal` is `-5.84 dB`, primarily due to FR4 dielectric loss (`tanδ = 0.02`), thin substrate (`h = 1.6 mm`), and feed-point impedance mismatch. Higher-order resonances appear near `3.4 GHz` (`~-14.8 dB`) and `5.8 GHz` (`~-10.3 dB`) in the `1–10 GHz` sweep.
- **VSWR Unit Note:** The HFSS report plots `dB(VSWR(1))` (`20 * log10(VSWR)`). The `7.16` value noted in the Turkish report corresponds to `7.16 dB`, which equals a linear VSWR of `~2.28` (consistent with `S11 = -8.05 dB`, `VSWR = 2.31`).
- **Radiation Box Height:** The `isima1` airbox extends `13.4 mm` above the patch (`< λ0 / 4 ≈ 47.5 mm` at `1.58 GHz`); expanding the airbox to at least `λ0 / 4` on all sides is recommended if re-optimizing for higher accuracy.

## Documentation & License

- **Technical Report (Turkish):** [`docs/t-shaped-microstrip-patch-antenna-report.pdf`](docs/t-shaped-microstrip-patch-antenna-report.pdf)
- **License:** No `LICENSE` file is currently present in this repository. All rights remain with the author unless an open-source license (such as MIT) is added.
