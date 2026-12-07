# PMSM Flux Vector Control for ePowertrains

MATLAB/Simulink academic group project on the modeling and flux vector control (FVC) of a permanent magnet synchronous motor (PMSM) drive for electric powertrain applications.

**Course:** Electric Motor Drives for ePowertrains — Politecnico di Torino, MSc Mechatronics Engineering.

## Project overview

The project combines nonlinear magnetic characterization, loss-map preprocessing, inverter modeling and digital motor control in a Simulink drive model. Rather than relying solely on constant inductances, the preprocessing scripts use current-dependent magnetic maps to represent the machine and construct control references under current and stator-flux constraints.

## Technical approach

- **Magnetic modeling:** direct and inverse d-q flux maps, interpolation and apparent/differential inductance maps, including cross-coupling terms.
- **Operating limits and control references:** maximum torque per stator-flux limit and lookup tables selecting minimum-current operating points on constant-torque contours subject to current and flux limits.
- **Machine losses:** preprocessing of permanent-magnet and iron-loss data and skin-effect voltage-loss maps.
- **Inverter nonidealities:** temperature-dependent MOSFET on-state resistance, dead time and switching-energy data.
- **Digital control:** PI controller settings, PWM sampling and delay, flux estimation and voltage-margin configuration.

## Model architecture

The top-level [Simulink model](FVC.slx) contains torque and speed reference generation, a digital controller (MCU), a voltage source inverter and a PMSM subsystem. Initialization loads the processed maps from `end_data/` through [sim_settings.m](sim_settings.m).

## Simulation configuration

| Parameter | Configured value |
| --- | --- |
| DC-link voltage | Random continuous value between 300 and 420 V at initialization |
| Switching frequency | 9 kHz |
| Controller sampling frequency | 9 kHz |
| Mode | PWM by default; averaged inverter option |
| Inverter dead time | 700 ns |
| Maximum speed setting | 18,100 rpm |
| Reference acceleration | 1,500 rpm/s |
| Voltage safety coefficient | 0.85 |

These are model settings, not measured or independently validated performance results.

## Repository contents

| File or directory | Purpose |
| --- | --- |
| [FVC.slx](FVC.slx) | Integrated motor-drive model |
| [sim_settings.m](sim_settings.m) | Simulation initialization and control settings |
| [elab_inverse_maps.m](elab_inverse_maps.m) | Direct and inverse magnetic map generation |
| [elab_inductances.m](elab_inductances.m) | Apparent and differential inductance maps |
| [elab_synchronous_losses.m](elab_synchronous_losses.m) | PM, iron and skin-effect loss maps |
| [elab_vsi_voltage_errors.m](elab_vsi_voltage_errors.m) | Inverter resistance, dead time and switching-energy data |
| [compute_max_torque.m](compute_max_torque.m) | Torque limits versus stator flux |
| [compute_luts.m](compute_luts.m) | Current and flux reference lookup tables |
| [functions/](functions/) | Iso-level computation helper |
| [start_data/](start_data/) | Original motor dataset, `SM_1.mat` |
| [end_data/](end_data/) | Eight processed MAT files |

## Getting started

The model metadata identifies MATLAB/Simulink **R2026b**. Windows-style paths are used in several scripts. MATLAB and Simulink are required; Curve Fitting Toolbox is used by the inverter preprocessing script. The full model dependency list has not been verified.

1. Clone or download the repository and open its root directory as the MATLAB current folder.
2. Open the model with `open_system('FVC.slx')`.
3. Review the simulation settings and installed toolbox requirements before running. The model's `InitFcn` callback invokes `sim_settings` automatically.
4. Run the model using the supplied processed maps. The DC-link voltage is randomized during initialization, so repeated runs need not use the same voltage.

### Regenerating maps (optional)

The processed maps are already included; regeneration is not required for the intended simulation workflow. The preprocessing scripts save MAT files using relative filenames, generally into the current folder. If regenerating, work in a separate copy of the repository, inspect the generated files, and explicitly update the corresponding files in `end_data/`. Generate `max_torque.mat` before running `compute_luts.m`. Do not assume newly generated root-level MAT files automatically replace the supplied maps. Regeneration has not been tested end to end.

## Validation and scope

This repository documents an academic simulation project, not a hardware-validated or production-ready drive. The simulation has not been independently executed after repository cleanup. No efficiency, torque-tracking, stability or runtime performance claims are made without verified simulation results. The original source algorithms and Simulink model are retained; two dataset load paths were adjusted to avoid duplicating `SM_1.mat`.

## Authors

Group project by Francesco Leopizzi, Antonio Marinelli and Mauro Barile. Individual contributions are not separately documented. The motor dataset and processed maps are included with publication permission confirmed by the contributor. The original third-party MOSFET module datasheet is not redistributed.
