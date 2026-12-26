---
layout: post
title: "GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion"
date:   2026-12-01
image: /images/2026-12-01-gaussiandit.png
categories: research
authors: "Runyi Yang, Mengjiao Ma, Letian Shi, Deheng Zhang, Kanzhi Wu, Lei Sun, Luc Van Gool, <strong>Ajad Chhatkuli</strong>*, Danda Pani Paudel* (*equal/main supervision)"
venue: "arXiv preprint"
arxiv: https://arxiv.org/abs/2612.02454
pdf: https://arxiv.org/pdf/2612.02454.pdf
project: https://insait-institute.github.io/GaussianDiT/
code: https://github.com/insait-institute/GaussianDiT
video: https://youtu.be/bdCAz1tl5cI
---

We encode full indoor 3D Gaussian scenes into a compact spatial latent grid via a hierarchical adaptive GaussianVAE and generate scenes with a single flow-matching Transformer, achieving 458x faster sampling (~2s/scene) than autoregressive baselines while supporting scene completion and editing.
