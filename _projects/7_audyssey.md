---
layout: page
title: Audyssey
description: A multi-track agent that splits a video's audio into one track per sound source, generates missing sounds on request, and edits each track from a text command. Capstone Top Excellence Award (2nd place), two related KSC 2026 papers.
importance: 2
img: /assets/img/projects/audyssey_tracks.jpg
category: research
period: Fall 2026 – present
context: Capstone Design (team of five)
role:
  - System architecture and integration
  - Inference optimization and deployment automation (CI/CD)
  - Natural-language edit router, including automated skill-description tuning
  - In-house generation model development and integration
  - Model and system evaluation
  - Presentation
outcome:
  - Capstone Top Excellence Award (2nd place)
  - Two KSC 2026 papers (accepted)
highlight: [Capstone Top Excellence Award, KSC 2026 ×2]
stack: [Python, LangGraph, FastAPI, PyTorch, vLLM, React, TypeScript, Docker, SAM Audio, Gemini, Qwen]
materials:
  - label: Code (GitHub)
    url: https://github.com/capstone-audissey-fall-2026/audyssey
    group: Project
  - label: Poster (PDF, Korean)
    url: /assets/slides/audyssey-poster.pdf
    group: Project
  - label: Code (GitHub)
    url: https://github.com/gwpark0741/ksc2026-exclusion-query-alm
    group: Paper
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

Video-to-audio models return one mixed track, so one sound cannot be turned down or fixed on its own.

<figure>
  <img src="{{ '/assets/img/projects/audyssey_poster_limits.jpg' | relative_url }}" alt="Poster panel: limits of single-track generation and how Audyssey addresses them" style="max-width: 720px;">
  <figcaption>From the capstone poster (Korean): single-track output of existing models compared with Audyssey's per-source tracks.</figcaption>
</figure>

## Approach

Audyssey takes a video of up to 30 seconds, separates its audio into one track per sound source, generates sounds the video lacks on request, and exports the edited video and per-track audio. A silent video gets generated sound only, without speech.

### Pipeline

<figure>
  <img src="{{ '/assets/img/projects/audyssey_poster_arch.jpg' | relative_url }}" alt="Audyssey architecture: Planner, Validator, Separator and Generator, Reviewer, and Router">
  <figcaption>The Validator can send a plan back once, and the Reviewer can send a track back up to three times. The Router turns a text command into one of eight edit commands on the mix.</figcaption>
</figure>

| Module    | What it does                                                                                                                                                                                          |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Planner   | Reads the video and its audio (Gemini, 2 frames per second) and lists the sound sources with a type, a description, and time spans.                                                                   |
| Validator | A second model (Qwen3-VL-8B, video only, 5 frames per second) checks each source against the video and rejects those with no evidence. Only rejected sources are planned again, for at most 2 rounds. |
| Separator | Splits one source out of the original audio with SAM Audio, ranking several candidates per sound.                                                                                                     |
| Generator | Generates sounds not in the video from the video and a text description, using our team's in-house generation model.                                                                                  |
| Reviewer  | Scores each separated track with the SAM Audio Judge, and each generated track with a CLAP-based margin. A track that misses the bar is retried up to 3 times.                                        |
| Router    | Turns "bgm half as loud" into one of 8 edit commands, or asks back when the request is unclear or cannot be done.                                                                                     |

I wrote the Planner and Validator (PRs #8, #28, #41), the Separator and Judge setup (#13, #18, #35), and the Router (#38, #39). I also built the server split, the Docker images, and the CI/CD.

<figure>
  <div style="display: flex; flex-wrap: wrap; gap: 0.75rem; justify-content: center;">
    <img src="{{ '/assets/img/projects/audyssey_poster_planner.jpg' | relative_url }}" alt="Poster card: Planner and Validator, sound detection F1 by model" style="width: 260px; max-width: 48%;">
    <img src="{{ '/assets/img/projects/audyssey_poster_separator.jpg' | relative_url }}" alt="Poster card: Separator, separation time by video length" style="width: 260px; max-width: 48%;">
  </div>
  <figcaption>Poster cards for the Planner/Validator (sound detection F1 by model) and the Separator (separation time by video length).</figcaption>
</figure>

### Selective sound generation

A generated track must contain only the requested sound. Our team developed an in-house generation model for this, and it serves as the Generator. Its details are unpublished (paper in preparation).

I connected the model to the GPU tools server, added a CLAP-based check on each generated track, and added a retry for tracks that miss the bar (PRs #23 to #25).

### System and engineering

SAM Audio requires `numpy<2`, which conflicts with the rest of the app, so the GPU models (SAM Audio, the Judge, SAM 3, the generation model, CLAP) run on a separate GPU tools server. The app server has no GPU and calls it over HTTP with a token. Each tool runs as a stub, locally, or remotely, so a teammate can run only their own module with a real model. A demo run fits on one A100 80GB (peak 71,638 MiB).

- Image deployment after a `src/`-only change dropped from 650 s to 7 s with a warm local registry cache. It took 9 to 12 minutes on GitHub runners before.
- The first Judge call takes 32.6 s for model loading, and later calls about 0.3 s per source.
- 455 unit tests at PR #52. The eight edit commands pass the same checks whether they come from a button, the Router, or an agent.

## Results

### Demo run

<figure>
  <img src="{{ '/assets/img/projects/audyssey_tracks.jpg' | relative_url }}" alt="Audyssey editor showing the pipeline status, the text edit bar, and one waveform track per sound source">
  <figcaption>Editor after one run: pipeline status, text edit bar, and one track per source (music, dialogue, shouts, sword sounds) plus the remaining original audio. Video frame cropped out.</figcaption>
</figure>

On a 9.8-second animated fight clip, the Planner proposed 5 sources and the Validator rejected one with no visual evidence (a body strike at 7.7 to 8.3 s). The Judge passed all 4 separated sources on the first try (overall 3.83 to 4.76). The run took about 277 seconds, including model loading.

### Router: text to edit commands

<figure>
  <img src="{{ '/assets/img/projects/audyssey_poster_router.jpg' | relative_url }}" alt="Poster card: Router F1 by stage" style="display: block; width: 260px; max-width: 48%; margin: 0 auto;">
  <figcaption>Poster card: Router F1 (dev) by stage.</figcaption>
</figure>

| Setup                                                                                      | macro-F1 (dev) |
| ------------------------------------------------------------------------------------------ | -------------- |
| Keyword rules                                                                              | 0.185          |
| Small local model alone (Qwen2.5-3B)                                                       | 0.553          |
| Final: decision model (H2O-Lightning-4B) plus Qwen2.5-3B for values, plus a rule guardrail | 0.906          |

The final setup scored 0.846 on the held-out test set, with a median reply time of 81 ms on dev and 94 ms on test (local vLLM). Gemini scores 0.975 or more on dev but takes about 2.5 seconds per reply. The evaluation set has 238 requests written by Claude, Codex, and Gemini, 30 of them checked by a person. The dev set has 73 requests, run 5 times each. These scores are for the research setup. The demo uses Gemini to fill in values.

## Related papers

Two KSC 2026 papers came out of this project.

### Exclusion questions in audio language models (first author)

An audio language model that checks tracks must answer "is any sound other than the target audible?" correctly. For an alarm clip, Qwen2.5-Omni 7B answered "is a refrigerator audible?" correctly but got "is any sound other than a refrigerator audible?" wrong, which would let a track missing its target pass. My first-author paper (accepted) analyzes why models ignore the condition in these exclusion questions and fixes it with counterfactual training data.

- Pair accuracy (both versions of a question answered correctly) rose from 5.2, 24.8, and 56.2% to 83.5, 83.9, and 84.5% for Qwen2.5-Omni 3B, 7B, and Qwen3-Omni 30B-A3B.
- General audio understanding (MMAU test-mini) did not drop significantly.
- Errors on correct tracks rose (7B: 3.6 to 13.2%).
- Setup: 220 human-checked separated tracks with 3 question pairs each (660 pairs), LoRA training on 4,800 examples for 150 steps, mean of 3 seeds.

Audyssey's Reviewer does not use this model.

<figure>
  <div style="display: flex; flex-wrap: wrap; gap: 0.75rem; justify-content: center; align-items: flex-start;">
    <img src="{{ '/assets/img/projects/audyssey_poster_reviewer.jpg' | relative_url }}" alt="Poster card: pair accuracy on exclusion questions before and after training" style="width: 260px; max-width: 48%;">
    <img src="{{ '/assets/img/projects/ksc2026_poster.jpg' | relative_url }}" alt="Presenting the exclusion-question poster at KSC 2026" style="width: 336px; max-width: 48%;">
  </div>
  <figcaption>Left: capstone poster card for this paper (exclusion-question pair accuracy before and after training). Right: poster session at KSC 2026.</figcaption>
</figure>

### Prompt rewording in text-guided audio separation (second author)

Text-guided separation models take a sentence describing the target sound. The paper measures how much the output changes when the same sound is described in different words, for AudioSep, CLAPSep, and SAM Audio (used by the Audyssey Separator).

- Each of 90 target sounds was mixed into 7 inputs (alone, plus 6 mixtures with urban background sound, white or pink noise, or another sound effect) and separated with 3 phrasings of the same description, giving 1,890 outputs per model.
- Changing only the wording changed the output waveform by 2.55% (AudioSep), 5.01% (CLAPSep), and 7.76% (SAM Audio) on average.
- On 540 mixed inputs per model, one of the two alternative phrasings gave a higher SI-SDR than the baseline phrasing for about two thirds of inputs (65.9, 67.8, and 68.5%). The average gain of the best phrasing was 1.05, 1.19, and 3.17 dB, while the median gain was only 0.13, 0.33, and 0.07 dB.
- For SAM Audio, the random seed moved the output more than the wording, so the seed was held fixed.

The paper suggests requesting the same sound in several phrasings and choosing among the candidates. The best candidate was picked by comparing with the original sound. Choosing without the original on real recordings, and listener preference, are untested.

## Limits and next steps

The demo covers one clip, the tracks have no listening-based labels, and the generated-sound check (CLAP margin 0.0) is uncalibrated. Sources run one by one in a single server process, with no job queue or user accounts. Next: listening-based labels for the Judge and the generated-sound check, the KSC model as the Reviewer, and publishing the in-house generation model.
