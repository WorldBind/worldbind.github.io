# WorldBind: Explicit Correspondence Makes 4D Composition Easy

Project website for **WorldBind**, served at <https://worldbind.github.io/>.

[Paper (arXiv:2612.11686)](https://arxiv.org/abs/2612.11686) · [Project page](https://worldbind.github.io/) · [Video explainer](https://youtu.be/6n6h5Oid6jU) · [BibTeX](citation.bib)

Jiahan Zhang, Shaoteng Liu, Tianyu Wang, Chongjian Ge, Soo Ye Kim, Yijun Li, Yuqian Zhou, Zhifei Zhang, Haodong Li, Zhe Lin, Anand Bhattad
Johns Hopkins University · Adobe

## Abstract

4D composition places subjects from image and video references in a shared scene and controls their motion and the camera. Existing methods address these tasks with separate models. We observe that a pretrained video model renders reference appearance well but often struggles to match each region of a guidance video to the correct reference. Building on this observation, we introduce WorldBind, a single model for 4D composition that makes this correspondence explicit. Paired RGB and XYZ inputs make this correspondence explicit: RGB provides appearance, while shared world coordinates encoded as colors link guidance videos to reference images. We train the model on monocular videos alone with cross-time reprojection, which renders each guidance frame from content observed at other frames. This removes the copying shortcut and needs no authored controls or paired editing data. At inference, an LLM agent helps users author the 4D scene in Blender. One model performs six tasks, surpasses specialized methods on camera retargeting and motion editing, and outperforms standard fine-tuning with fewer training iterations.

## Citation

```bibtex
@misc{zhang2026worldbindexplicitcorrespondencemakes,
      title={WorldBind: Explicit Correspondence Makes 4D Composition Easy},
      author={Jiahan Zhang and Shaoteng Liu and Tianyu Wang and Chongjian Ge and Soo Ye Kim and Yijun Li and Yuqian Zhou and Zhifei Zhang and Haodong Li and Zhe Lin and Anand Bhattad},
      year={2026},
      eprint={2612.11686},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      doi={10.48550/arXiv.2612.11686},
      url={https://arxiv.org/abs/2612.11686},
}
```

## Repository contents

The site is self-contained: `index.html` plus `assets/` (videos, images, the paper PDF). Machine-readable files: `llms.txt` (summary for language-model agents), `citation.bib`, `CITATION.cff`, `sitemap.xml`, `robots.txt`.
