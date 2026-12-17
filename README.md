<p align="center">
  <a href="http://zju3dv.github.io/NeuralCut">
    <img src="assets/readme/neuralcut-logo.png" alt="NeuralCut" width="360">
  </a>
</p>

<h3 align="center">Data-Free Learning of Neural Reduced-Order Cut Simulation</h3>

<p align="center"><b>ICLR 2027</b></p>

<p align="center">
  <a href="https://openreview.net/profile?id=~Yuanhang_Lei1">Yuanhang Lei</a><sup>*</sup>,
  <a href="https://openreview.net/profile?id=~Zixuan_Wang70">Zixuan Wang</a><sup>*</sup>,
  <a href="https://openreview.net/profile?id=~BaoFei_Liu1">BaoFei Liu</a><sup>*</sup>,
  <a href="https://openreview.net/profile?id=~Minghao_Feng1">Minghao Feng</a>,
  <a href="https://openreview.net/profile?id=~Caoliwen_Wang1">Caoliwen Wang</a>,<br>
  <a href="https://openreview.net/profile?id=~Peter_Yichen_Chen1">Peter Yichen Chen</a>,
  <a href="https://openreview.net/profile?id=~Siyuan_Huang2">Siyuan Huang</a>,
  <a href="https://openreview.net/profile?id=~Ruizhen_Hu1">Ruizhen Hu</a>,
  <a href="https://openreview.net/profile?id=~Hujun_Bao1">Hujun Bao</a>,
  <a href="https://openreview.net/profile?id=~Zhaopeng_Cui1">Zhaopeng Cui</a><sup>†</sup><br>
  <sub>* Equal contribution &nbsp; · &nbsp; † Corresponding author</sub>
</p>

<p align="center">
  <a href="http://zju3dv.github.io/NeuralCut"><img src="https://img.shields.io/badge/Project_Page-NeuralCut-2563EB?style=flat-square" alt="Project page"></a>
  <a href="https://openreview.net/forum?id=45wFFQOeSK"><img src="https://img.shields.io/badge/OpenReview-ICLR_2027-8C5A2B?style=flat-square" alt="OpenReview"></a>
  <a href="https://github.com/huahuo359/open_access_assets/blob/main/NeuralCut/videos/video_fruit_cut2.mp4"><img src="https://img.shields.io/badge/Video-35s_Demo-7355D8?style=flat-square" alt="Watch the 35-second demo"></a>
</p>

<p align="center">
  <a href="https://github.com/huahuo359/open_access_assets/blob/main/NeuralCut/videos/video_fruit_cut2.mp4">
    <img src="assets/readme/preview.gif" width="960" alt="A blade slices several pieces of fruit in midair. Click to watch the full 35-second simulation.">
  </a>
  <br>
  <a href="https://github.com/huahuo359/open_access_assets/blob/main/NeuralCut/videos/video_fruit_cut2.mp4"><b>▶ Watch the full demo</b></a>
</p>

## 📰 News

- NeuralCut has been accepted to **ICLR 2027**! 🎉

## ✨ Overview

**NeuralCut** extends the self-supervised neural skinning approach of [PhysSkin](https://github.com/zju3dv/PhysSkin) to real-time cutting of deformable 3D objects. By conditioning skinning weights on the geometry of each cut, NeuralCut lets nearby points on opposite sides of the cut move independently. Like PhysSkin, it learns from physical principles without requiring full-space simulation trajectories.

The teaser shows how different cuts change the motion of the same object (left), how the method works with 3D Gaussian splats (center), and how robots interact with deformable objects (right).

<p align="center">
  <a href="https://github.com/huahuo359/open_access_assets/blob/main/NeuralCut/videos/teaser_overview.mp4">
    <img src="assets/readme/teaser.gif" width="960" alt="Three panels show varying cut configurations, 3D Gaussian splat simulations, and robot interactions.">
  </a>
</p>

## ⚙️ Method

A partial cut lets the two sides move apart while the material stays connected around the cut boundary. NeuralCut captures both behaviors in a compact deformation model.

<p align="center">
  <a href="assets/readme/pipeline.png">
    <img src="assets/readme/pipeline.png" width="960" alt="NeuralCut pipeline from 3D coordinates and cut geometry through a lifted neural field to skinning modes, physics-informed training, and reduced-order simulation.">
  </a>
</p>

1. **Encode the cut.** NeuralCut adds a fourth coordinate to each 3D point. It distinguishes opposite sides of the cut and smoothly vanishes at the cut boundary.
2. **Learn the skinning weights.** A neural field maps these lifted coordinates to skinning weights. Training minimizes elastic energy, encourages distinct weights across the cut, and promotes orthogonality between skinning modes. Sampling more densely near the cut helps capture local deformation.
3. **Simulate in reduced coordinates.** At each time step, an implicit solver updates a small set of affine transformations. The learned weights blend these transformations to deform the full object.

## 📖 Citation

```bibtex
@inproceedings{lei2027neuralcut,
  title     = {{NeuralCut}: Data-Free Learning of Neural Reduced-Order Cut Simulation},
  author    = {Lei, Yuanhang and Wang, Zixuan and Liu, BaoFei and Feng, Minghao and
               Wang, Caoliwen and Chen, Peter Yichen and Huang, Siyuan and
               Hu, Ruizhen and Bao, Hujun and Cui, Zhaopeng},
  booktitle = {International Conference on Learning Representations},
  year      = {2027},
  url       = {https://openreview.net/forum?id=45wFFQOeSK}
}
```
