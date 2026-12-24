# EEG-Alpha-Reactivity-Analysis
Computational neuroscience project investigating resting-state EEG alpha reactivity using Python, MNE, NumPy and signal processing techniques on publicly available PhysioNet EEG data.
### A Computational Neuroscience Research Project Using Python

**Author:** Kavya Priya Kalala  
**Academic background:** PharmD | MSc Neuropharmacology  
**Project status:** In progress

## Project overview

This independent computational neuroscience project investigates resting-state electroencephalographic (EEG) activity, with a particular focus on alpha-band oscillations during eyes-open and eyes-closed conditions.

The project integrates neurophysiological principles, Python programming, digital signal processing, statistical analysis and scientific data visualisation to develop a reproducible EEG analysis workflow.

## Research question

How does occipital alpha-band power differ between eyes-open and eyes-closed resting-state EEG recordings?

## Research hypothesis

Occipital alpha-band power is expected to be higher during eyes-closed resting conditions than during eyes-open conditions.

## Research objectives

- Develop a reproducible EEG data acquisition and preprocessing workflow.
- Investigate the temporal and spatial characteristics of resting-state EEG signals.
- Identify and manage potential EEG artefacts.
- Perform frequency-domain analysis using power spectral density estimation.
- Quantify alpha-band power across occipital electrodes.
- Compare alpha reactivity between experimental conditions.
- Extend the analysis across multiple participants.
- Generate scientifically interpretable figures and statistical results.

## Dataset

**EEG Motor Movement/Imagery Dataset – PhysioNet**

- Participants: 109
- EEG channels: 64
- Sampling frequency: 160 Hz
- Initial participant: S001
- Run 01: Eyes-open baseline
- Run 02: Eyes-closed baseline

Dataset: https://physionet.org/content/eegmmidb/1.0.0/

DOI: 10.13026/C28G6P

## Computational tools

| Tool | Application |
|---|---|
| Python | Computational analysis |
| MNE-Python | EEG processing and visualisation |
| NumPy | Numerical computations |
| Matplotlib | Scientific data visualisation |
| SciPy | Planned signal processing and statistical analysis |
| Google Colab | Interactive computational environment |
| GitHub | Version control and research documentation |

## Research methodology

1. EEG data acquisition and inspection
2. Channel identification and electrode localisation
3. Numerical data extraction and descriptive analysis
4. Signal filtering and referencing
5. Artefact identification and quality assessment
6. Frequency-domain analysis
7. Alpha-band power extraction
8. Eyes-open and eyes-closed comparisons
9. Multi-participant analysis
10. Statistical interpretation and scientific reporting

## Project progress

| Stage | Status |
|---|---|
| Day 1 – EEG introduction and data visualisation | Completed |
| Day 2 – Python fundamentals and descriptive statistics | In progress |
| Day 3 – EEG metadata and recording structure | Planned |
| Day 4 – Filtering and referencing | Planned |
| Day 5 – Artefact identification | Planned |
| Day 6 – Fourier transform and power spectral density | Planned |
| Day 7 – Frequency-band analysis | Planned |
| Day 8 – Alpha reactivity analysis | Planned |
| Day 9 – EEG topographic mapping | Planned |
| Day 10 – Multi-participant analysis | Planned |
| Day 11 – Statistical analysis | Planned |
| Day 12 – Scientific visualisation | Planned |
| Day 13 – Research workflow documentation | Planned |
| Day 14 – Scientific report | Planned |

## Completed analysis: Day 1

The initial analysis involved loading EDF recordings, inspecting EEG metadata, standardising channel names, assigning standard electrode coordinates, extracting voltage measurements and generating time-domain visualisations.

Both baseline recordings from Subject 001 contained 64 channels and 9,760 samples per channel, corresponding to 61 seconds of EEG data per condition.

Notebook: [Day 1 – EEG Introduction](Project_001_Day_01_EEG_Introduction.ipynb)

## Reproducibility

The analysis notebooks contain Python code, methodological explanations, numerical outputs and scientific visualisations.

The original EEG recordings can be obtained directly from PhysioNet. Raw EEG files are not redistributed in this repository.

## Scientific limitations

This project is currently in its exploratory stage. The initial analysis involves a single participant and has not yet incorporated complete preprocessing, artefact management or frequency-specific statistical comparisons.

The research hypothesis remains to be evaluated.

## References

1. PhysioNet. EEG Motor Movement/Imagery Dataset, version 1.0.0. https://doi.org/10.13026/C28G6P
2. Schalk G, McFarland DJ, Hinterberger T, Birbaumer N, Wolpaw JR. BCI2000: A general-purpose brain-computer interface (BCI) system. IEEE Transactions on Biomedical Engineering. 2004;51(6):1034–1043.
3. Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Frontiers in Neuroscience. 2013;7:267.

## Research interests

Computational neuroscience, neurophysiology, neural signal processing, neurogenomics and data-driven approaches to understanding neurological disorders.

This repository documents an independent research and computational skills development project.
