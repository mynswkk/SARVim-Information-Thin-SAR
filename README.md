
<div align="center">

### Pretraining Linear-Time Foundation Models on Information-Thin SAR Images

[![arXiv](https://img.shields.io/badge/arXiv-2611.40319-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.40319)
[![Models: Coming Soon](https://img.shields.io/badge/Models-Coming%20Soon-blue)](#-release-plan)

<br>

**Ke Wang<sup>1\*</sup>, Jiale Liu<sup>2\*</sup>, Lei Chen<sup>1</sup>, Nanzhe Wang<sup>3</sup>, Xiaofeng Ai<sup>1</sup>, Feng Zhao<sup>1</sup>, Xiaoyi Pan<sup>1✉</sup>**

<sup>1</sup>National University of Defense Technology &nbsp;&nbsp;&nbsp; <sup>2</sup>The University of Edinburgh &nbsp;&nbsp;&nbsp; <sup>3</sup>Heriot-Watt University

<sup>\*</sup>Equal contribution &nbsp;&nbsp;&nbsp; <sup>✉</sup>Corresponding author

<br>


</div>


## 📰 News

- **[2026-11-30]** 📝 Paper submitted to arXiv.
- **[2026-11-30]** 🚧 Code, pretrained models, and MillionSAR are being cleaned up and will be released here. Stay tuned!

## ✨ Highlights

- 🔍 **Information-thin SAR.** We characterize SAR scenes with homogeneous clutter and sparse targets as information-thin through an information-theoretic analysis, and support it with the pixel statistics of 1.07M SAR images, the target areas of four detection benchmarks, and the detection errors on SSDD. The analysis yields the principles for pretraining linear-time encoders: where to mask, what to reconstruct, and which tokens to emphasize.
- 🌍 **MillionSAR.** A pretraining corpus of **1.07M SAR images** pooled from **29 public datasets**, spanning five frequency bands with resolutions from 0.1 to 60 m. Its scale lets us pretrain **from scratch** and forgo ImageNet initialization altogether.
- 🧠 **Physics-aware masked pretraining.** *Saliency-guided masking* masks scatter-salient tokens more often, so the model must infer them from their visible surroundings. *Physics-aware targets* replace speckled pixels with gain-invariant gradients, speckle texture, and saliency. A *scatter-aware spatial gate* amplifies scattering tokens in every block.


## 📝 Citation

If you find SARVim useful in your research, please cite our paper.

```bibtex
@article{wang2026sarvim,
  title   = {Pretraining Linear-Time Foundation Models on Information-Thin SAR Images},
  author  = {Wang, Ke and Liu, Jiale and Chen, Lei and Wang, Nanzhe and Ai, Xiaofeng and Zhao, Feng and Pan, Xiaoyi},
  journal = {arXiv preprint arXiv:2611.40319},
  year    = {2026}
}
```
## 🙏 Acknowledgements

Our codebase builds on [Mamba](https://github.com/state-spaces/mamba), [MAE](https://github.com/facebookresearch/mae), [MMDetection](https://github.com/open-mmlab/mmdetection), [MMSegmentation](https://github.com/open-mmlab/mmsegmentation), and [MMEngine](https://github.com/open-mmlab/mmengine). We thank the authors of [SARATR-X](https://github.com/waterdisappear/SARATR-X) and [SARMAE](https://github.com/MiliLab/SARMAE) for their open-source code and models, the authors of the other baselines we compare against, and the authors of the 29 public SAR datasets that make up MillionSAR.

