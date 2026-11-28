---
layout: page
title: Squat Form Assessment
description: Scores each squat rep from a phone video on five form criteria. Compared XGBoost, Random Forest, an LSTM, and a video ViT; the LSTM reached 0.81–0.95 ROC-AUC on validation reps.
importance: 5
img: /assets/img/projects/5_posture.jpg
category: research
period: "2025"
context: Parrot (Sogang University Data Science Society)
role: Team lead (team of five); built the test environment that runs the pipeline on user videos, including occlusion handling, and the web demo
stack: [Python, MediaPipe, OpenCV, PyTorch, Hugging Face Transformers, XGBoost, scikit-learn, Streamlit, Google Colab]
materials:
  - label: Project slides (PDF, Korean)
    url: /assets/slides/squat-form.pdf
---

<link rel="stylesheet" href="{{ '/assets/project-page.css' | relative_url }}">

{% if page.materials %}<p class="project-links">{% for m in page.materials %}<a href="{{ m.url | relative_url }}">{{ m.label }}</a>{% endfor %}</p>{% endif %}

<table class="project-info">
  <tr><th>Period</th><td>{{ page.period }}</td></tr>
  <tr><th>Context</th><td>{{ page.context }}</td></tr>
  {% if page.role %}<tr><th>Role</th><td>{{ page.role }}</td></tr>{% endif %}
  {% if page.outcome %}<tr><th>Outcome</th><td>{{ page.outcome | join: "<br>" }}</td></tr>{% endif %}
  {% if page.stack %}<tr><th>Stack</th><td class="project-stack">{% for s in page.stack %}<span>{{ s }}</span>{% endfor %}</td></tr>{% endif %}
</table>

## Problem

An AI home-training coach: the user films a squat from the front or the side, and the system scores each rep with feedback.

- **Side view:** neutral spine, heels on the ground, range of motion
- **Front view:** head and gaze alignment, knee alignment

## Approach

### Data and preprocessing

We used the AI Hub fitness posture dataset, which has body keypoint coordinates from five cameras with true/false labels for each form condition.

<figure>
  <img src="{{ '/assets/img/projects/squat_s4.jpg' | relative_url }}" alt="Dataset overview">
</figure>

Each video was split into reps (top, lowest point, top), keypoints were turned into joint angles, and every rep was interpolated and smoothed to the same 64 frames so the models get a fixed-length input.

<figure>
  <img src="{{ '/assets/img/projects/squat_s9.jpg' | relative_url }}" alt="Rep separation">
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

The training videos were clean, but phone videos are not. In side views, the far leg is often hidden behind the near one, so MediaPipe loses the far knee and the angle cannot be computed. I built the test environment that runs the whole pipeline on a user's video. When one knee is barely visible (MediaPipe visibility below 0.6), the angle of the visible knee is used in its place, so every frame still has a knee angle.

<figure>
  <img src="{{ '/assets/img/projects/squat_s20.jpg' | relative_url }}" alt="Test pipeline from user video to feedback">
  <figcaption>Test pipeline: upload, MediaPipe keypoints, angles, rep split, resampling to 64 frames, model inference, feedback.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/squat_s19.jpg' | relative_url }}" alt="Occlusion handling">
</figure>

## Results

On labelled validation reps, the models were close and none won everywhere (F1 by criterion):

| Criterion                 | LSTM | XGBoost | Random Forest |
| ------------------------- | ---- | ------- | ------------- |
| Neutral spine (side)      | 0.71 | 0.81    | 0.78          |
| Heel on the ground (side) | 0.81 | 0.74    | 0.70          |
| Range of motion (side)    | 0.81 | 0.96    | 0.90          |
| Head alignment (front)    | 0.70 | 0.68    | 0.71          |
| Knee alignment (front)    | 0.89 | 0.92    | 0.92          |

The XGBoost and Random Forest numbers come from the team's benchmark slide. The LSTM's ROC-AUC was 0.81–0.95 on the side criteria and 0.95 on knee alignment (330 validation reps per view). VideoMAE was evaluated on the four dataset labels only (ROC-AUC 0.70–0.97) and was not used in the demo.

On two real user videos, the demo score (100 minus the predicted fault probability, averaged over reps) showed the LSTM scoring spine and head more steadily and leniently than XGBoost, and more strictly on heel contact, since small shaking that lasts over time looks like "not grounded" to a sequence model. Range of motion and knee alignment scored about 99 for both.

<figure>
  <img src="{{ '/assets/img/projects/squat_s25.jpg' | relative_url }}" alt="XGBoost versus LSTM scores per criterion">
</figure>

<figure>
  <img src="{{ '/assets/img/projects/squat_s26.jpg' | relative_url }}" alt="Why the models differ">
  <figcaption>Why the models differ, and the proposed fix: remove noise in preprocessing and tune the tolerance threshold.</figcaption>
</figure>

## Limits and next steps

Next steps: choose the model per criterion, try an ensemble, and retrain the deep models as more data becomes available.
