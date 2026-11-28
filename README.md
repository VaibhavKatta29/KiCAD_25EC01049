# KiCad-Based Inverter Design

This repository contains the design files, simulation data, plots, and documentation for an inverter project developed using **KiCad** and **LTspice**.

The project brings together circuit design, PCB layout, simulation, and fabrication-output generation in one workflow.

## Project Overview

The main hardware design is an inverter circuit. The repository includes its KiCad schematic and PCB layout, along with Gerber manufacturing files. Supporting LTspice files and Python scripts are included for circuit simulation and analysis.

## Repository Contents

| File / Folder | Description |
|---|---|
| `25EC01049_INV.kicad_sch` | KiCad circuit schematic |
| `25EC01049_INV.kicad_pcb` | PCB layout |
| `25EC01049_INV.kicad_pro` | KiCad project configuration |
| `gerbers/` | Gerber fabrication outputs |
| `25EC01049_INV_gerbers.zip` | Compressed Gerber files |
| `25EC01049_INV.zip` | Packaged KiCad project files |
| `25EC01049_INV.csv` | Supporting component / project data |
| `Draft4.asc` | LTspice schematic |
| `Draft4.log` | LTspice simulation log |
| `Draft4.plt` | LTspice plot settings |
| `L2_5V.txt`, `L2_9V.txt` | Simulation data for the corresponding input conditions |
| `L2_5V_model.txt`, `L2_9V_model.txt` | Model-related simulation data |
| `L3_trans.txt` | Transient simulation data |
| `L2_plots.py` | Python script for plotting simulation results |
| `L2_VOUT_VIN.png` | Output-versus-input voltage plot |
| `L4_VTC.png` | Voltage-transfer characteristic plot |
| `L5.py` | Python script for plotting / comparing VTC results |
| `L5_VTC_KiCAD_vs_LTspice.png` | KiCad and LTspice VTC comparison |
| `2N7000.asy`, `2N7000.onsemi.lib` | 2N7000 device symbol and model library |
| `BS250.asy`, `BS250.philips.lib` | BS250 device symbol and model library |
| `S7.txt`, `S7_1.txt` | Additional simulation data |
| `25EC01049 VAIBHAV KATTA KICAD REPORT.docx` | Project report |

## Tools Used

- **KiCad** – schematic capture and PCB layout.
- **LTspice** – circuit simulation and waveform analysis.
- **Python** – processing and plotting simulation data.
- **Git and GitHub** – version control and project documentation.

## Getting Started

### 1. Open the KiCad design

1. Clone or download this repository.
2. Open `25EC01049_INV.kicad_pro` in KiCad.
3. Open the schematic (`25EC01049_INV.kicad_sch`) to inspect the circuit.
4. Open the PCB layout (`25EC01049_INV.kicad_pcb`) to view the board.

### 2. View the fabrication files

The `gerbers/` folder contains the PCB fabrication outputs. The compressed archive `25EC01049_INV_gerbers.zip` is also provided.

Use a Gerber viewer, such as the one available in KiCad, to inspect the fabrication layers.

### 3. View the simulation results

Open `Draft4.asc` in LTspice to inspect the simulation schematic. The `.txt`, `.log`, and `.plt` files contain supporting simulation data and plot settings.

### 4. Generate plots

The Python scripts can be used to process and plot the supplied simulation data.

Install the required Python packages (if not already installed):

```bash
pip install numpy pandas matplotlib
```

Run a plotting script from the repository directory:

```bash
python L2_plots.py
```

Run `L5.py` similarly when you want to generate the corresponding VTC plot. Check the script for its expected input filenames and working-directory assumptions before running it.

## Project Report

The detailed project report is available here:

[`25EC01049 VAIBHAV KATTA KICAD REPORT.docx`](./25EC01049%20VAIBHAV%20KATTA%20KICAD%20REPORT.docx)

## Author

**Vaibhav Katta**  
Roll No.: **25EC01049**  
Electronics and Communication Engineering  
Indian Institute of Technology Bhubaneswar

---

*This repository is maintained for academic and learning purposes.*
