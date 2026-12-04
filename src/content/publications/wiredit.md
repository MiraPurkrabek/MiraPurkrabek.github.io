---
title: 'WireDiT: A Vertex-Slot Diffusion Transformer for 3D Wireframe Reconstruction'
authors:
  - Jan Škvrna
  - Miroslav Purkrabek
  - Lukáš Neumann
venue: WACV 2027
venueLong: IEEE/CVF Winter Conference on Applications of Computer Vision
year: 2027
type: conference
role: co-author
awards: []
selected: false
summary: WireDiT reconstructs 3D roof corners and edges at real-world scale from street-level observations.
challengeResult:
  label: WireDiT won the S23DR challenge at CVPR 2026
  url: https://s23dr.github.io/2026/prizes.html
abstract: >-
  Given a sparse 3D point cloud, scale-fitted depth maps, camera poses and semantic labels, WireDiT uses a diffusion transformer to denoise a fixed set of vertex slots and predict which corners connect.
  A first pass estimates the overall roof structure. A second pass uses a denser sample near the predicted roof to refine the same vertices and update their connections.
  On the held-out HoHo test set, WireDiT ranked first for roof structure and corner detection.
thumbnail:
  src: ../../assets/img/wiredit-poster.webp
  alt: WireDiT roof wireframes overlaid on observed 3D point clouds.
links:
  project: https://jskvrna.github.io/WireDiT/
  paper: https://jskvrna.github.io/WireDiT/assets/WireDiT.pdf
---
