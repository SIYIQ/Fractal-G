<div align="center">

# Fractal-G

### Topology-Aware Heterogeneous Graphs for Medical Image Segmentation

[![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-1f6feb?style=flat-square)](https://neurips.cc/virtual/2026/poster/151924)
[![OpenReview](https://img.shields.io/badge/OpenReview-Page-8e44ad?style=flat-square)](https://openreview.net/forum?id=WrIli56RIP)
[![Homepage](https://img.shields.io/badge/Homepage-siyiq.github.io-555555?style=flat-square)](https://siyiq.github.io/)

**Bai Sun**, **Zixuan Tang**

Sun Yat-sen University

</div>

<p align="center">
  <img src="assets/overview.png" width="95%">
</p>

## Abstract

Medical image segmentation requires the precise alignment of macroscopic semantics and microscopic geometry, yet existing representation paradigms struggle to balance massive low-frequency semantic context with ultra-sparse, high-frequency boundary details. To address this fundamental information asymmetry, we introduce **Fractal-G**, a plug-and-play multi-scale fusion module that presents a continuous **Grid-Graph-Grid** feature reconstruction paradigm.

- **Uncertainty-Aware Fission Router** dynamically translates regular image grids into a non-uniform heterogeneous graph, allocating dense microscopic nodes to complex boundaries while retaining sparse macroscopic nodes in homogeneous background regions.
- **Area-Aware Continuous Neighborhood Graph** explicitly incorporates physical node sizes into topological message passing, ensuring unbiased feature aggregation across varying physical scales.
- **Topology-Aware Implicit Renderer** projects the unstructured graph back into dense, artifact-free continuous feature fields.

Extensive experiments on diverse medical image segmentation tasks (including skin lesions and polyps) show that Fractal-G integrates easily with mainstream backbones, consistently achieving state-of-the-art geometric fidelity and cross-resolution robustness with only a **12% GFLOPs increase** (U-Net based).

## Status

The code release is in preparation — it will be uploaded here soon.

## Citation

```bibtex
@inproceedings{sun2026fractalg,
  title     = {Fractal-G: Topology-Aware Heterogeneous Graphs for Medical Image Segmentation},
  author    = {Sun, Bai and Tang, Zixuan},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2026}
}
```

## Contact

- **Bai Sun** — [Homepage](https://siyiq.github.io/) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=LPbZ54wAAAAJ) · baisun89@outlook.com
