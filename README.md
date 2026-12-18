# Let's Go NMR

A free NMR processing and simulation tool that runs entirely in the browser. It is one self-contained `index.html` file with no external libraries, fonts or servers. Spectra are read on your own device and are never uploaded.

## Use it

Open `index.html` in any modern browser, or use the GitHub Pages site for this repository.

## Features

**Open data**
- Bruker experiment folders or `.zip` files: raw `fid` (Fourier transform, apodization, digital-filter removal) or processed `1r`/`1i`
- JCAMP-DX (`.jdx`, `.dx`), including compressed ASDF data and NTUPLES real/imaginary pages
- CSV/TXT with ppm and intensity columns
- Saved Let's Go NMR projects (`.json`) and SpinSpec spin-system files (`.set`)

**Process**
- Automatic and manual zero- and first-order phasing
- Polynomial baseline correction
- Referencing to the solvent residual, TMS or any peak

**Analyse**
- Peak picking, with an automatic threshold or by tapping
- Integration, by dragging or automatically, normalised to a known proton count
- Multiplet detection (s, d, t, q, p, dd, m) with J in Hz
- Polymer end-group analysis (DPn and Mn)

**Simulate**
- Exact spin-½ simulation of up to 12 spins by block diagonalization of the Hamiltonian
- High-field, Earth's-field and zero-field spectra
- Mixed nuclei: ¹H, ¹³C, ¹⁵N, ¹⁹F, ²⁹Si, ³¹P, ³He or a custom γ
- Field sweeps, transition-list CSV and a built-in model library

**Report and export**
- ACS-style characterization line, ready to copy
- Publication figures as SVG or PNG
- Peak and integral CSV files
- Project files

## Not supported yet

JEOL `.jdf`, MestReNova `.mnova`, Varian/Agilent, Magritek and NMRPipe files, and 2D spectra.
