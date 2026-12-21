---
layout: page
title: Diffusion-Based Dataset Distillation
description: A study of trajectory matching versus diffusion-based dataset distillation, with an MNIST demo where ten distilled images (Wang et al., 2018) train a LeNet to 88.7% accuracy.
importance: 7
img: /assets/img/projects/6_distillation.jpg
category: coursework
period: Fall 2025
context: AI Data Analysis, joint undergraduate–graduate course (team project)
role:
  - Literature survey (no reimplementation)
  - Presentation slides
outcome:
  - A+
stack: [Python, PyTorch, Google Colab]
materials:
  - label: MNIST demo notebook (Colab)
    url: https://colab.research.google.com/drive/1zF8_eYHX8gUTp2Eqkvkb0vfVnzymraoG?usp=sharing
    group: Project
  - label: Course presentation (PDF, Korean)
    url: /assets/slides/dataset-distillation.pdf
    group: Project
---

<link rel="stylesheet" href="{{ '/assets/project-page.css' | relative_url }}">

{% assign groups = page.materials | group_by: "group" %}{% for g in groups %}<p class="project-links"><span class="links-group">{{ g.name }}</span>{% for m in g.items %}<a href="{{ m.url | relative_url }}">{{ m.label }}</a>{% endfor %}</p>{% endfor %}

<table class="project-info">
  <tr><th>Period</th><td>{{ page.period }}</td></tr>
  <tr><th>Context</th><td>{{ page.context }}</td></tr>
  {% if page.role %}<tr><th>Role</th><td>{% if page.role.size > 1 %}<ol>{% for x in page.role %}<li>{{ x }}</li>{% endfor %}</ol>{% else %}{{ page.role.first }}{% endif %}</td></tr>{% endif %}
  {% if page.outcome %}<tr><th>Outcome</th><td>{% if page.outcome.size > 1 %}<ol>{% for x in page.outcome %}<li>{{ x }}</li>{% endfor %}</ol>{% else %}{{ page.outcome.first }}{% endif %}</td></tr>{% endif %}
  {% if page.stack %}<tr><th>Stack</th><td class="project-stack">{% for s in page.stack %}<span>{{ s }}</span>{% endfor %}</td></tr>{% endif %}
</table>

## Problem

Dataset distillation compresses a training set into a few synthetic images that a model can train on and still perform well. We studied how it works, where the classic method breaks down, and how diffusion models help.

## Approach

### Trajectory matching

The main method we studied is Matching Training Trajectories (MTT). A teacher network trains on real data and a student network trains on synthetic data. The synthetic pixels are updated so the student's parameter trajectory follows the teacher's.

<figure>
  <img src="{{ '/assets/img/projects/distill_s6.jpg' | relative_url }}" alt="MTT paper and its distilled images">
  <figcaption>Distilled images from MTT on CIFAR-100, Tiny ImageNet, and ImageNet subsets.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/distill_s7.jpg' | relative_url }}" alt="Teacher and student trajectories">
  <figcaption>Two trajectories: the teacher trained on real data and the student trained on distilled data.</figcaption>
</figure>

The inner loop trains the student on the synthetic images. The outer loop updates the synthetic images so the trained student does well on real data.

<figure>
  <img src="{{ '/assets/img/projects/distill_s8.jpg' | relative_url }}" alt="Inner and outer loop of trajectory matching">
  <figcaption>Inner loop trains the student on synthetic images; outer loop updates the images.</figcaption>
</figure>

### Where trajectory matching breaks down

<figure>
  <img src="{{ '/assets/img/projects/distill_s9.jpg' | relative_url }}" alt="Limits of trajectory matching">
  <figcaption>Limits of trajectory matching: architecture dependence, compute cost, complex data.</figcaption>
</figure>

- **Architecture dependence:** the images imitate one model's trajectory, so they are biased toward that model.
- **Compute cost:** it needs expert trajectories first, then unrolls many training steps and backpropagates through them.
- **Complex data:** on larger, more varied datasets the trajectories become unstable and the pixel values are hard to fit.

### Diffusion-based distillation

Diffusion-based methods such as D4M use a pretrained latent diffusion model. They encode real images into latents, find a few prototypes per class with k-means, and decode the prototypes back into images. The result is realistic and does not depend on one architecture.

<figure>
  <img src="{{ '/assets/img/projects/distill_s10.jpg' | relative_url }}" alt="Diffusion-based distillation pipeline">
  <figcaption>Encode to latents, pick prototypes per class with k-means, decode with the diffusion model.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/distill_s11.jpg' | relative_url }}" alt="Distilled images from diffusion-based and trajectory matching methods">
  <figcaption>Diffusion-based distilled images stay recognizable; trajectory matching images do not.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/distill_s12.jpg' | relative_url }}" alt="Comparison of the two approaches">
  <figcaption>Trajectory matching versus diffusion-based distillation.</figcaption>
</figure>

## Results

We built a live MNIST demo with the original dataset distillation code and distilled images released by Wang et al. (2018). A LeNet trains on ten images, one per digit.

<figure>
  <img src="{{ '/assets/img/projects/distill_mnist.jpg' | relative_url }}" alt="Ten distilled MNIST images, one per class">
  <figcaption>Distilled images, one per class.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/distill_compare.jpg' | relative_url }}" alt="Original MNIST versus ten distilled images">
  <figcaption>60,000 original MNIST images versus the ten distilled images.</figcaption>
</figure>

Starting from a random network (8.25% test accuracy), three gradient steps on these ten images raised accuracy to **88.66%** on the 10,000 test images in under a second. That is about 90% of what training on all 60,000 images reaches, with 6,000 times less data.

<figure>
  <img src="{{ '/assets/img/projects/distill_predictions.jpg' | relative_url }}" alt="Predictions on test digits">
  <figcaption>Predictions on real test digits after training on the ten images.</figcaption>
</figure>

## References

1. T. Wang, J.-Y. Zhu, A. Torralba, A. A. Efros. _Dataset Distillation._ arXiv:1811.10959, 2018.
2. G. Cazenavette et al. _Dataset Distillation by Matching Training Trajectories._ CVPR 2022.
3. D. Su et al. _D4M: Dataset Distillation via Disentangled Diffusion Model._ CVPR 2024.
