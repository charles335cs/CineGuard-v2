<h1 align="center">🎬 CineGuard++</h1>

<p align="center">
  <strong>Beyond Motion Style Similarity</strong><br>
  Camera Motion Plagiarism Detection and Localization in Generative Videos
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.27918"><img src="https://img.shields.io/badge/arXiv-CineGuard%2B%2B-7045D4?style=for-the-badge&amp;logo=arxiv&amp;logoColor=white&amp;labelColor=242938" alt="CineGuard++ paper on arXiv"></a>
  <a href="https://huggingface.co/datasets/ChengguoZhang/CineFlow"><img src="https://img.shields.io/badge/Hugging_Face-CineFlow-FFD21E?style=for-the-badge&amp;logo=huggingface&amp;labelColor=242938" alt="CineFlow benchmark on Hugging Face"></a>
  <a href="https://github.com/charles335cs/CineGuard"><img src="https://img.shields.io/badge/GitHub-CineGuard-0F766E?style=for-the-badge&amp;logo=github&amp;logoColor=white&amp;labelColor=242938" alt="Original CineGuard repository"></a>
</p>

## 📋 To-Do

- [x] We’ve open-sourced **CineFlow**, the original [CineGuard][original] benchmark, on [🤗&nbsp;Hugging&nbsp;Face][cineflow].
- [ ] Upload the source code for the **CineGuard++** network.
- [ ] Upload the **CineGuard++** model files.

## 🔍 Overview

**CineGuard++** detects when a generated video reuses camera motion from a reference video. It compares the camera’s **direction, speed, and trajectory** to distinguish a shared style from a copied movement, then pinpoints **when the match begins and ends**.

![CineGuard++ compares camera trajectories, adds divergence to capture zoom, and locates matching segments in both videos.](assets/figures/fig1-overview.png)

*[Figure 1](https://arxiv.org/html/2612.27918v1#S1.F1) · In the left panel, both cameras rotate, but they move at different speeds and through different angles.*

## ⚙️ How it works

![The motion encoder processes both videos and passes their matching features to the detection and temporal localization modules.](assets/figures/fig2-pipeline.png)

*[Figure 2](https://arxiv.org/html/2612.27918v1#S2.F2) · CineGuard++ combines optical flow, vorticity, and divergence to describe each segment. It then matches segments across the two videos to score the pair and locate the shared motion.*

## 🧩 CineFlow++ training pairs

![Four pairs of camera paths showing extensive reuse, partial reuse, different motion styles, and similar styles with distinct trajectories.](assets/figures/fig3-training-pairs.png)

*[Figure 3](https://arxiv.org/html/2612.27918v1#S2.F3) · The red boxes in the second column mark a short section of the path that both cameras follow. In the last column, the cameras share a motion style but follow different paths.*

## 🎯 Temporal localization

![The localization module scores candidate intervals in each video and pairs the intervals with the strongest motion match.](assets/figures/fig6-temporal-localization.png)

*[Figure 6](https://arxiv.org/html/2612.27918v1#S3.F6) · CineGuard++ compares candidate intervals across both videos. The purple and green bars mark the best match in the query and reference videos, respectively.*

![Four pairs of reference and generated shots with motion matching maps and timelines comparing predicted and annotated intervals.](assets/figures/fig7-localization.png)

*[Figure 7](https://arxiv.org/html/2612.27918v1#S4.F7) · In the second row, the highway and lighthouse shots share a camera tilt. The red bars show the predicted intervals and the blue bars show the ground truth.*

In our paper, we used the open-source models [CameraCtrl](https://github.com/hehao13/CameraCtrl), [MotionCtrl](https://github.com/TencentARC/MotionCtrl), [DualCamCtrl](https://github.com/EnVision-Research/DualCamCtrl), and [ReCamMaster](https://github.com/KlingAIResearch/ReCamMaster) to generate query videos.

## 📖 Citation

If you use **CineGuard++** in your research, please cite [our paper](https://arxiv.org/abs/2612.27918).

```bibtex
@misc{zhang2026motionstylesimilaritycamera,
  title         = {Beyond Motion Style Similarity: Camera Motion Plagiarism
                   Detection and Localization in Generative Videos},
  author        = {Chengguo Zhang and Ping Ping and Zhiying Zhu and Zhenxing Qian},
  year          = {2026},
  eprint        = {2612.27918},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.27918}
}
```

[original]: https://arxiv.org/abs/2609.22267
[cineflow]: https://huggingface.co/datasets/ChengguoZhang/CineFlow
