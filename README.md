# SARVim
<div align="center">

# SARVim

### Pretraining Linear-Time Foundation Models on Information-Thin SAR Images

[![arXiv](https://img.shields.io/badge/arXiv-2611.xxxxx-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.xxxxx)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Code: Coming Soon](https://img.shields.io/badge/Code-Coming%20Soon-blue)](#-release-plan)
[![Models: Coming Soon](https://img.shields.io/badge/Models-Coming%20Soon-blue)](#-release-plan)

<br>

**Ke Wang<sup>1\*</sup>, Jiale Liu<sup>2\*</sup>, Lei Chen<sup>1</sup>, Nanzhe Wang<sup>3</sup>, Xiaofeng Ai<sup>1</sup>, Feng Zhao<sup>1</sup>, Xiaoyi Pan<sup>1✉</sup>**

<sup>1</sup>National University of Defense Technology &nbsp;&nbsp;&nbsp; <sup>2</sup>The University of Edinburgh &nbsp;&nbsp;&nbsp; <sup>3</sup>Heriot-Watt University

<sup>\*</sup>Equal contribution &nbsp;&nbsp;&nbsp; <sup>✉</sup>Corresponding author

<br>

<img src="assets/overview.png" alt="Overview of SARVim" width="100%">

</div>

## 📖 TL;DR

Most SAR foundation models follow the optical recipe: Transformers initialized from ImageNet, masked image modeling, and designs that suppress speckle as interference. We instead ask *where the task information of a SAR image lies*. Scenes with homogeneous clutter and sparse targets are **information-thin**: clutter reduces to a few local statistics that a recurrence can update, speckle carries no information shared across regions, and task evidence concentrates on sparse scattering structures. A fixed-size recurrent state can therefore suffice, if pretraining teaches it what to keep.

**SARVim** is a linear-time SAR foundation model built on this observation: a bidirectional **Mamba-3** encoder pretrained **from scratch** on **MillionSAR** with **physics-aware masked pretraining**, saliency-guided masking, physics-aware reconstruction targets, and a scatter-aware spatial gate in every block. Without ImageNet initialization or softmax attention, SARVim-B leads Base-scale foundation models on seven of eight detection, classification, and segmentation benchmarks, and its per-token cost stays nearly constant from 640 to 2048 pixels.

<div align="center">
<img src="assets/information_thin.png" alt="SAR images are information-thin" width="70%">
<p><em>SAR images are information-thin. Clutter is summarized by local statistics, speckle carries no shared information, and task evidence concentrates on scattering structures.</em></p>
</div>

## 📰 News

- **[2026-11-30]** 📝 Paper submitted to arXiv.
- **[2026-11-30]** 🚧 Code, pretrained models, and MillionSAR are being cleaned up and will be released here. Stay tuned!

## ✨ Highlights

- 🔍 **Information-thin SAR.** We characterize SAR scenes with homogeneous clutter and sparse targets as information-thin through an information-theoretic analysis, and support it with the pixel statistics of 1.07M SAR images, the target areas of four detection benchmarks, and the detection errors on SSDD. The analysis yields the principles for pretraining linear-time encoders: where to mask, what to reconstruct, and which tokens to emphasize.
- 🌍 **MillionSAR.** A pretraining corpus of **1.07M SAR images** pooled from **29 public datasets**, spanning five frequency bands with resolutions from 0.1 to 60 m. Its scale lets us pretrain **from scratch** and forgo ImageNet initialization altogether.
- 🧠 **Physics-aware masked pretraining.** *Saliency-guided masking* masks scatter-salient tokens more often, so the model must infer them from their visible surroundings. *Physics-aware targets* replace speckled pixels with gain-invariant gradients, speckle texture, and saliency. A *scatter-aware spatial gate* amplifies scattering tokens in every block.
- ⚡ **Linear time without the accuracy trade-off.** A bidirectional Mamba-3 encoder whose per-token cost stays within 0.99–1.03× of its 640-pixel value up to 2048 pixels, where width-matched ViTs reach 6.8×. SARVim-B also outperforms a ViT-B with the same pretraining on all three tasks.

## 🧩 Method

SARVim has two parts (see the overview at the top). **Saliency-guided masking** combines per-token statistics into a scatter saliency and masks salient tokens more often. **A bidirectional Mamba-3 autoencoder** whose encoder reads the visible tokens, sorted by keep score, with the scatter-aware spatial gate, and whose lightweight decoder reconstructs physics-aware targets for the masked tokens. The pretrained encoder transfers to detection, classification, and segmentation.

## 📊 Results

SARVim-B is the best among Base-scale foundation models on every benchmark below except SAR-ACD. Numbers follow the paper.

| Task | Benchmark | Protocol | Metric | SARVim-B |
|:---|:---|:---|:---|:---:|
| Object detection | SSDD | fine-tune | mAP / AP<sub>50</sub> | **74.2 / 98.5** |
| | SARDet-100K | fine-tune | mAP | **64.2** |
| Oriented detection | RSAR | fine-tune | mAP | **44.7** |
| | SIVED | fine-tune | mAP | **68.7** |
| Classification | MSTAR | linear probe, 5-shot | Top-1 | **96.9** |
| | SAR-ACD | linear probe, 30% train | Top-1 | **83.2** |
| Semantic segmentation | AIR-PolSAR-Seg-2.0 | fine-tune | mIoU | **93.4** |
| | WHU-OPT-SAR | fine-tune | mIoU | **47.7** |

**Efficiency.** The per-token cost of SARVim stays within 0.99–1.03× of its 640-pixel value up to 2048 pixels for both SARVim-B and SARVim-L. On the same stride-8 token grid, width-matched ViTs reach 6.8× and 5.8× at 2048 pixels, and the HiViT and iTPN-B backbones of SARATR-X and SARATR-X-v2 reach 3.8× and 4.4× at 1280 pixels before running out of memory. SARVim overtakes the matched ViTs between 768 and 896 pixels and is 4.0–4.9× faster at 2048 pixels.

## 🗓️ Release Plan

- [ ] Paper on arXiv, submitted on 2026-11-30
- [ ] Pretrained weights of SARVim-B and SARVim-L
- [ ] Pretraining code: saliency-guided masking, physics-aware targets, Mamba-3 autoencoder
- [ ] Downstream code: RTMDet for detection, UPerNet for segmentation, linear probing and few-shot classification
- [ ] MillionSAR: dataset list, preparation scripts, and pretraining corpus statistics

## 📝 Citation

If you find SARVim useful in your research, please cite our paper.

```bibtex
@article{wang2026sarvim,
  title   = {Pretraining Linear-Time Foundation Models on Information-Thin SAR Images},
  author  = {Wang, Ke and Liu, Jiale and Chen, Lei and Wang, Nanzhe and Ai, Xiaofeng and Zhao, Feng and Pan, Xiaoyi},
  journal = {arXiv preprint arXiv:2611.xxxxx},
  year    = {2026}
}
```

## 🙏 Acknowledgements

Our codebase builds on [Mamba](https://github.com/state-spaces/mamba), [MAE](https://github.com/facebookresearch/mae), [MMDetection](https://github.com/open-mmlab/mmdetection), [MMSegmentation](https://github.com/open-mmlab/mmsegmentation), and [MMEngine](https://github.com/open-mmlab/mmengine). MillionSAR pools 29 public SAR datasets; we thank the authors of all of them, as well as the authors of the open-source baselines we compare against.

## 📬 Contact

Ke Wang, wk_wkk0310@163.com. For questions and bugs, please open an issue.

## ⭐️ Star

If SARVim helps your research, please consider starring this repo. Thanks!

## 📄 License

This project is licensed under the [MIT License](LICENSE).
