---
title: "VistaSpec: Preventing Speculative Decoding Degradation in Long-Horizon Multimodal Agents"
authors:
- Hengjie Zhu
- Bo Wang
- Dayan Wu
- Xinze Liu
- Peng Xu
- Peng Fu
- Zheng Lin
- Weiping Wang
short_title: VistaSpec
research_area: Speculative Decoding
thumbnail: https://raw.githubusercontent.com/Senmo996/VistaSpec-official-code/main/assets/figures/fig5-method-overview.png
thumbnail_alt: 'VistaSpec method overview: visually gated feature rectification and turn-aware context compaction for lossless speculative decoding in long-horizon multimodal agents.'
thumbnail_source: https://github.com/Senmo996/VistaSpec-official-code/blob/main/assets/figures/fig5-method-overview.png
thumbnail_figure: 'Figure 2'
collection: publications
permalink: /publication/2026-12-09-vistaspec
excerpt: 'VistaSpec prevents speculative decoding degradation in long-horizon multimodal agents through turn-aware context compaction of the drafter cache and visually gated feature rectification, achieving up to 5.79x lossless decode speedup.'
date: 2026-12-09
status: preprint
venue: 'arXiv'
paperurl: 'https://arxiv.org/pdf/2612.14598'
arxiv_url: 'https://arxiv.org/abs/2612.14598'
code_url: 'https://github.com/Senmo996/VistaSpec-official-code'
citation: 'Hengjie Zhu, Bo Wang, Dayan Wu, Xinze Liu, Peng Xu, Peng Fu, Zheng Lin, and Weiping Wang. 2026. VistaSpec: Preventing Speculative Decoding Degradation in Long-Horizon Multimodal Agents. arXiv preprint arXiv:2612.14598. https://arxiv.org/abs/2612.14598'
---

VistaSpec diagnoses why speculative decoding speedup erodes as multimodal agent trajectories grow: unpruned drafter caches with rotary position gaps, and past-image shifts in target hidden features. Turn-Aware Context Compaction prunes distant turns from the draft cache into contiguous, gap-free positions, while Visually Gated Feature Rectification realigns shifted target features with a lightweight low-rank residual gated on hidden-history attention. The framework is lossless and retraining-free, reaching up to 5.79x decode speedup over autoregressive decoding across long-horizon agent benchmarks.

[Paper](https://arxiv.org/pdf/2612.14598) · [arXiv](https://arxiv.org/abs/2612.14598) · [Code](https://github.com/Senmo996/VistaSpec-official-code) · [Checkpoints](https://huggingface.co/HengjieZhu/VistaSpec)
