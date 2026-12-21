---
layout: page
title: Airport Delay Network
description: Found which US airports spread morning delays and which absorb them in the evening, using time-conditioned PageRank. Data hackathon Excellence Award.
importance: 4
img: /assets/img/projects/3_airport_delay.jpg
category: research
period: Nov 2025
context: CAU × Sogang University Data Hackathon
role:
  - Insight discovery
  - Network modeling
outcome:
  - Excellence Award
highlight: [Excellence Award]
stack: [Python, pandas, LightGBM, scikit-learn]
materials:
  - label: Hackathon slides (PDF, Korean)
    url: /assets/slides/airport-delay.pdf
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

The task was to predict whether a US domestic flight arrives 15 or more minutes late, from about 146,000 flights (2018–2022). I looked at how delays move through the airport network, finding which airports start delays and which collect them.

## Approach

### Delays build up during the day

Early departures from 5 a.m. are delayed least. The delay rate climbs through the day to about 25% in the evening. So some airports push delays out in the morning, and others collect them by evening.

<figure>
  <img src="{{ '/assets/img/projects/airport_hourly.jpg' | relative_url }}" alt="Delay rate by departure and arrival hour" style="max-width: 640px;">
  <figcaption>Delay rate by departure hour (top) and arrival hour (bottom).</figcaption>
</figure>

### Busier is not always later

We scored congestion as the number of departures and arrivals at an airport in a given hour. Average arrival delay rises from 4.4 minutes in the least congested fifth to 15.8 minutes in the fourth, but drops slightly in the most congested fifth. The airports in that top group (ATL, DFW, ORD, LAX, and others) delayed less than expected, which we attribute to their operational maturity.

<figure>
  <img src="{{ '/assets/img/projects/airport_congestion.jpg' | relative_url }}" alt="Average arrival delay by congestion quantile">
  <figcaption>Average arrival delay by airport-hour congestion quantile.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/airport_q5.jpg' | relative_url }}" alt="Delay residual for the most congested airports">
  <figcaption>In the most congested group, every airport's actual delay was below the expected delay.</figcaption>
</figure>

### Network model

- Built two directed airport graphs: **morning departures (6–10 a.m.)** and **evening arrivals (6–10 p.m.)**.
- Edge weight is the route's delay rate with Bayesian smoothing, so routes with few flights do not get extreme weights.
- Ran weighted PageRank on each graph to get a **morning propagation risk** and an **evening accumulation risk** for every airport.
- Comparing the two scores separates airports that mostly start delays ("pure propagators") from those that mostly collect them ("pure accumulators").

<figure>
  <img src="{{ '/assets/img/projects/airport_network.jpg' | relative_url }}" alt="Morning propagator and evening accumulator networks">
  <figcaption>Left: morning departure network, colored by propagation risk. Right: evening arrival network, colored by accumulation risk.</figcaption>
</figure>

## Results

The delay classifier (LightGBM on flight, time, and airline features) reached ROC-AUC 0.657 on a 20% hold-out, with very low recall for delayed flights.

- Large hubs carry the most risk in both graphs (DEN, DFW, ORD, ATL, CLT).
- **Propagators:** big hubs that scatter flights from the center (DEN, DFW, MIA), and leisure airports such as St. Thomas, Eagle County, and Honolulu. Return trips with families and heavy baggage are the likely cause.
- **Accumulators:** mostly eastern airports, where many afternoon flights arrive as final destinations because of time zones.
- The same hub can play a different role at different times of day, which a single per-airport delay rate hides.

<figure>
  <img src="{{ '/assets/img/projects/airport_roles.jpg' | relative_url }}" alt="Propagator versus accumulator scatter plot" style="max-width: 560px;">
  <figcaption>Each dot is an airport. Red: top 10 propagators. Blue: top 10 accumulators. Gray: the other 382 airports.</figcaption>
</figure>

### Recommendations

- **Propagator airports:** put check-in and security staff on the morning peak, and use incentives for early and late flights to spread traffic.
- **Accumulator airports:** add baggage and ground crews and public transport in the afternoon, and turn simple arrivals into transfer connections.

## Photos

<figure>
  <img src="{{ '/assets/img/projects/airport_award.jpg' | relative_url }}" alt="Excellence Award plaque, CAU × Sogang University Data Hackathon" style="max-width: 420px;">
  <figcaption>Excellence Award, CAU × Sogang University Data Hackathon (Nov 15, 2025).</figcaption>
</figure>
