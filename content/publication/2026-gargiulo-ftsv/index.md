---
# Documentation: https://wowchemy.com/docs/managing-content/

title: 'Task Singular Vectors go Functional: Model Merging in the Data Metric'
subtitle: ''
summary: ''
authors:
- gargiulo
- zirilli
- solombrino
- rodola

# Author notes (optional)
author_notes:

tags: 
categories: []
date: '2026-10-30'
lastmod: 2026-10-30T:26:44
featured: false
draft: false
publication_short: "arXiv"

image:
  caption: ''
  focal_point: 'Center'
  preview_only: false

projects: []
publishDate: '2026-10-30T:26:44'
publication_types:
- '3'
abstract: "Spectral model merging compresses task vectors and reduces interference by orthogonalizing their retained directions. Existing methods make both decisions in the Euclidean geometry of weight space, however, directions that are orthogonal in parameter space can still overlap in the activations the model actually sees. We derive a joint least-squares perspective that unifies several existing merging methods in a common objective, and use it to replace Euclidean geometry with a data-induced metric estimated from a few unlabeled samples. Functional TSV (F-TSV) utilizes this metric to choose each task’s low-rank subspace and to define cross-task orthogonality, while preserving the expert update within the chosen subspace. Our derivation predicts a square-root metric weighting, and validation sweeps across vision, GLUE, and generative merging select the same setting. Ablations reveal the main empirical effect: data-aware cross-task orthogonalization accounts for almost all of the gains in vision, whereas data-aware subspace selection contributes minimally outside GLUE. F-TSV is training-free, relies only on label-free metric, and produces a single checkpoint with no inference-time overhead, and it consistently improves over its Euclidean counterpart across all reported benchmarks."

links:
- name: arXiv
  url : https://arxiv.org/abs/2611.35082
# - icon: github
#   icon_pack: fab
#   name: 'GitHub'
#   url: https://github.com/AntoAndGar/task_singular_vectors
# - icon: twitter
#   icon_pack: fab
#   name: Thread
#   url: https://x.com/DonatoCrisosto1/status/1877014891195715624?s=20

# publication: '*The IEEE/CVF Conference on Computer Vision and Pattern Recognition 2025 (CVPR)*'
---