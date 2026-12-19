---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "Agnosia: Removing Harmful Visual Concepts from VLMs without Fine-tuning"
subtitle: ''
summary: ''
authors:
- zhou
- zirilli
- crisostomi
- Amil Dravid
- rodola


tags: []
categories: []
date: '2026-12-15'
lastmod: 2026-12-15T00:00:00
featured: false
draft: false
publication_short: "arXiv preprint"

image:
  caption: ''
  focal_point: 'Center'
  preview_only: false
  placement: 2

projects: []
publishDate: '2026-12-15T00:00:00'
publication_types:
- '3'
abstract: "Alignment training lets vision-language models (VLMs) refuse requests about harmful visual concepts, such as weapons or gore. However, these models can still recognize the concepts, so jailbreak prompts can make them resurface in the model's responses. In this paper, we show that some visual concepts can be removed directly in the vision encoder, making them much harder for an attacker to elicit. We propose Agnosia, a fine-tuning-free method that removes harmful concepts by editing only the vision encoder. Agnosia works in two steps. First, it removes harmful text-defined directions from the visual features passed to the language model while preserving other visual information. Second, it weakens the concept signals that remain inside the vision encoder by making the average features of each harmful concept equal to those of other images. Across seven VLMs ranging from 4B to 32B parameters, Agnosia removes harmful concepts more thoroughly than all tested removal baselines and even three unlearning methods, when every method is allowed the same small loss of general capability. Under the strongest of five jailbreak prompts, it reduces harmful concept mentions to 14%, less than half the rate of any other defense. Finally, Agnosia complements refusal training by reducing mentions of targeted visual concepts while preserving the model's high refusal rate on harmful requests."

links:
- name: arXiv
  url : https://arxiv.org/abs/2612.25035

publication: '*arXiv preprint*'
---
