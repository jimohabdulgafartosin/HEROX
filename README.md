# Introduction & Team Attribution

HEROX is a cross-platform geophysical interpretation software package built for geoscientists, environmental engineers, and academic researchers. It provides a unified environment for 1D, 2D, and 3D electrical resistivity modeling and inversion across both mobile devices and desktop workstations.

Developed at Herojat Geosciences and Techies Nigerian Enterprises by a multidisciplinary research and engineering team led by Abdulgafar Tosin Jimoh (Lead Developer & Principal Researcher), alongside Prof. Saminu Olatunji (Professor of Applied Geophysics, Department of Geophysics, University of Ilorin) and Dotial Jamiu Modibo.

**Availability & Source Code Notice:** HEROX is freely available to download and run. This repository serves as the official distribution, documentation, and user-support hub for compiled releases. The underlying source code is proprietary and maintained privately.

# Overview & Key Capabilities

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

**Iterative Gauss–Newton Optimization:** Reconstructs stable subsurface models via iterative, smoothness constrained least squares Gauss–Newton inversion, utilizing Cholesky based matrix solvers to compute model updates, re-evaluating the forward response after each update, and minimizing a Tikhonov regularized objective function quantified by logarithmic resistivity misfit and RMS error.

# Benchmark Validation & Comparison

To verify numerical inversion accuracy and subsurface structural fidelity,**HEROX** was benchmarked against industrial standard geophysical interpretation packages (**IPI2Win** for 1D VES, and **RES2DINV** for 2D ERT) using identical field survey datasets.


**1D Vertical Electrical Sounding (VES) Comparison**

**HEROX 1D VES Inversion Model**
**Industrial Standard Reference Model (IPI2Win)**
# VES 1: Sounding Curve Comparison

**A. HEROX 1D VES Inversion Model — Sounding Station VES 1 (Converged Error = 5.6%)**
<img width="1600" height="968" alt="Ves1 HeroX" src="https://github.com/user-attachments/assets/fa5e2348-c849-4e21-bb9a-d6b8a97fb684" />

**B. Industrial Standard Reference Model — IPI2Win Sounding Station VES 1 (RMS = 6.42%)**
<img width="771" height="642" alt="Ves1 ipi" src="https://github.com/user-attachments/assets/0814add1-9ae8-45c8-97f6-b91100f6270c" />

**Figure 1:** Comparison of 1D Vertical Electrical Sounding (VES) curve matching and inverted geoelectric layer parameters generated by **HEROX (top)** and **IPI2WIN (bottom)**, showing close agreement in true layer resistivities, thicknesses, and RMS misfit error.


# VES 2: Sounding Curve Comparison

**A. HEROX 1D VES Inversion Model — Sounding Station VES 2 (Converged Error = 2.7%)**
<img width="1600" height="968" alt="Ves3 HeroX" src="https://github.com/user-attachments/assets/1129d15f-2da2-4b7d-943c-8b0276a0a5b2" />

B. Industrial Standard Reference Model — IPI2Win Sounding Station VES 2 (RMS = 2.3%)
<img width="609" height="376" alt="Ves3ipi" src="https://github.com/user-attachments/assets/15bb18f8-30b2-49bf-be2f-0c3879643257" />

**Figure 2:** Comparison of 1D Vertical Electrical Sounding (VES) curve matching and inverted geoelectric layer parameters generated by **HEROX (top)** and **IPI2WIN (bottom)**, showing close agreement in true layer resistivities, thicknesses, and RMS misfit error.

# 2D Electrical Resistivity Tomography (ERT) Comparison


# Profile 1: 2D ERT Inversion Comparison

**A. HEROX 2D Inversion Section — Profile 1 (4 Iterations)**
<img width="1080" height="1055" alt="HeroxP1" src="https://github.com/user-attachments/assets/20409e58-b9c7-44e7-9120-5c33da78795f" />

**B. Industrial Standard Reference Section — RES2DINV Profile 1 (4 Iterations)**
<img width="1547" height="796" alt="Res2DP1" src="https://github.com/user-attachments/assets/ae103b14-095d-468b-8e75-a2020157f6df" />


**Figure 3:** Full-width comparison of 2D inverted resistivity sections for Profile 1 generated by **HEROX (top) and RES2DINV (bottom)**, demonstrating strong correlation in anomalous conductive and resistive zone geometry, lateral continuity, and depth resolution.


# Profile 2: 2D ERT Inversion Comparison

**A. HEROX 2D Inversion Section — Profile 2 (4 Iterations)**
<img width="900" height="879" alt="Heroxp2" src="https://github.com/user-attachments/assets/90d75deb-4106-4af2-85e5-551b5a1feb76" />

**B. Industrial Standard Reference Section — RES2DINV Profile 2 (4 Iterations)**
<img width="1546" height="813" alt="Res2dp2" src="https://github.com/user-attachments/assets/44606e40-d9bc-4899-a808-a0bce27e2554" />


**Figure 4:** Full-width comparison of 2D inverted resistivity sections for Profile 2 generated by **HEROX (top) and RES2DINV (bottom)**, confirming consistent subsurface boundary recovery and resistivity distribution across independent survey lines.

# Profile 3: 2D ERT Inversion Comparison

**A. HEROX 2D Inversion Section — Profile 3 (4 Iterations)**
<img width="900" height="879" alt="Heroxp3" src="https://github.com/user-attachments/assets/d283c740-cba3-443c-abc1-15a9bb283c03" />

**B. Industrial Standard Reference Section — RES2DINV Profile 3 (4 Iterations)**
<img width="1578" height="804" alt="Res2dp3" src="https://github.com/user-attachments/assets/2b798312-d41e-40f3-8f5b-a48a6ae8fe96" />

**Figure 2:** Full-width comparison of 2D inverted resistivity sections for Profile 3 generated by **HEROX (top) and RES2DINV (bottom)**, confirming consistent subsurface boundary recovery and resistivity distribution across independent survey lines.


# How to Cite

If you use HEROX in academic publications, theses, or technical reports, please cite the Zenodo software archive:
Jimoh, A. T., Olatunji, S., & Modibo, D. J. (2026). HEROX: 1D, 2D, and 3D Electrical Resistivity Geophysical Data Interpretation Software (Version 1.0.0) [Computer software]. Herojat Geosciences and Techies Nigerian Enterprises / Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

# Copyright & Support

Copyright: © 2026 Abdulgafar Tosin Jimoh — Herojat Geosciences and Techies Nigerian Enterprises. All rights reserved. Free to download and use; reverse engineering or unauthorized redistribution is prohibited.
• Bug Reports & Feature Requests: Please open a ticket in the Issues tab of this repository.
