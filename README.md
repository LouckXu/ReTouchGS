<p align="center">
  <img src="assets/banner.svg" width="100%" alt="ReTouchGS — ultralight aesthetic color enhancement and transfer for 3D Gaussian Splatting">
</p>

<h2 align="center">Ultralight Render-free Aesthetic Color Enhancement<br>and Transfer for 3D Gaussian Splatting</h2>

<p align="center">
  Chuanzhi Xu<sup>1,*,†</sup> · Boyu Wei<sup>1,*</sup> · Chengkun Yue<sup>2</sup> · Xuanhua Yin<sup>1</sup><br>
  Yiyang Li<sup>1</sup> · Haodong Chen<sup>1</sup> · Qiang Qu<sup>1</sup> · Weidong Cai<sup>1</sup>
</p>
<p align="center">
  <sup>1</sup>The University of Sydney &nbsp;&nbsp; <sup>2</sup>Indiana University<br>
  <sub>* Equal contribution &nbsp; † Corresponding author</sub>
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2611.23054"><img src="https://img.shields.io/badge/arXiv-2611.23054-A62F63?style=flat-square" alt="arXiv paper"></a>
  <a href="https://arxiv.org/pdf/2611.23054"><img src="https://img.shields.io/badge/Read-Paper-52799A?style=flat-square" alt="Read the paper PDF"></a>
  <a href="#release"><img src="https://img.shields.io/badge/Code-Release%20upon%20review-A62F63?style=flat-square" alt="Code: Release upon review"></a>
</p>
<p align="center">
  <a href="#overview">Overview</a> · <a href="#how-it-works">Method</a> · <a href="#results">Results</a> · <a href="#citation">Citation</a>
</p>

<p align="center">
  <img src="assets/teaser.jpg" width="100%" alt="ReTouchGS enhances Flowers and Room without a reference, and transfers colors from an edited reference to Bonsai and Kitchen.">
</p>
<p align="center"><sub>Automatic aesthetic enhancement and reference-guided color transfer, delivered as reusable 3DGS assets.</sub></p>

## Overview

**ReTouchGS brings photographic retouching to pretrained 3D Gaussian Splatting assets.** It learns aesthetic color adjustments from expert-retouching supervision and embeds a scene-wide color mapping into the Gaussian representation, producing consistent colors and tones across viewpoints.

| Aesthetic color enhancement | Reference-guided color transfer |
| :--- | :--- |
| Automatically predicts a scene-level RGB LUT from a 3DGS asset and its associated camera parameters. | Fits a scene-level RGB LUT from one edited view of the same scene and its corresponding original render. |
| **Reference-free and render-free inference.** | **One edited reference, a shared render-free color update.** |

Both tasks preserve geometry and opacity and output a **standard 3DGS asset**. The full enhancement pipeline uses **180.2K network parameters**, including a shared **44.7K-parameter** blend-aware color refinement network.

## How it works

<p align="center">
  <img src="assets/method.png" width="100%" alt="Aesthetic enhancement predicts a scene-level RGB LUT; reference-guided transfer fits a LUT. An analytic color update and blend-aware color refinement produce the edited 3DGS asset.">
</p>

1. **Choose the scene's color mapping.** The aesthetic enhancement network predicts a LUT, or a reference pair specifies the LUT for color transfer.
2. **Apply an analytic color update.** The mapping is embedded into the Gaussian color parameters.
3. **Refine for Gaussian blending.** The blend-aware color refinement network corrects discrepancies between transformed Gaussian colors and the colors formed after blending.

The shared color update stage operates directly on the asset. Reference-guided transfer first renders the original reference view to fit its LUT.

## Results

**ReTouch3D** evaluates both tasks on **37 test scenes**, with **16 off-trajectory viewpoints per scene**. Scene-consistent retouching targets support direct measurement of color and image fidelity.

| Task | ΔE₇₆ ↓ | PSNR ↑ | SSIM ↑ | LPIPS ↓ |
| :--- | ---: | ---: | ---: | ---: |
| Aesthetic color enhancement | **5.50** | **28.08** | 0.9213 | **0.0561** |
| Reference-guided color transfer | **4.03** | **29.49** | 0.9221 | **0.0529** |

Averages over all 37 test scenes. ReTouchGS achieves the best color error, PSNR, and LPIPS among the compared methods on both tasks. These metrics measure fidelity to the scene-consistent targets. See Table 1 in the [paper](https://arxiv.org/pdf/2611.23054) for the full comparison.

### Aesthetic color enhancement

<p align="center"><img src="assets/enhancement.jpg" width="100%" alt="Off-trajectory views comparing ReTouchGS aesthetic color enhancement with the input, target, and baseline methods."></p>

### Reference-guided color transfer

<p align="center"><img src="assets/transfer.jpg" width="100%" alt="Color transfer comparisons at off-trajectory viewpoints using one edited reference. Pink boxes highlight color artifacts."></p>

## Release

**Code release upon review.**

## Citation

```bibtex
@article{xu2026retouchgs,
  title   = {ReTouchGS: Ultralight Render-free Aesthetic Color Enhancement and Transfer for 3D Gaussian Splatting},
  author  = {Xu, Chuanzhi and Wei, Boyu and Yue, Chengkun and Yin, Xuanhua and Li, Yiyang and Chen, Haodong and Qu, Qiang and Cai, Weidong},
  journal = {arXiv preprint arXiv:2611.23054},
  year    = {2026},
  url     = {https://arxiv.org/abs/2611.23054}
}
```

<p align="center">Questions about the project? <a href="mailto:chuanzhi.xu@sydney.edu.au">Contact Chuanzhi Xu</a>.</p>
