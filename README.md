# 10 W GaN PA, 5 to 6 GHz

A 10 watt GaN power amplifier covering the 5 to 6 GHz band. Schematic, PCB, gerbers, BOM, pick and place, mechanical drawing, the SystemVue simulation set, the S parameter sweeps, the design document and the data sheets used.

Read `CASE_STUDY.pdf` first for the engineering write up.

## What it solves

The project sits in fixed wireless, UNII band radio and S band test transmit. A radio integrator wanting a clean 10 W out at the top of the 5 GHz band and into the lower 6 GHz UNII extension has to source a discrete GaN device because the integrated PA modules do not hit the power level. GaN at 5 to 6 GHz is unforgiving on layout. The drain bias has to come in through a high impedance line that does not load the output match, the output match has to hit a low impedance because the device is moving real current, the substrate has to be low loss at the band edge, and the thermal path has to pull the dissipated power off the die or the device degrades on the first hour of operation. This design has all of those addressed, and the simulation set and the S parameter sweeps in the folder document what was tuned against what.

## Files

| File | What it is |
|---|---|
| `SCH_Schematic1_2026-01-16.pdf` | Schematic. |
| `PCB_PCB1_2026-01-16.pdf` | PCB artwork. |
| `Gerber_PCB1_2026-01-16.zip` | Manufacturable gerber set. |
| `BOM_Board1_PCB1_2026-01-16.xlsx`, `PickAndPlace_PCB1_2026-01-16.xlsx` | BOM and pick and place. |
| `3D_PCB1_2026-01-16.step`, `PA Mechanical Design V1.0.stp` | 3D models for the fit check. |
| `Data Sheets/` | Vendor data sheets the design was built against. |
| `EasyEDA Workspace/` | EasyEDA workspace files. |
| `SystemVue Simulations/` | The SystemVue simulation set. |
| `SnPs/` | S parameter sweeps from the simulation and from the bench. |
| `RF PA design 5 to 6 GHz V1.0.docx` | The written design document. |
| `PA Design BLock Diagram.vsdx` | Block diagram in Visio. |
| `Visuals/` | Plots, layout renders and screenshots used in the case study. |

## Stack

GaN HEMT for the active device, EasyEDA Pro for schematic and PCB, Keysight SystemVue for the system simulation, low loss substrate sized for 5 to 6 GHz, machined mechanical heatsink for the thermal path.
