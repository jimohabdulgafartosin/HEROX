# Introduction & Team Attribution

HEROX is a cross-platform geophysical data interpretation and electrical resistivity tomography (ERT) inversion software package capable of performing 1D, 2D, and 3D resistivity modeling and inversion on both desktop PCs and mobile devices.

Developed at Herojat Geosciences and Techies Nigerian Enterprises by a multidisciplinary research and engineering team led by Abdulgafar Tosin Jimoh (Lead Developer & Principal Researcher), alongside Prof. Saminu Olatunji (Professor of Applied Geophysics, Department of Geophysics, University of Ilorin) and Dotial Jamiu Modibo.

**Availability & Source Code Notice:** HEROX is freely available to download and run. This repository serves as the official distribution, documentation, and user-support hub for compiled releases. The underlying source code is proprietary and maintained privately.

# Overview & Key Capabilities

HEROX is a cross-platform geophysical interpretation software package built for geophysicists, hydrogeologists, environmental engineers, and academic researchers. It provides a unified environment for 1D, 2D, and 3D electrical resistivity modeling and inversion across both mobile devices and desktop workstations.

**The Problem and Innovation**

Conventional geophysical resistivity packages are restricted to desktop workstations and rely on complex legacy interfaces. This forces survey teams to leave remote field sites before they can verify subsurface models or detect noisy data.

HEROX eliminates this field-to-office bottleneck by delivering full 1D, 2D, and 3D numerical resistivity inversion natively on mobile devices alongside desktop PCs. It pairs an intuitive, easy-to-operate interactive interface with rigorous geophysical modeling for fast, reliable subsurface interpretation.

**Key Capabilities**

**Cross-Platform Field & Office Execution:** Perform real-time data quality control and on-site inversion on Android smartphones and tablets during acquisition, or process high-resolution surveys on Windows workstations.

**Unified Multi-Dimensional Engine:** Integrates 1D vertical electrical sounding (VES), 2D profile inversion, and 3D volumetric resistivity modeling within a single application.

**Intuitive Interactive Workflow:** Replaces rigid configuration menus with a clean, easy-to-operate interface, automated layer boundary detection, and interactive subsurface visualization.

**Broad Array & Format Compatibility:** Supports standard electrode configurations (Wenner, Schlumberger, Dipole–Dipole, Pole–Dipole, Pole–Pole) and imports/exports standard apparent resistivity survey data formats.

# Downloads

Download the latest compiled installers from the Releases page on the right-hand sidebar, or from the permanent Zenodo Archive:

**Windows Desktop (.exe):** Download HEROX-Setup.exe from the latest release assets.

**Android Mobile (.apk):** Download HEROX.apk from the latest release assets.

# Installation & Quick Start

**Windows Desktop (.exe)**

1. Download HEROX-Setup.exe from the latest Release.
2. Double-click the installer and follow the setup wizard. (If Windows SmartScreen      appears, click More info > Run anyway).
3. Launch HEROX from your Desktop or Start Menu.

**Android Mobile (.apk)**

1. Download HEROX.apk onto your Android smartphone or tablet.
2. Open the downloaded .apk file and allow installation from unknown sources if         prompted.
3. Tap Install and open HEROX.


# Methodology and Numerical Framework

HEROX combines analytical layered earth modeling with deterministic numerical inversion across one dimensional vertical electrical sounding (VES) and two and three dimensional electrical resistivity tomography (ERT) survey configurations. (Full mathematical derivations and parameter definitions are provided in the accompanying Technical Documentation PDF in the Releases and Zenodo archive).

**1. One Dimensional VES Engine**

**Data Reduction and Conditioning:** Converts Full and Half Schlumberger field         resistance measurements into apparent resistivity using exact analytical geometric   factors, applying clutch point averaging across overlapping potential electrode      expansions and three point moving average log slope filtering for initial layer      boundary detection.

**Forward Modeling and Inversion:** Computes synthetic sounding curves via recursive   Pekeris layered earth transforms coupled with linear digital filtering, optimizing   layer resistivities and thicknesses by minimizing mean squared logarithmic misfit    (RMS %).

**2. Two and Three Dimensional Profile and Volumetric ERT Engine**

**Survey Geometry and Discretization:** Supports Wenner, Dipole Dipole, Wenner         Schlumberger, Pole Pole, and Pole Dipole configurations with automated pseudodepth   mapping and logarithmic spatial resistivity interpolation.

**Forward Solver and Sensitivity Analysis:** Evaluates predicted subsurface responses using a 2.5D finite volume numerical forward solver (extended to 3D for volumetric   grids) alongside adjoint sensitivity calculations to assemble the Jacobian matrix.

**Regularized Optimization:** Reconstructs stable subsurface models via iterative,     smoothness constrained least squares inversion, utilizing Cholesky based matrix      solvers to minimize a Tikhonov regularized objective function evaluated by           logarithmic RMS error.

# Benchmark Validation & Comparison

To verify numerical inversion accuracy and subsurface structural fidelity,**HEROX** was benchmarked against industrial standard geophysical interpretation packages (**IPI2Win** and **WinResist** for 1D VES, and **RES2DINV** for 2D ERT) using identical field survey datasets.


**1D Vertical Electrical Sounding (VES) Comparison**

**HEROX 1D VES Inversion Model**
**Industrial Standard Reference Model (IPI2Win / WinResist)**


**Figure 1:** Comparison of 1D Vertical Electrical Sounding (VES) curve matching and inverted geoelectric layer parameters generated by HEROX (top) and industrial standard VES software (bottom), showing close agreement in true layer resistivities, thicknesses, and RMS misfit error.

# 2D Electrical Resistivity Tomography (ERT) Comparison


**Profile 1: 2D ERT Inversion Comparison**


<img width="2560" height="2501" alt="cc175464-ff30-49f3-b581-4dce02ac4d8b" src="https://github.com/user-attachments/assets/4f31142e-a2c8-406c-a19e-b8e5c172dbf5" />

<img width="1556" height="803" alt="e3a5f99a-65a7-4339-bbf4-6e0ec763828c" src="https://github.com/user-attachments/assets/c1aba094-9f1e-4aca-b369-cdaa11794de1" />

**Figure 4:** Full-width comparison of 2D inverted resistivity sections for Profile 1 generated by HEROX (top) and RES2DINV (bottom), demonstrating strong correlation in anomalous conductive and resistive zone geometry, lateral continuity, and depth resolution.


# Profile 5: 2D ERT Inversion Comparison

<img width="2560" height="2403" alt="a7970f48-1718-4fef-b2db-d006584e5f4e" src="https://github.com/user-attachments/assets/7c5618a4-7d35-4fd3-9afc-75a22d9431ca" />


<img width="1280" height="630" alt="f0a5e77f-6d91-468d-8abc-2c646bd3f9c8" src="https://github.com/user-attachments/assets/2728d90b-f7a3-481a-9d4d-6b623aa15d1b" />


**Figure 2:** Full-width comparison of 2D inverted resistivity sections for Profile 2 generated by HEROX (top) and RES2DINV (bottom), confirming consistent subsurface boundary recovery and resistivity distribution across independent survey lines.

# How to Cite

If you use HEROX in academic publications, theses, or technical reports, please cite the Zenodo software archive:
Jimoh, A. T., Olatunji, S., & Modibo, D. J. (2026). HEROX: 1D, 2D, and 3D Electrical Resistivity Geophysical Data Interpretation Software (Version 1.0.0) [Computer software]. Herojat Geosciences and Techies Nigerian Enterprises / Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

# Copyright & Support

Copyright: © 2026 Abdulgafar Tosin Jimoh — Herojat Geosciences and Techies Nigerian Enterprises. All rights reserved. Free to download and use; reverse engineering or unauthorized redistribution is prohibited.
• Bug Reports & Feature Requests: Please open a ticket in the Issues tab of this repository.
