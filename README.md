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

## 🔍 Overview

**CineGuard++** detects when a generated video reuses camera motion from a reference video. It compares the camera’s **direction, speed, and trajectory** to distinguish a shared style from a copied movement, then pinpoints **when the match begins and ends**.

[original]: https://arxiv.org/abs/2609.22267
[cineflow]: https://huggingface.co/datasets/ChengguoZhang/CineFlow
