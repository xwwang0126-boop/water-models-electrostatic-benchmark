# water-models-electrostatic-benchmark
Data and code for "A Common Condensed-Phase Electrostatic Framework Underlying Empirical Water Models". Features AMBER inputs for water &amp; dipeptides, Fortran QM/MM energy/ESP codes, and the pneq.sh EEC charge-fitting tool.
# A Common Condensed-Phase Electrostatic Framework Underlying Empirical Water Models

This repository contains all the supporting data, molecular dynamics (MD) simulation inputs, trajectory analysis scripts, and Fortran/Python source codes for our study benchmarking modern empirical fixed-charge water models against high-level QM/MM reference calculations and QM/MM-derived electrostatic energy-based charge (EEC) models.

---

## Repository Structure & File Descriptions

The repository is organized into specific directories based on the simulation environments (bulk water vs. heterogeneous dipeptide environments):

### 1. Pure Bulk Water Directories (`OPC/`, `OPC3/`, `TIP4P2005/`, `TIP4Pɛ/`, `TIP4P-FB/`, `TIP4P-ST/`)
Each of these folders represents a specific water model benchmarked in bulk liquid phase, containing:
* **Topology & Coordinates:** `p.top` (AMBER topology) and `p.crd` (initial coordinates).
* **MD Protocols:** `min.in` (minimization), `heat.in` (heating), and `md.in` (production MD setup).
* **Execution & Processing:** * `runMD.sh`: Shell script to execute the simulation workflow.
  * `ptrajcrd.in`: `cpptraj` input script for centering the system and processing trajectories.
* **QM/MM & Electrostatics Analysis Codes:**
  * `mp2coe.f90`: Fortran program for high-level QM/MM reference analysis.
  * `cal9p.f90`: Fortran program designed for calculating external electrostatic potentials (ESP).
  * `*ccie*.f90` (files containing `ccie`): Fortran routines for calculating water-environment electrostatic interaction energies based on classical charge models.
  * `redu.sh`: Shell script to streamline and execute the analysis pipeline.

### 2. Heterogeneous Solute Environments (`Arg-TIP4P-ST/`, `Asp-TIP4P-ST/`, `Lys-TIP4P-ST/`)
These folders contain simulations of solvated dipeptides (`ACE-Arg-NME`, `ACE-Asp-NME`, and `ACE-Lys-NME`) in a TIP4P-ST water box to test electrostatic transferability:
* **Topology & Coordinates:** `p.top` and `p.crd`.
* **MD Protocols:** `min1.in`, `min2.in` (two-stage minimization), `heat.in`, and `md.in`.
* **Execution & Processing:**
  * `ptrajcrd.in`: `cpptraj` input script for image centering and trajectory processing.
  * `ce.sh`: Shell script to automate the analysis workflow.
* **QM/MM & Solute-Water Interaction Codes:**
  * `mp2w.f90`: Fortran program optimized for QM/MM dipeptide-water interaction analysis.
  * `calwst.f90`: Fortran program for calculating external electrostatic potentials in the dipeptide-water system.
  * `pst.f90`: Fortran code to calculate electrostatic interaction energies based on the extracted external ESP.

### 3. Core Charge Fitting Tool (`/` Root Directory)
* **`pneq.sh`**: The core Python-driven framework developed for fitting the **Electrostatic Energy-based Charges (EECs)** of water molecules to reproduce condensed-phase reference energies.

---

## Workflow Guide

### Phase 1: Molecular Dynamics (MD)
To replicate the trajectories for any bulk water model, navigate to its folder and execute:
```bash
chmod +x runMD.sh
./runMD.sh
