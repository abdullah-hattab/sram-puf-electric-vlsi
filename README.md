# 4×4 Schmitt-Trigger-Assisted SRAM PUF

A 16-bit SRAM-based **physically unclonable function (PUF)** with a Schmitt-trigger readout and a two-sample unstable-bit detector. We designed the schematics and the full-custom layout in Electric VLSI, using C5/MOSIS-style CMOS models, and simulated the design in SPICE.

Course project for Digital Integrated Circuits, Department of Electrical and Computer Engineering, Birzeit University (2026).

![4×4 PUF array schematic](images/puf-array-schematic.png)

## What it does

A PUF gets a device-specific key from small transistor differences, so no key has to be stored in memory. Each SRAM cell settles to 0 or 1 at power-up, depending on which side of the latch is stronger.

The design is built bottom-up:

| Block | Role |
|---|---|
| `Inv` | CMOS inverter, reused in the Schmitt trigger |
| `SRAM_CELL` | 6T cross-coupled cell that produces the raw bit |
| `Schmitt_trigger` | Turns the cell's internal node into a clean digital level |
| `PUF_1b` | One SRAM cell plus the Schmitt-trigger readout |
| `PUF_Array` | 16 × `PUF_1b` in a 4×4 grid |
| `UNSABLE_DE` | Unstable-bit detector: two flip-flops sample the bit at different times, and an XOR flags a mismatch |
| `array_plus_DE` | Top level: array plus detectors |

![Unstable-bit detector schematic](images/unstable-detector-schematic.png)

`UNSABLE_DE` is a typo in the original cell name. The report calls it `UNSTABLE_DE`.

## Results

All values are from simulation. No chip was fabricated.

| Metric | Baseline (raw SRAM) | Proposed (Schmitt readout) |
|---|---|---|
| 16-bit response | `0101101001011010` | `0101101001011010` |
| Bit-error rate, 4.5–5.5 V and −40 to 85 °C | 0% | 0% |
| Hysteresis | None | 557 mV |
| Estimated average power | 185.82 mW | 132.03 mW (−28.95%) |

| 1-bit PUF cell schematic | SRAM cell layout |
|---|---|
| ![PUF_1b schematic](images/puf-1b-schematic.png) | ![SRAM cell layout](images/sram-cell-layout.png) |

| 4×4 array layout | Schmitt-trigger hysteresis |
|---|---|
| ![PUF array layout](images/puf-array-layout.png) | ![Schmitt trigger waveform](images/schmitt-hysteresis.png) |

## Repository structure

```
electric/
  IC_Project_all.jelib    Main library: all cells of the proposed design
  CMOS_XOR.jelib          XOR gate library, used by the main library
  FF_Rising.jelib         Flip-flop library, used by the main library
  Before_Dev.jelib        Baseline design (raw SRAM, no Schmitt trigger)
  array_plus_DE.spi       SPICE deck exported from the top-level layout
  spice_header.spi        SPICE model header
  projsettings.xml        Electric project settings
docs/
  paper.pdf               Full report
  presentation.pdf        Slides
  spice-testbenches-and-results.docx   Testbench code and waveforms
images/                   Figures used in this README
```

## How to open and simulate

1. Install [Electric VLSI](https://www.staticfreesoft.com/) and a SPICE simulator such as LTspice.
2. In Electric, open `electric/IC_Project_all.jelib`. Keep the other `.jelib` files in the same folder, because the main library uses them.
3. Get the `C5_models.txt` transistor model file. It is not included in this repository.
4. In `electric/spice_header.spi`, change the `.include` line to the location of `C5_models.txt` on your computer. Some testbenches inside the cells have their own `.include` line, so change that too if the simulator can't find the file.
5. Export the SPICE deck of a cell from Electric and run it, or copy a testbench from `docs/spice-testbenches-and-results.docx`.

## Limitations

- Transistor mismatch is a fixed value per cell, not a random (Monte Carlo) variation. The response is therefore a repeatable pattern, not a random key, and uniqueness was not measured.
- The top-level schematic has 16 detectors, one per bit. The top-level layout has 8, covering the first and last rows.
- In the SPICE deck exported from the top-level layout, the array and the detectors have VDD and ground on the same net. The layout needs to be checked for a power-rail short.
- `array_plus_DE.spi` does not run on its own. It includes a second file, `array_plus_DE_layout.spi`, that is not in this repository.
- Post-layout simulation covers four blocks: inverter, SRAM cell, Schmitt trigger and `PUF_1b`. The extracted Schmitt trigger has a narrower output swing than its schematic, and the cause is still open.

## Team

- Ghaleb Shakhsheer
- Mohammad Obeidallah
- Ahmad Khdair
- Abdallah Hattab ([@abdullah-hattab](https://github.com/abdullah-hattab))

## Reference

The design is inspired by Y. He, D. Li, Z. Yu and K. Yang, "ASCH-PUF: A 'Zero' Bit Error Rate CMOS Physically Unclonable Function with Dual-Mode Low-Cost Stabilization," *IEEE Journal of Solid-State Circuits*, 2023.
