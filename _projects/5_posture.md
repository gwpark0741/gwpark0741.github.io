---
layout: page
title: Squat Form Assessment
description: Scores each squat rep from a phone video on five form criteria. Compared XGBoost, Random Forest, an LSTM, and a video ViT; no model was best on every criterion.
importance: 5
img: /assets/img/projects/5_posture.jpg
category: research
period: "2025"
context: Parrot, Sogang University Data Science Society (team of five)
role:
  - Team lead
  - User-video test pipeline with occlusion handling
  - Web demo
  - Presentation
stack: [Python, MediaPipe, OpenCV, PyTorch, Hugging Face Transformers, XGBoost, scikit-learn, Streamlit, Google Colab]
materials:
  - label: Project slides (PDF, Korean)
    url: /assets/slides/squat-form.pdf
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

An AI home-training coach. The user films a squat from the front or the side, and the system scores each rep and gives feedback.

- **Side view:** neutral spine, heels on the ground, range of motion
- **Front view:** head and gaze alignment, knee alignment

## Approach

### Data and preprocessing

We used the AI Hub fitness posture dataset: body keypoints from five cameras, with true/false labels for each form condition.

<figure>
  <img src="{{ '/assets/img/projects/squat_s4.jpg' | relative_url }}" alt="Dataset overview">
  <figcaption>AI Hub fitness posture dataset: body keypoints from five cameras with true/false labels per form condition.</figcaption>
</figure>

We split each video into reps (top, lowest point, top), converted keypoints to joint angles, and resampled and smoothed every rep to 64 frames.

<figure>
  <img src="{{ '/assets/img/projects/squat_s9.jpg' | relative_url }}" alt="Rep separation">
  <figcaption>Each video split into reps: top, lowest point, top.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/squat_s12.jpg' | relative_url }}" alt="Joint angles used for each view">
  <figcaption>Joint angles computed for the side and front views.</figcaption>
</figure>

### Models

We compared XGBoost and Random Forest baselines on per-frame features, an LSTM on angle sequences, and a video ViT (VideoMAE) on raw frames.

<figure>
  <img src="{{ '/assets/img/projects/squat_s21.jpg' | relative_url }}" alt="LSTM versus ViT pipelines">
  <figcaption>Keypoints and engineered angles into an LSTM (left) versus raw frames into a ViT (right).</figcaption>
</figure>

### Making it work on real user videos

I built the test environment that runs the whole pipeline on a user's video. In side-view phone videos, the far leg is often hidden, so MediaPipe loses the far knee. When a knee's visibility drops below 0.6, the pipeline uses the visible knee's angle instead.

<figure>
  <img src="{{ '/assets/img/projects/squat_s20.jpg' | relative_url }}" alt="Test pipeline from user video to feedback">
  <figcaption>Test pipeline: upload, MediaPipe keypoints, angles, rep split, resampling to 64 frames, model inference, feedback.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/squat_s19.jpg' | relative_url }}" alt="Occlusion handling">
  <figcaption>When one knee is barely visible, the visible knee's angle is used in its place.</figcaption>
</figure>

## Results

F1 on validation reps, by criterion. No model was best on every criterion.

| Criterion                 | LSTM | XGBoost | Random Forest |
| ------------------------- | ---- | ------- | ------------- |
| Neutral spine (side)      | 0.71 | 0.81    | 0.78          |
| Heel on the ground (side) | 0.81 | 0.74    | 0.70          |
| Range of motion (side)    | 0.81 | 0.96    | 0.90          |
| Head alignment (front)    | 0.70 | 0.68    | 0.71          |
| Knee alignment (front)    | 0.89 | 0.92    | 0.92          |

The LSTM's ROC-AUC was 0.81–0.95 on the side criteria and 0.95 on knee alignment (330 validation reps per view). VideoMAE reached 0.70–0.97 ROC-AUC on the four dataset labels and was not used in the demo.

On two real user videos, we compared demo scores (100 minus the predicted fault probability, averaged over reps). The LSTM scored spine and head more steadily and leniently than XGBoost, and heel contact more strictly, because sustained small shaking reads as "not grounded" to a sequence model. Both scored about 99 on range of motion and knee alignment.

<figure>
  <img src="{{ '/assets/img/projects/squat_s25.jpg' | relative_url }}" alt="XGBoost versus LSTM scores per criterion">
  <figcaption>Demo scores per criterion on two user videos, XGBoost versus LSTM.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/squat_s26.jpg' | relative_url }}" alt="Why the models differ">
  <figcaption>Why the models differ, and the proposed fix: remove noise in preprocessing and tune the tolerance threshold.</figcaption>
</figure>

## Next steps

Choose the model per criterion, try an ensemble, and retrain the deep models as more data becomes available.
