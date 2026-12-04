---
title: 3D roof reconstruction with WireDiT
tagline: Recovering roof geometry at real-world scale
kind: research
years: '2026–2027'
role: Co-author
org: Visual Recognition Group, CTU in Prague
featured: false
order: 0
summary: WireDiT reconstructs 3D roof wireframes at real-world scale from street-level observations.
highlights: []
tags:
  - 3D Reconstruction
links:
  project: https://jskvrna.github.io/WireDiT/
  paper: https://jskvrna.github.io/WireDiT/assets/WireDiT.pdf
  article: https://arxiv.org/abs/2606.06695
linkLabels:
  project: WireDiT website
  paper: WACV 2027 paper
  article: Challenge report
image:
  src: ../../assets/img/wiredit-poster.webp
  alt: WireDiT roof wireframes overlaid on observed 3D point clouds.
---
With Jan Škvrna and Lukáš Neumann, I worked on recovering the corners and edges of a roof from photos taken at street level. WireDiT uses a sparse 3D point cloud and other cues from the photos to estimate the roof’s shape, then uses more points near the roof to refine the wireframe. The result has real-world scale, so you can use it to estimate ridge lengths or roof area.

The preview shows WireDiT’s reconstructions of the first 64 examples in the HoHo22k validation set. Our team [won the S23DR challenge at CVPR 2026](https://s23dr.github.io/2026/prizes.html).
