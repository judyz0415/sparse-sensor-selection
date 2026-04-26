# Sparse Sensor Selection for Optimized Source Space Classification

> Optimizing electrode placement for local field potential (LFP) recording in cortex using a sparse sensing approach (SEPIO) — validated in both biophysical simulation and a phantom sulcus model.

![Poster](docs/interfacerice_poster.png)

## Overview

Increasing the channel count of recording devices that interface the mammalian and human brain is laudable, but ultimately limited by cost and ethical constraints. **SEPIO (Sparse Electrode Placement for Optimal Input-Output)** is an open-source, device-agnostic pipeline that classifies a given set of LFP dipole sources in an anatomically accurate ROI and returns an optimized priority list of sensors.

This repository hosts the published outputs (poster, slides, paper) for this project. Source code is not included.

## Highlights

- Built a phantom head model with 11 diverse dipole sources and 2 Directional Scalable (DiSc) arrays to simulate LFP recording in the central sulcus.
- SEPIO pipeline: **PCA → LDA → L1-sparse classification**, returning a per-sensor coefficient that yields a priority order.
- **Full datasets achieve 90% classification accuracy with only 52 of 128 sensors** (a 59% reduction).
- Top-32 phantom sensors achieve **90% accuracy with 28 sensors (78% reduction)**; cross-applying the simulation top-32 to phantom data still hits 90% with 32 sensors.
- Two-dipole superposition task (55 classes): 80% accuracy with 40 sensors on phantom (69% reduction).

## License

The artifacts in this repository (poster, slides, paper) are © the authors and their respective institutions. Please contact the authors before reusing figures or text.
