# KiCad Inverter - 25EC01049

Vaibhav Katta, 25EC01049

This repository has my inverter project. This project was done by drawing the schematic and making the PCB layout in KiCad, generating the Gerber files, and simulating the same circuit in LTspice. The Python scripts are for plotting the simulation data, and the last plot compares the KiCad and LTspice results.

The full report for this project is in `25EC01049 VAIBHAV KATTA KICAD REPORT.docx`.

## Files

# KiCad
- `25EC01049_INV.kicad_pro` - project file, open this one first
- `25EC01049_INV.kicad_sch` - schematic
- `25EC01049_INV.kicad_pcb` - PCB layout
- `gerbers/` and `25EC01049_INV_gerbers.zip` - Gerber files for fabrication
- `25EC01049_INV.zip` - zipped copy of the KiCad project
- `25EC01049_INV.csv` - component data

# LTspice
- `Draft4.asc` - the schematic I simulated
- `Draft4.log`, `Draft4.plt` - log and plot settings
- `2N7000.asy`, `2N7000.onsemi.lib` and `BS250.asy`, `BS250.philips.lib` - symbols and models for the two transistors

# Simulation data
- `L2_5V.txt`, `L2_9V.txt` and `L2_5V_model.txt`, `L2_9V_model.txt` - the 5V and 9V runs
- `L3_trans.txt` - transient run
- `S7.txt`, `S7_1.txt` - data from ltspice exercise for comparison

# Plots and scripts
- `L2_plots.py` makes `L2_VOUT_VIN.png` (Vout vs Vin)
- `L4_VTC.png` - voltage transfer characteristic
- `L5.py` makes `L5_VTC_KiCAD_vs_LTspice.png` (KiCad vs LTspice VTC)

## How to use it

To look at the board, clone the repo and open `25EC01049_INV.kicad_pro` in KiCad. From there you can open the schematic and the PCB. KiCad's Gerber viewer works for checking the fabrication layers.

To look at the simulation, open `Draft4.asc` in LTspice. The `.asy` and `.lib` files need to stay in the same folder so the transistor models load.

To redo the plots you need Python 3 with a few packages:

    pip install numpy pandas matplotlib

Then run the script from the repo folder:

    python L2_plots.py

`L5.py` works the same way. The scripts read the data files by name, so keep the `.txt` files where they are.

## Tools

KiCad, LTspice, Python (numpy, pandas, matplotlib), and Git/GitHub.
