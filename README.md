# Fardin Samadi Khoshe Mehr

I’m a biomedical engineering PhD student at the University of Southern California. I use MRI to study brain fluid dynamics, blood flow, and cognition in aging and Alzheimer’s disease.

[Research portfolio](https://fardinsamadikh.github.io/#research) · [Publications](https://fardinsamadikh.github.io/#publications) · [Industry résumé (PDF)](https://fardinsamadikh.github.io/assets/resume/Fardin_Samadi_Khoshe_Mehr_Industry_Resume.pdf)

## Glymphatic Imaging

- **[Perivascular-space morphometry](https://github.com/FardinSamadikh/pvs-morphometry).** My Python workflow measures the diameter of perivascular spaces (PVS) in MRI masks. It uses the 90th percentile of component volume within a region to select the largest spaces for diameter analysis. [Interactive 3D PVS viewer](https://fardinsamadikh.github.io/pvs-morphometry/walkthrough/acquired/viewer/)
- **[BOLD–CSF coupling](https://github.com/FardinSamadikh/bold-csf-coupling).** I study the timing and strength of coupling between the mean gray-matter BOLD signal and cerebrospinal fluid signals, an indirect marker of brain fluid dynamics.

## Metabolic and Functional Imaging

- **[qsm-regional-features](https://github.com/FardinSamadikh/qsm-regional-features).** This workflow starts with a five-echo gradient-echo MRI scan and supplied susceptibility maps. It fits R₂* from the magnitude images, generates cortical and deep gray matter masks, and writes a CSV with mean and median susceptibility, usable voxel counts, and coverage for each region. [Example deep gray matter table (CSV)](https://github.com/FardinSamadikh/qsm-regional-features/blob/main/walkthrough/scanner-network/regions/anatomical-regions.csv)
