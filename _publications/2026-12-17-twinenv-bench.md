---
title: "TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents"
authors:
- Hengjie Zhu
- Yongxin Wang
- Dayan Wu
- Jingxuan Yu
- Sijia Yao
- Siyuan Liu
- Peng Fu
- Zheng Lin
- Weiping Wang
- Ruqian Shi
- Sicheng Zhou
- Zhiyong Cao
short_title: TwinEnv-Bench
research_area: Agent Evaluation
thumbnail: https://tracelite.ai/assets/twinenv/teaser-overview.webp
thumbnail_alt: 'TwinEnv-Bench teaser: one task in two environments with a single setting changed, single shifts cut Pass@1 in half from 99.0% to about 48%, and per-model End-to-End Target Pass@1.'
thumbnail_source: https://tracelite.ai/twinenv-bench.html
collection: publications
permalink: /publication/2026-12-17-twinenv-bench
excerpt: 'TwinEnv-Bench pairs 93 software-agent tasks across baseline and single-variable shifted Linux sandboxes; across nine frontier models, 99.0% baseline competence collapses to 48.3% End-to-End Target Pass@1, exposing a reactive/proactive environment-adaptation gap that harness prompting only partly patches.'
date: 2026-12-17
status: preprint
venue: 'arXiv'
paperurl: 'https://arxiv.org/pdf/2612.28863'
arxiv_url: 'https://arxiv.org/abs/2612.28863'
code_url: 'https://github.com/TraceLite-AI/TwinEnv-Bench'
citation: 'Hengjie Zhu, Yongxin Wang, Dayan Wu, Jingxuan Yu, Sijia Yao, Siyuan Liu, Peng Fu, Zheng Lin, Weiping Wang, Ruqian Shi, Sicheng Zhou, and Zhiyong Cao. 2026. TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents. arXiv preprint arXiv:2612.28863. https://arxiv.org/abs/2612.28863'
---

TwinEnv-Bench is a counterfactual benchmark of 93 scripting, systems, and data-engineering tasks paired across baseline and single-variable shifted Linux sandboxes under identical explicit-contract prompts, workspaces, and host-isolated verifiers. Across nine frontier models and 5,022 paired trajectories, 99.0% baseline competence collapses to 48.3% End-to-End Target Pass@1 and 33.6% strict three-run reliability, with zero reverse transitions. Task-agnostic pre-flight prompts lift latent-shift accuracy by up to 29.5 points but at large token overhead and with regressions on exposed shifts, indicating that proactive environment exploration must be internalized into agent policies rather than outsourced to static harness prompts.

[Paper](https://arxiv.org/pdf/2612.28863) · [arXiv](https://arxiv.org/abs/2612.28863) · [Code](https://github.com/TraceLite-AI/TwinEnv-Bench) · [Project](https://tracelite.ai/twinenv-bench.html)
