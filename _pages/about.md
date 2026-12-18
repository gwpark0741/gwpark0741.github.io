---
layout: about
title: about
permalink: /
subtitle:

selected_papers: false # Publications 는 아래 본문에서 직접 배치합니다 (순서를 Education 앞으로 두기 위해)
social: false # 연락 아이콘은 아래 본문에서 소개 바로 밑에 직접 배치합니다

announcements:
  enabled: false # News 는 지금 비워 둠. 내용이 생기면 _news/ 에 글을 만들고 true 로 바꾸면 됩니다.
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false # 템플릿 기본 위치(맨 아래)는 끄고, 아래 본문에서 News 밑에 직접 배치합니다. 개수는 limit.
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<div class="about-top">
<div class="about-text" markdown="1">

Hi, I'm Gwangwoong! I'm an undergraduate student at Sogang University, studying Business Administration and Computer Science and Engineering. Since January 2026, I've been a research intern at the NLP & ISDS Lab.

My research is driven by a simple question: how can we make models genuinely understand? I work on multimodal representation learning and generative models, and recently I've become interested in physical AI, especially world action models.

<div class="social"><div class="contact-icons"><a href="#" id="email-link" data-e="Z3dhbmd3b29uZy5wYXJrQGdtYWlsLmNvbQ==" title="Email"><i class="fa-solid fa-envelope"></i></a> {% social_links %}</div></div>
<script>document.getElementById("email-link").addEventListener("click", function (e) { e.preventDefault(); location.href = "mailto:" + atob(this.dataset.e); });</script>

</div>
<img class="about-photo" src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="Gwangwoong Park"> <!-- 사진 교체: assets/img/prof_pic.jpg 를 덮어쓰면 됩니다 -->
</div>

<style>
  /* About page styles. Rules: docs/DESIGN.md (one column, serif paper titles, black and grey only, text only) */
  .post article { --accent: #111827; --serif: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif; max-width: 46rem; font-size: 0.95rem; line-height: 1.6; }
  [data-theme="dark"] .post article { --accent: #e5e7eb; }
  .post article a:not(.contact-icons a) { color: inherit; text-decoration: underline; text-decoration-color: color-mix(in srgb, currentColor 40%, transparent); text-underline-offset: 0.15em; }
  .post article .contact-icons a { color: inherit; }
  .about-top { display: flex; align-items: stretch; gap: 1.5rem; }
  .about-text { flex: 1; min-width: 0; }
  .about-photo { width: 190px; flex: none; object-fit: cover; border-radius: 0.25rem; }
  .about-section { clear: both; padding-top: 2.75rem; }
  .about-section h2 { display: flex; align-items: center; gap: 0.6rem; font-size: 1.05rem; font-weight: 700; letter-spacing: 0.06em; text-transform: uppercase; margin: 0 0 1.1rem; color: var(--accent); }
  .about-section h2::before { content: ""; width: 0.25rem; height: 1.15rem; border-radius: 0.1rem; background: var(--accent); }
  .about-section strong { font-weight: 600; }
  .meta { font-size: 0.8rem; opacity: 0.7; }
  .rows { list-style: none; margin: 0; padding: 0; }
  .rows > li { display: grid; grid-template-columns: 5.5rem minmax(0, 1fr); column-gap: 1rem; margin-bottom: 0.6rem; }
  .rows .meta { padding-top: 0.15rem; }
  .news-more summary { list-style: none; cursor: pointer; width: fit-content; font-size: 0.8rem; color: var(--accent); margin-top: 0.25rem; }
  .news-more summary::-webkit-details-marker { display: none; }
  .news-more summary { text-decoration: underline; text-decoration-color: color-mix(in srgb, currentColor 40%, transparent); text-underline-offset: 0.15em; }
  .news-more[open] summary { display: none; }
  .pub-list > li { margin-bottom: 1.1rem; }
  .pub-venue { font-size: 0.8rem; font-weight: 600; color: var(--accent); padding-top: 0.15rem; }
  .pub-title { font-family: var(--serif); font-size: 0.92rem; line-height: 1.45; }
  .pub-links { display: block; margin-top: 0.2rem; font-size: 0.7rem; font-weight: 400; opacity: 0.5; }
  .pub-authors { margin-top: 0.2rem; }
  .pub-subhead { font-size: 0.8rem; font-weight: 600; opacity: 0.7; margin: 1.75rem 0 0.75rem; }
  .timeline { list-style: none; margin: 0; padding: 0 0 0 1.25rem; border-left: 1px solid color-mix(in srgb, var(--accent) 35%, transparent); }
  .timeline li { position: relative; padding-bottom: 1rem; }
  .timeline li::before { content: ""; position: absolute; left: -1.47rem; top: 0.45rem; width: 0.4rem; height: 0.4rem; border-radius: 50%; background: var(--accent); }
  .post article .social { text-align: left; margin: 0.75rem 0 0; }
  .post article .social .contact-icons { font-size: 1.4rem; }
  .post article .social .contact-icons a { margin: 0 0.8rem 0 0; }
  @media (max-width: 575px) {
    .about-top { flex-direction: column; }
    .about-photo { order: -1; width: 220px; height: 220px; align-self: center; }
    .rows > li { grid-template-columns: minmax(0, 1fr); }
    .pub-links { display: inline; margin-inline-start: 0.5rem; }
  }
</style>

<section class="about-section">
  <h2>News</h2>
  {% capture news_rows %}{% for item in site.data.news %}<li><span class="meta">{{ item.date }}</span><span>{{ item.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}</span></li>{% if forloop.index == 4 %}|||{% endif %}{% endfor %}{% endcapture %}
  {% assign news_parts = news_rows | split: '|||' %}
  <ul class="rows">{{ news_parts[0] }}</ul>
  {% if news_parts[1] %}
  <details class="news-more">
    <summary>Show more</summary>
    <ul class="rows">{{ news_parts[1] }}</ul>
  </details>
  {% endif %}
</section>

<section class="about-section">
  <h2>Publications</h2>
  <ul class="rows pub-list">
    <li>
      <span class="pub-venue">ICLR 2027</span>
      <div>
        <div class="pub-title">SelFoley: Turning Audio-Conditioned Video-to-Audio Models into Text-Guided Source Selectors</div>
        <div class="pub-authors meta">HaeJun Yoo, Danni Shen, <strong>Gwangwoong Park</strong>, Doeun Jeong, Insung Lee, Taeyoung Jeong, Myoung-Wan Koo, Du-Seong Chang</div>
      </div>
    </li>
  </ul>
  <h3 class="pub-subhead">Domestic Conferences</h3>
  <ul class="rows pub-list">
    <li>
      <div class="pub-venue">KSC 2026 <span class="pub-links">[<a href="https://github.com/gwpark0741/ksc2026-exclusion-query-alm" target="_blank" rel="noopener">code</a>]</span></div>
      <div>
        <div class="pub-title">Analyzing Exclusion-Query Conditioning in Audio Language Models and Improving It with Counterfactual Data Training</div>
        <div class="pub-authors meta"><strong>Gwangwoong Park</strong>, Doeun Jeong, Minjeong Kim, Yoonseok Oh, Youngwoo Cho, Du-Seong Chang</div>
      </div>
    </li>
    <li>
      <span class="pub-venue">KSC 2026</span>
      <div>
        <div class="pub-title">Variation under Prompt Rewording in Text-Guided Audio Separation</div>
        <div class="pub-authors meta">Doeun Jeong, <strong>Gwangwoong Park</strong>, Minjeong Kim, Youngwoo Cho, Yoonseok Oh, Du-Seong Chang</div>
      </div>
    </li>
    <li>
      <div class="pub-venue">KCC 2026 <span class="pub-links">[<a href="https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12930030" target="_blank" rel="noopener">paper</a>] [<a href="https://github.com/gwpark0741/kcc2026-multitrack-metadata" target="_blank" rel="noopener">code</a>]</span></div>
      <div>
        <div class="pub-title">Automatic Multi-Track Sound Metadata Generation via Hierarchical Video Analysis Using Vision Language Models</div>
        <div class="pub-authors meta"><strong>Gwangwoong Park</strong>, Youngwoo Cho, Suhwan Tcha, Jaewon Choi, Du-Seong Chang</div>
      </div>
    </li>
  </ul>
</section>

<section class="about-section">
  <h2>Awards</h2>
  <ul class="timeline">
    {% for item in site.data.awards %}
    <li>
      <div class="meta">{{ item.date }}</div>
      {% for line in item.items %}<div>{{ line | markdownify | remove: '<p>' | remove: '</p>' }}</div>{% endfor %}
    </li>
    {% endfor %}
  </ul>
</section>

<section class="about-section">
  <h2>Education</h2>
  <ul class="timeline">
    {% for item in site.data.education %}
    <li>
      <div class="meta">{{ item.date }}</div>
      {% for line in item.items %}<div>{{ line | markdownify | remove: '<p>' | remove: '</p>' }}</div>{% endfor %}
    </li>
    {% endfor %}
  </ul>
</section>
