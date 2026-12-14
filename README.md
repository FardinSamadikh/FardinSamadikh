# Fardin Samadi Khoshe Mehr

I’m a biomedical engineering PhD student at the University of Southern California. I use MRI to study brain fluid dynamics, blood flow, and cognition in aging and Alzheimer’s disease.

[Research portfolio](https://fardinsamadikh.github.io/#research) · [Publications](https://fardinsamadikh.github.io/#publications) · [Industry résumé (PDF)](https://fardinsamadikh.github.io/assets/resume/Fardin_Samadi_Khoshe_Mehr_Industry_Resume.pdf)

## Glymphatic Imaging

- **Perivascular-space morphometry.** My Python workflow measures the diameter of perivascular spaces (PVS) in MRI masks. It uses the 90th percentile of component volume within a region to select the largest spaces for diameter analysis. [Code](https://github.com/FardinSamadikh/pvs-morphometry) · [Interactive 3D PVS viewer](https://fardinsamadikh.github.io/pvs-morphometry/walkthrough/acquired/viewer/)
- **BOLD–CSF coupling.** I study the timing and strength of coupling between the mean gray-matter BOLD signal and cerebrospinal fluid signals, an indirect marker of brain fluid dynamics. [Code and worked example](https://github.com/FardinSamadikh/bold-csf-coupling)

## Metabolic and Functional Imaging

- **Tissue susceptibility.** My quantitative susceptibility mapping (QSM) workflow extracts regional MRI features and includes examples of separating paramagnetic and diamagnetic contributions. [QSM code and regional features](https://github.com/FardinSamadikh/qsm-regional-features)

<details>
<summary>ASL perfusion and resting-state connectivity · No public code yet</summary>

I used arterial spin labeling to estimate cerebral blood flow in mild cognitive impairment. In a separate study, our team examined resting-state functional connectivity in normal aging, mild cognitive impairment, and Alzheimer’s disease. [ASL perfusion paper](https://doi.org/10.18502/fbt.v6i3.1694) · [Functional connectivity paper](https://doi.org/10.1002/jmri.28469)

</details>

## Deep Learning in MRI

- **Susceptibility source separation.** This worked example applies the published χ-sepnet-R2* model to acquired multi-echo gradient-echo MRI and shows the resulting susceptibility maps. [Inference code](https://github.com/FardinSamadikh/qsm-regional-features/blob/main/walkthrough/scanner-network/run.py) · [Walkthrough and images](https://github.com/FardinSamadikh/qsm-regional-features/blob/main/walkthrough/scanner-network/README.md)

<details>
<summary>PVS segmentation and MRI-to-PET synthesis · No public code yet</summary>

At USC, I develop unsupervised and model-based methods to segment perivascular spaces. In earlier work, I paired FreeSurfer and FSL preprocessing with 3D convolutional networks and generative adversarial networks in PyTorch to synthesize PET images from multi-site MRI. [Research experience (PDF)](https://fardinsamadikh.github.io/assets/resume/Fardin_Samadi_Khoshe_Mehr_Industry_Resume.pdf)

</details>
