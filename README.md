# Sparse Sensor Selection for Optimized Source Space Classification

> Optimizing electrode placement for local field potential (LFP) recording in cortex using a sparse sensing approach (SEPIO) — validated in both biophysical simulation and a phantom sulcus model.

![Poster](docs/poster.png)

## Overview

Increasing the channel count of recording devices that interface the mammalian and human brain is laudable, but ultimately limited by cost and ethical constraints. **SEPIO (Sparse Electrode Placement for Optimal Input-Output)** is an open-source, device-agnostic pipeline that classifies a given set of LFP dipole sources in an anatomically accurate ROI and returns an optimized priority list of sensors.

This repository hosts the published outputs (poster, slides, paper) for this project. Source code is not included.

## Highlights

- Built a phantom head model with 11 diverse dipole sources and 2 Directional Scalable (DiSc) arrays to simulate LFP recording in the central sulcus.
- SEPIO pipeline: **PCA → LDA → L1-sparse classification**, returning a per-sensor coefficient that yields a priority order.
- **Full datasets achieve 90% classification accuracy with only 52 of 128 sensors** (a 59% reduction).
- Top-32 phantom sensors achieve **90% accuracy with 28 sensors (78% reduction)**; cross-applying the simulation top-32 to phantom data still hits 90% with 32 sensors.
- Two-dipole superposition task (55 classes): 80% accuracy with 40 sensors on phantom (69% reduction).

## Repository Contents

```
.
├── README.md                  # this file
├── docs/
│   ├── poster.png             # conference poster (banner image)
│   └── poster.pdf             # poster as PDF
├── paper/
│   └── Optimizing-electrode-placement.pdf
└── slides/
    └── Simulation_summer_2024.pptx
```

## Authors

- **Jace A. Willis**¹ — Department of Neurosurgery, UT Health Science Center, Houston
- **Ruoqian Zhu**² — Department of Mathematics, Rice University
- **Chris Wright**³ — Department of Bioengineering, Rice University
- **John P. Seymour**¹,⁴ — Departments of Neurosurgery & Electrical and Computer Engineering, UT Health / Rice University

## My Contributions

<!-- Edit this section to highlight what you specifically did on the project. -->

- _(e.g.)_ Implemented the L1-sparse sensor ranking step of the SEPIO pipeline.
- _(e.g.)_ Ran the multi-device simulation experiments comparing DiSc, sEEG, and ECoG arrays.
- _(e.g.)_ Generated the phantom subset classification analysis (Figure 7).

## Citation

If you reference this work, please cite:

> Willis, J. A., Zhu, R., Wright, C., & Seymour, J. P. *Sparse Sensor Selection for Optimized Source Space Classification.* UT Health Houston / Rice University.

## Acknowledgments

Many thanks to Dr. Mosher (UT Health Houston) for vital discussion. Financial support provided by the Texas Institute of Restorative Neurotechnologies at UTHealth. Research supported by the National Institute of Neurological Disorders and Stroke (NINDS) of the National Institutes of Health under award number **1RF1NS133972-01**.

## References

1. Næss, S., et al. (2021). Biophysically detailed forward modeling of the neural origin of EEG and MEG signals. *NeuroImage*, 225. https://doi.org/10.1016/j.neuroimage.2020.117467
2. Abrego, A. M., et al. (2023). Sensing local field potentials with a directional and scalable depth electrode array. *Journal of Neural Engineering*, 20(1). https://doi.org/10.1088/1741-2552/acb230
3. Brunton, B. W., Brunton, S. L., Proctor, J. L., & Kutz, J. N. (2016). Sparse sensor placement optimization for classification. *SIAM Journal on Applied Mathematics*, 76(5), 2099–2122. https://doi.org/10.1137/15M1036713

## License

The artifacts in this repository (poster, slides, paper) are © the authors and their respective institutions. Please contact the authors before reusing figures or text.
