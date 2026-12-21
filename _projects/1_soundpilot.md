---
layout: page
title: SoundPilot
description: A tool-calling agent that turns a silent video into editable multi-track sound. Capstone Gold Prize (1st place), KCC 2026 accepted, AI·SW competition Sponsor Company Award (Elice Group).
importance: 1
img: /assets/img/projects/1_soundpilot.jpg
category: research
period: Spring 2026
context: Capstone Design (team of four)
role:
  - Problem definition and pipeline design
  - Source separation planning, model routing, and mixing
  - Generative model serving
  - System evaluation
  - Presentation
outcome:
  - Capstone Gold Prize (1st place)
  - AI·SW competition Sponsor Company Award (Elice Group)
  - KCC 2026 paper (first author)
highlight: [Capstone Gold Prize, AI·SW Sponsor Award, KCC 2026]
stack: [Python, LangChain / LangGraph, FastAPI, PyTorch, React, TypeScript, Gemini, SAM 3, HunyuanVideo-Foley, ElevenLabs]
materials:
  - label: Code (GitHub)
    url: https://github.com/gwpark0741/soundpilot
    group: Project
  - label: AI·SW competition slides (PDF, Korean)
    url: /assets/slides/soundpilot-agent.pdf
    group: Project
  - label: Capstone poster (PDF, Korean)
    url: /assets/slides/soundpilot-poster.pdf
    group: Project
  - label: Paper (DBpia)
    url: https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12930030
    group: Paper
  - label: Code (GitHub)
    url: https://github.com/gwpark0741/kcc2026-multitrack-metadata
    group: Paper
  - label: Poster (PDF, Korean)
    url: /assets/slides/kcc-poster.pdf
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

Current sound generation models have three limits.

- All sounds come out as one mixed waveform, so you cannot edit just one of them.
- Summarizing the video as text loses fine motion, so timing drifts.
- The model gives no clear evidence for why a sound is there.

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_s3.jpg' | relative_url }}" alt="Limits of existing models and the target system">
  <figcaption>Limits of existing sound generation models and what SoundPilot targets: separate editing, correct timing, and visual grounding.</figcaption>
</figure>

## Approach

<figure>
  <div style="display: flex; flex-wrap: wrap; gap: 0.4rem 0.5rem; align-items: center; font-size: 0.8rem;">
    <span style="border: 1px solid; border-radius: 6px; padding: 0.2rem 0.55rem;">Video</span> →
    <span style="border: 1px solid; border-radius: 6px; padding: 0.2rem 0.55rem;">Video analysis</span> →
    <span style="border: 1px solid; border-radius: 6px; padding: 0.2rem 0.55rem;">Tool-calling agents</span> →
    <span style="border: 1px solid; border-radius: 6px; padding: 0.2rem 0.55rem;">Model routing</span> →
    <span style="border: 1px solid; border-radius: 6px; padding: 0.2rem 0.55rem;">Editable sound timeline</span>
  </div>
  <figcaption>One agentic workflow from video analysis to sound planning, generation, and editing.</figcaption>
</figure>

| Step             | What it does                                                                                                                                                                                                                                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Video analysis   | Splits the video into scenes and samples key frames (at least one every 2 seconds). A VLM lists the sound-making objects, SAM 3 tracks them, and changes in their masks (appearing, overlapping, moving) become event candidates. Everything is stored in a form the agents can query.                                |
| Agents           | Agents read scene, visual, and object information only through tools and query nearby frames until they have enough evidence. Four workers run in parallel on a shared memory. Before adding an event, each checks whether the sound already has a track and reuses it, so a sound stays consistent across the video. |
| Model routing    | Action sounds that must match motion go to video-to-audio (HunyuanVideo-Foley). Background sound and music go to text-to-audio (ElevenLabs). Speech goes to text-to-speech.                                                                                                                                           |
| Timeline editing | Users can play each track, add or remove events, move timing, and edit a description to regenerate one sound.                                                                                                                                                                                                         |

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_s4.jpg' | relative_url }}" alt="Sound design agent system">
  <figcaption>System overview.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_s5.jpg' | relative_url }}" alt="Video analysis pipeline">
  <figcaption>Video analysis: scene split, key frames, object identification, tracking with SAM 3, event estimation, and structured storage.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_s6.jpg' | relative_url }}" alt="Agent system design">
  <figcaption>Agents: parallel tool-calling workers with a shared sound timeline.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_s7.jpg' | relative_url }}" alt="Model routing by sound type">
  <figcaption>Model routing: each sound type goes to the model that fits it.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_s8.jpg' | relative_url }}" alt="Sound timeline editing">
  <figcaption>Timeline editing: track playback, event editing, timing adjustment, and prompt-based regeneration.</figcaption>
</figure>

## Results

On a 17.2-second sword fight, SoundPilot produced 7 tracks and 36 events, with effects, voices, and background sound on separate tracks.

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_s9.jpg' | relative_url }}" alt="SoundPilot UI">
  <figcaption>Upload, plan, edit, and generate in one screen.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_s10.jpg' | relative_url }}" alt="Result on a sword fight scene">
  <figcaption>The sword fight result: 7 tracks and 36 events.</figcaption>
</figure>

### Earlier version: KCC 2026 paper

The first version produced multi-track sound metadata (track, source, type, event type, timestamps, description) without the agent. Its core is a sound-source registry built over the whole video, so repeated sounds from the same source merge into one track across cuts. Across 15 test videos, it extracted about 30 sound events per video and merged them into about 10 tracks.

An ablation on an animation clip (3 runs) compared the registry with merging tracks by description similarity alone. With the registry, the pipeline identified finer-grained events and gave more consistent results across runs.

| Setup                               | Events (mean) | Tracks (mean) |
| ----------------------------------- | ------------- | ------------- |
| With the registry                   | 72.7 (σ 2.87) | 19.7 (σ 1.15) |
| Description similarity, no registry | 13.3 (σ 3.51) | 6.3 (σ 1.53)  |

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_tracks.jpg' | relative_url }}" alt="Track fragmentation compared with our merged tracks" style="max-width: 640px;">
  <figcaption>(A) A commercial multi-track service (VARCO Sound) records each repeat of a sound as a separate event. (B) Our pipeline merges them into one track.</figcaption>
</figure>

## Limits and next steps

Multi-track sound has no standard metric yet, so evaluation is mostly qualitative. VLM outputs vary between runs.

Next: a quantitative and human evaluation protocol, and more deterministic analysis with less reliance on the VLM.

## Photos

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_award.jpg' | relative_url }}" alt="Receiving the Sponsor Company Award at the AI·SW-Centered University Excellent Project Competition">
  <figcaption>Receiving the Sponsor Company Award (Elice Group) at the AI·SW-Centered University Excellent Project Competition.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_stage.jpg' | relative_url }}" alt="Presenting SoundPilot on stage">
  <figcaption>Presenting SoundPilot on stage.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_booth.jpg' | relative_url }}" alt="Presenting SoundPilot at the poster booth" style="max-width: 420px;">
  <figcaption>At the poster booth.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/soundpilot_capstone_certificate.jpg' | relative_url }}" alt="Gold Prize certificate from the Sogang Capstone Design Competition" style="max-width: 420px;">
  <figcaption>Gold Prize certificate, Sogang Capstone Design Competition (June 11, 2026).</figcaption>
</figure>
