# KiCad PCB DESIGN - 25EC01049


This repository has my inverter project for EC2L104 (Introduction to EDA Tools). The inverter is made with two discrete MOSFETs, a BS250 (PMOS) and a 2N7000 (NMOS), with an LED and a 1k resistor on the output. I drew the schematic and made the PCB layout in KiCad, generated the Gerber files, and simulated the same circuit in LTspice. The Python scripts are for plotting the simulation data, and the last plot compares this inverter with the 65 nm one from the LTspice exercise.

The full report for this project is in `25EC01049 VAIBHAV KATTA KICAD REPORT.pdf` (a .docx copy is also there).

## The circuit and the board

The board runs from 5 V through a screw terminal. The pot gives a variable input voltage, and the 4 pin header J2 brings out POT_W, VIN, VOUT and GND for probing. A jumper between POT_W and VIN lets the pot drive the inverter.

![Schematic](docs/schematic.png)

Parts used:
- J1 - 5V_IN screw terminal
- C1 - 100nF
- RV1 - 10k pot
- Q1 - 2N7000 (NMOS)
- Q2 - BS250 (PMOS)
- R1 - 1k
- D1 - LED
- J2 - 1x4 pin header (1 POT_W, 2 VIN, 3 VOUT, 4 GND)
- 4 M3 mounting holes

The board is a 2 layer through-hole board, about 50 x 40 mm, with a GND pour on the bottom layer. ERC gave 0 errors and 0 warnings, and DRC gave 0 violations.

![PCB layout](docs/pcb_layout.png)
![3D view](docs/pcb_3d_view.png)

## Simulation results

The LTspice circuit is `KICAD.asc`, with the BS250 and 2N7000 manufacturer models, R1 = 1k and an LED model on the output, VDD = 5 V.

![LTspice circuit](docs/ltspice_circuit.png)

1. Operating point at Vin = 0 V gives Vout = 4.94245 V, so the output is high.
2. The switching threshold Vm (where Vout = VDD/2) is 2.349 V for VDD = 5 V and 4.066 V for VDD = 9 V.
3. There is no dead zone at 5 V or 9 V, because VTN + |VTP| = 2.236 + 2.3 = 4.536 V is less than both supplies.
4. LED current from the simulation is 4.24991 mA and the hand calculation (VDD - VF)/R1 gives 4.30746 mA, a difference of 1.34 %.
5. For a 0 to 5 V, 1 kHz pulse the rise time is 5.754 ns and the fall time is 5.211 ns.

![Vout vs Vin](L2_VOUT_VIN.png)
![Switching threshold](L4_VTC.png)
![KiCad vs LTspice VTC](L5_VTC_KiCAD_vs_LTspice.png)

## Files

### KiCad
- `25EC01049_INV.kicad_pro` - project file, open this one first
- `25EC01049_INV.kicad_sch` - schematic
- `25EC01049_INV.kicad_pcb` - PCB layout
- `gerbers/` and `25EC01049_INV_gerbers.zip` - Gerber and drill files for fabrication
- `25EC01049_INV.zip` - project archive
- `25EC01049_INV.csv` - bill of materials

### LTspice
- `KICAD.asc` - the schematic I simulated
- `KICAD.log`, `KICAD.plt` - log and plot settings
- `2N7000.asy`, `2N7000.onsemi.lib` and `BS250.asy`, `BS250.philips.lib` - symbols and models for the two transistors

### Simulation data
- `L2_5V.txt`, `L2_9V.txt` - first DC sweeps for 5 V and 9 V
- `L2_5V_model.txt`, `L2_9V_model.txt` - the same sweeps with the manufacturer models (these are used for the plots)
- `L3_trans.txt` - transient run
- `S7.txt`, `S7_1.txt` - data from the LTspice exercise for comparison (only `S7.txt` is used by the scripts)

### Plots and scripts
- `L2_plots.py` - plots Vout vs Vin, finds Vm and saves `L4_VTC.png`
- `L2_VOUT_VIN.png` - Vout vs Vin for 5 V and 9 V
- `L4_VTC.png` - voltage transfer characteristic with Vm marked
- `L5.py` - makes the KiCad vs LTspice comparison
- `L5_VTC_KiCAD_vs_LTspice.png` - the comparison plot

### Others
- `docs/` - images used in this README
- `25EC01049 VAIBHAV KATTA KICAD REPORT.pdf` and `.docx` - the report


## Tools

KiCad, LTspice, Python (numpy, pandas, matplotlib), and Git/GitHub.
