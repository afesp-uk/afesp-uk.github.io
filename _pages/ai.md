---
layout: page
permalink: /ai/
title: AI
description: Workshops, conferences and news on artificial intelligence and machine learning in weather and climate science.
nav: true
nav_order: 8
# AFESP projects shown in the "AI in AFESP" section (file names in _projects/, without .md).
ai_projects:
  - file: 1_project
  - file: phd_fernanda_pino_delgado
    student: Fernanda Pino Delgado
  - file: phd_jesse_gilbert
    student: Jesse Gilbert
  - file: phd_karan_ruparell
    student: Karan Ruparell
  - file: phd_leong_wang_chung
    student: Leong Wang Chung
  - file: phd_marco_burderi
    student: Marco Burderi
  - file: phd_mehzooz_nizar
    student: Mehzooz Nizar
  - file: phd_ravi_shankar_nemani
    student: Ravi Shankar Nemani
  - file: phd_sambit_kumar_panda
    student: Sambit Kumar Panda
---

<!-- Events and news are kept in _data/ai.yml. Add an entry there and it appears here, sorted by date;
     finished events drop off the page by themselves (AFESP's own events move to the past AFESP archive). -->

<style>
  .afai {
    --afai-a: #1565c0;
    --afai-b: #6a3fb5;
    --afai-c: #00897b;
    --afai-line: var(--global-divider-color);
    --afai-card: var(--global-card-bg-color);
    --afai-muted: var(--global-text-color-light);
  }
  html[data-theme="dark"] .afai {
    --afai-a: #64b5f6;
    --afai-b: #b39ddb;
    --afai-c: #4db6ac;
  }
  .post > .post-header {
    margin-bottom: 1.5rem;
  }
  /* Hero */
  .afai-hero {
    position: relative;
    overflow: hidden;
    border-radius: 18px;
    padding: 1.8rem 1.8rem 1.6rem;
    color: #fff;
    background: linear-gradient(120deg, #0d47a1 0%, #4527a0 55%, #00796b 100%);
    box-shadow: 0 10px 30px rgba(30, 40, 120, 0.25);
  }
  .afai-hero canvas {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    opacity: 0.55;
    pointer-events: none;
  }
  .afai-hero > *:not(canvas) {
    position: relative;
  }
  .afai-hero p,
  .afai-hero .afai-stat,
  .afai-hero .afai-stat b,
  .afai-hero .afai-stat span,
  .afai-hero .afai-next {
    color: #fff !important;
  }
  .afai-hero h2 {
    color: #fff !important;
    font-size: 1.7rem;
    font-weight: 800;
    margin: 0 0 0.5rem;
    border: 0 !important;
  }
  .afai-hero p {
    margin: 0;
    max-width: 46rem;
    font-size: 1.02rem;
    opacity: 0.95;
  }
  .afai-stats {
    display: flex;
    flex-wrap: wrap;
    gap: 0.7rem;
    margin-top: 1.2rem;
  }
  .afai-stat {
    background: rgba(255, 255, 255, 0.14);
    border: 1px solid rgba(255, 255, 255, 0.25);
    backdrop-filter: blur(4px);
    border-radius: 12px;
    padding: 0.5rem 0.9rem;
    min-width: 7.5rem;
  }
  .afai-stat b {
    display: block;
    font-size: 1.6rem;
    line-height: 1.1;
  }
  .afai-stat span {
    font-size: 0.82rem;
    opacity: 0.9;
  }
  .afai-next {
    margin-top: 1rem;
    font-size: 0.92rem;
  }
  .afai-next a {
    color: #fff;
    font-weight: 700;
    text-decoration: underline;
  }
  /* Section headings */
  .afai h2.afai-h {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    margin-top: 2.4rem;
    color: var(--afai-a);
  }
  .afai h2.afai-h .afai-count {
    font-size: 0.8rem;
    font-weight: 700;
    padding: 0.1rem 0.6rem;
    border-radius: 999px;
    background: var(--afai-a);
    color: #fff;
  }
  /* Filter chips */
  .afai-chips {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
    margin: 0.6rem 0 1rem;
  }
  .afai-chip {
    border: 1px solid var(--afai-line);
    background: transparent;
    color: inherit;
    border-radius: 999px;
    padding: 0.2rem 0.85rem;
    font-size: 0.88rem;
    cursor: pointer;
  }
  .afai-chip.active {
    background: var(--afai-a);
    border-color: var(--afai-a);
    color: #fff;
  }
  /* Event cards */
  .afai-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 1rem;
    list-style: none;
    padding: 0;
    margin: 0;
  }
  .afai-card {
    display: flex;
    flex-direction: column;
    height: 100%;
    padding: 1rem 1.1rem 1.05rem;
    border-radius: 14px;
    border: 1px solid var(--afai-line);
    background: var(--afai-card);
    color: var(--global-text-color) !important;
    text-decoration: none !important;
    position: relative;
    overflow: hidden;
    transition:
      transform 0.2s ease,
      box-shadow 0.2s ease;
  }
  .afai-card::before {
    content: "";
    position: absolute;
    left: 0;
    right: 0;
    top: 0;
    height: 4px;
    background: linear-gradient(90deg, var(--afai-a), var(--afai-b), var(--afai-c));
  }
  .afai-card:hover,
  .afai-card:focus-visible {
    transform: translateY(-3px);
    box-shadow: 0 12px 26px rgba(40, 50, 140, 0.16);
  }
  .afai-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.5rem;
    margin-bottom: 0.45rem;
  }
  .afai-date {
    font-weight: 800;
    color: var(--afai-a);
  }
  .afai-kind {
    font-size: 0.7rem;
    font-weight: 700;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    padding: 0.1rem 0.5rem;
    border-radius: 999px;
    background: rgba(106, 63, 181, 0.12);
    color: var(--afai-b);
  }
  .afai-title {
    font-weight: 700;
    line-height: 1.3;
    margin-bottom: 0.3rem;
  }
  .afai-meta {
    font-size: 0.85rem;
    color: var(--afai-muted);
    margin-bottom: 0.45rem;
  }
  .afai-sum {
    font-size: 0.9rem;
    flex: 1;
  }
  .afai-soon {
    align-self: flex-start;
    margin-top: 0.7rem;
    font-size: 0.78rem;
    font-weight: 700;
    padding: 0.15rem 0.6rem;
    border-radius: 999px;
    background: rgba(0, 137, 123, 0.13);
    color: var(--afai-c);
  }
  .afai-soon.now {
    background: #e53935;
    color: #fff;
    animation: afai-pulse 1.6s ease-in-out infinite;
  }
  @keyframes afai-pulse {
    50% {
      opacity: 0.65;
    }
  }
  /* AFESP's own events (afesp: true in _data/ai.yml) stand out from the rest. */
  .afai-card.afai-card-afesp {
    border: 2px solid #1f9d55;
    background: linear-gradient(180deg, rgba(31, 157, 85, 0.1), transparent 70%), var(--afai-card);
    box-shadow: 0 6px 18px rgba(31, 157, 85, 0.18);
  }
  .afai-card.afai-card-afesp::before {
    height: 6px;
    background: linear-gradient(90deg, #1f9d55, var(--afai-c));
  }
  .afai-card-afesp .afai-tag {
    margin: 0 0.35rem 0 0;
  }
  /* AFESP conferences and workshops: a full-width band at the top of the page, with the cards side by side. */
  .afai-side {
    padding: 0.2rem 1.1rem 0.8rem;
    margin-top: 1.5rem;
    border-radius: 14px;
    border: 1px solid rgba(31, 157, 85, 0.35);
    background: linear-gradient(180deg, rgba(31, 157, 85, 0.07), transparent 60%);
  }
  .afai .afai-side > h2.afai-h:first-child {
    margin-top: 0.9rem;
    font-size: 1.35rem;
    line-height: 1.25;
  }
  .afai .afai-main > h2.afai-h:first-child {
    margin-top: 1.5rem;
  }
  /* On wide screens: upcoming AFESP conferences and workshops on the left, the past archive on the right. */
  @media (min-width: 992px) {
    .afai-side {
      display: grid;
      grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
      /* Three content rows on the left, then a filler row that takes up any extra height of the right column. */
      grid-template-rows: auto auto auto 1fr;
      column-gap: 2rem;
      align-items: start;
    }
    .afai-side > h2.afai-h,
    .afai-side > .afai-afesp-upcoming,
    .afai-side > .afai-empty {
      grid-column: 1;
    }
    .afai-side > .afai-archive {
      grid-column: 2;
      grid-row: 1 / -1;
      margin-top: 0.9rem;
      padding-left: 1.5rem;
      border-left: 1px solid rgba(31, 157, 85, 0.3);
    }
    .afai-side > .afai-afesp-upcoming {
      grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    }
  }
  /* Past AFESP conferences and workshops: the year blocks sit side by side too, wrapping when there is no room. */
  .afai-side .afai-archive-years {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-start;
    column-gap: 1.25rem;
  }
  .afai-side .afai-year-group {
    max-width: 100%;
    margin-left: 0.25rem;
  }
  .afai-side .afai-year-group > .afai-grid {
    display: flex;
    flex-wrap: wrap;
  }
  .afai-side .afai-year-group > .afai-grid > li {
    width: 260px;
  }
  /* Past AFESP conferences and workshops: one collapsible archive, then a collapsible block per year. */
  .afai-archive {
    margin-top: 1rem;
  }
  .afai-archive > summary,
  .afai-year-group > summary {
    display: flex;
    align-items: center;
    gap: 0.55rem;
    padding: 0.4rem 0.25rem;
    font-weight: 700;
    cursor: pointer;
    list-style: none;
  }
  .afai-archive > summary {
    color: var(--afai-muted);
  }
  .afai-year-group > summary {
    color: var(--afai-a);
    border-bottom: 1px solid var(--afai-line);
  }
  .afai-archive > summary::-webkit-details-marker,
  .afai-year-group > summary::-webkit-details-marker {
    display: none;
  }
  .afai-archive > summary::before,
  .afai-year-group > summary::before {
    content: "▸";
    display: inline-block;
    transition: transform 0.2s ease;
  }
  .afai-archive[open] > summary::before,
  .afai-year-group[open] > summary::before {
    transform: rotate(90deg);
  }
  .afai-year-count {
    font-size: 0.75rem;
    font-weight: 600;
    padding: 0.05rem 0.5rem;
    border-radius: 999px;
    border: 1px solid currentColor;
  }
  .afai-year-group {
    margin: 0.3rem 0 0.8rem 1rem;
  }
  .afai-year-group > .afai-grid {
    margin-top: 0.75rem;
  }
  .afai-past .afai-card {
    opacity: 0.88;
  }
  .afai-recent .afai-card {
    opacity: 0.88;
  }
  .afai-recent .afai-card::before {
    background: var(--afai-line);
  }
  .afai-recent .afai-date {
    color: var(--afai-muted);
  }
  /* News timeline */
  .afai-news {
    list-style: none;
    padding: 0 0 0 1.4rem;
    margin: 0;
    border-left: 3px solid transparent;
    border-image: linear-gradient(var(--afai-a), var(--afai-b), var(--afai-c)) 1;
  }
  .afai-news li {
    position: relative;
    margin-bottom: 1.15rem;
  }
  .afai-news li::before {
    content: "";
    position: absolute;
    left: calc(-1.4rem - 8px);
    top: 0.35rem;
    width: 13px;
    height: 13px;
    border-radius: 50%;
    background: var(--global-bg-color, #fff);
    border: 3px solid var(--afai-b);
  }
  .afai-news .afai-ndate {
    font-size: 0.82rem;
    font-weight: 700;
    color: var(--afai-b);
  }
  .afai-news a.afai-ntitle {
    display: block;
    font-weight: 700;
    font-size: 1.02rem;
    color: var(--global-text-color);
  }
  .afai-news a.afai-ntitle:hover {
    color: var(--afai-a);
  }
  .afai-news .afai-nsrc {
    font-size: 0.82rem;
    color: var(--afai-muted);
  }
  .afai-news p {
    margin: 0.2rem 0 0;
    font-size: 0.92rem;
  }
  .afai-tag {
    display: inline-block;
    margin-left: 0.4rem;
    font-size: 0.68rem;
    font-weight: 800;
    letter-spacing: 0.05em;
    padding: 0.05rem 0.45rem;
    border-radius: 999px;
    background: #1f9d55;
    color: #fff;
    vertical-align: middle;
  }
  /* AFESP projects */
  .afai-proj {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 0.8rem;
  }
  .afai-proj a {
    display: block;
    padding: 0.8rem 0.95rem;
    border-radius: 12px;
    border: 1px solid var(--afai-line);
    border-left: 4px solid var(--afai-c);
    background: var(--afai-card);
    color: var(--global-text-color) !important;
    text-decoration: none !important;
    font-size: 0.92rem;
    line-height: 1.35;
    transition: transform 0.2s ease;
  }
  .afai-proj a:hover {
    transform: translateY(-2px);
  }
  .afai-proj small {
    display: block;
    margin-top: 0.35rem;
    color: var(--afai-muted);
  }
  /* Project cards with outputs (posters, papers, talks, data sets) get a highlight and a row of counts. */
  .afai-proj a.afai-proj-has-outputs {
    border-color: rgba(0, 137, 123, 0.45);
    border-left-color: var(--afai-c);
    background: linear-gradient(135deg, rgba(0, 137, 123, 0.08), transparent 70%), var(--afai-card);
    box-shadow: 0 4px 14px rgba(0, 137, 123, 0.12);
  }
  .afai-proj-outputs {
    display: flex;
    flex-wrap: wrap;
    gap: 0.3rem;
    margin-top: 0.55rem;
  }
  .afai-out {
    font-size: 0.72rem;
    font-weight: 700;
    padding: 0.08rem 0.5rem;
    border-radius: 999px;
    background: rgba(21, 101, 192, 0.1);
    color: var(--afai-a);
  }
  .afai-out.afai-out-poster {
    background: var(--afai-c);
    color: #fff;
  }
  /* Useful links */
  .afai-links {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    gap: 0.6rem;
  }
  .afai-links li {
    padding: 0.75rem 1rem;
    border-radius: 12px;
    border: 1px solid var(--afai-line);
    border-left: 4px solid var(--afai-b);
    background: var(--afai-card);
  }
  .afai-links a {
    display: block;
    font-weight: 700;
  }
  .afai-links span {
    display: block;
    font-size: 0.9rem;
    color: var(--afai-muted);
  }
  .afai-empty {
    color: var(--afai-muted);
    font-style: italic;
  }
  .afai-reveal {
    opacity: 0;
    transform: translateY(14px);
    transition:
      opacity 0.5s ease,
      transform 0.5s ease;
  }
  .afai-reveal.shown {
    opacity: 1;
    transform: none;
  }
  @media (prefers-reduced-motion: reduce) {
    .afai-reveal {
      opacity: 1;
      transform: none;
      transition: none;
    }
    .afai-soon.now {
      animation: none;
    }
  }
</style>

{% assign ai_events = site.data.ai.events | sort: "start" %}
{% assign ai_news = site.data.ai.news | sort: "date" | reverse %}

<!-- Class names here use the "afai" prefix, not "ai": the site loads the Academicons icon font, whose
     classes are "ai" and "ai-*" (e.g. .ai-archive draws an icon and .ai switches the font). -->
<div class="afai">
  <div class="afai-hero">
    <canvas aria-hidden="true"></canvas>
    <h2>AI in weather and climate science</h2>
    <p>
      Machine learning is changing how we observe, model and predict the Earth system. This page collects upcoming workshops,
      conferences and news on AI for weather and climate, and the AFESP projects working in this area.
    </p>
    <div class="afai-stats">
      <div class="afai-stat"><b data-stat="upcoming">–</b><span>upcoming events</span></div>
      <div class="afai-stat"><b>{{ ai_news | size }}</b><span>news stories</span></div>
      <div class="afai-stat"><b>{{ page.ai_projects | size }}</b><span>AFESP AI projects</span></div>
    </div>
    <div class="afai-next" hidden></div>
  </div>

{%- comment -%}
Each event card is built once; events with afesp: true go to the AFESP conferences and workshops section, the rest to
Upcoming workshops & conferences. The script below moves finished events to their archive.
{%- endcomment -%}
{%- assign afesp_cards = "" -%}
{%- assign other_cards = "" -%}
{%- for e in ai_events -%}
{% assign e_end = e.end | default: e.start %}
{%- capture card -%}
<li
        class="afai-reveal"
        data-start="{{ e.start | date: '%Y-%m-%d' }}"
        data-end="{{ e_end | date: '%Y-%m-%d' }}"
        data-kind="{{ e.kind }}"{% if e.past %} data-past="1"{% endif %}
      >
{%- assign e_external = e.url | slice: 0, 4 -%}
{%- if e.url -%}{%- assign e_tag = 'a' -%}{%- else -%}{%- assign e_tag = 'div' -%}{%- endif -%}
<{{ e_tag }}
class="afai-card{% if e.afesp %} afai-card-afesp{% endif %}"
{% if e.url %}
href="{% if e_external == 'http' %}{{ e.url }}{% else %}{{ e.url | relative_url }}{% endif %}"
{% endif %}
{% if e_external == 'http' %}
target="_blank" rel="noopener"
{% endif %} >
<div class="afai-top">
<span class="afai-date">
{%- if e.end and e.end != e.start -%}
{{ e.start | date: '%-d %b' }} – {{ e.end | date: '%-d %b %Y' }}
{%- else -%}
{{ e.start | date: '%-d %b %Y' }}
{%- endif -%}
</span>
<span>
{%- if e.afesp %}<span class="afai-tag">AFESP</span>{% endif -%}
<span class="afai-kind">{{ e.kind }}</span>
</span>
</div>
<div class="afai-title">{{ e.title }}</div>
<div class="afai-meta">{{ e.organiser }} · {{ e.location }}</div>
<div class="afai-sum">{{ e.summary }}</div>
</{{ e_tag }}>
</li>
{%- endcapture -%}
{%- if e.afesp -%}
{%- assign afesp_cards = afesp_cards | append: card -%}
{%- else -%}
{%- assign other_cards = other_cards | append: card -%}
{%- endif -%}
{%- endfor %}

  <!-- Below the banner: AFESP conferences and workshops in a full-width band with the cards side by side,
       then everything else below. -->
  <div class="afai-layout">
  <aside class="afai-side" aria-label="AFESP conferences and workshops">
  <h2 class="afai-h" id="afesp-events">AFESP conferences and workshops <span class="afai-count" data-count="afesp"></span></h2>
  <ul class="afai-grid afai-afesp-upcoming">
    {{ afesp_cards }}
  </ul>
  <p class="afai-empty" data-empty="afesp" hidden>No upcoming AFESP conferences or workshops at the moment.</p>
  <details class="afai-archive" hidden>
    <summary><span>Past AFESP conferences and workshops</span><span class="afai-year-count" data-count="afesp-past"></span></summary>
    <div class="afai-archive-years"></div>
  </details>
  </aside>
  <div class="afai-main">

  <h2 class="afai-h" id="upcoming">Upcoming workshops &amp; conferences <span class="afai-count" data-count="upcoming"></span></h2>
  <div class="afai-chips" role="group" aria-label="Filter events by type">
    <button type="button" class="afai-chip active" data-kind="all">All</button>
    <button type="button" class="afai-chip" data-kind="Workshop">Workshops</button>
    <button type="button" class="afai-chip" data-kind="Conference">Conferences</button>
    <button type="button" class="afai-chip" data-kind="Webinar">Webinars &amp; seminars</button>
  </div>
  <ul class="afai-grid afai-upcoming">
    {{ other_cards }}
  </ul>
  <p class="afai-empty" data-empty="upcoming" hidden>No upcoming events listed yet.</p>

  <h2 class="afai-h" id="news">News</h2>
  <ul class="afai-news">
    {% for n in ai_news %}
      <li class="afai-reveal">
        <span class="afai-ndate">{{ n.date | date: '%-d %B %Y' }}</span>
        {%- if n.afesp %}<span class="afai-tag">AFESP</span>{% endif %}
        <a class="afai-ntitle" href="{{ n.url }}" target="_blank" rel="noopener">{{ n.title }}</a>
        <span class="afai-nsrc">{{ n.source }}</span>
        <p>{{ n.summary }}</p>
      </li>
    {% endfor %}
  </ul>

  <h2 class="afai-h" id="afesp-ai">AI in AFESP</h2>
  <p>AFESP-funded projects that use or develop AI and machine learning:</p>
  <div class="afai-proj">
    {% for item in page.ai_projects %}
      {% assign proj_path = "_projects/" | append: item.file | append: ".md" %}
      {% assign proj = site.projects | where: "relative_path", proj_path | first %}
      {% if proj %}
        {%- comment -%}
          Count the outputs listed on the project page: posters ("Poster (PDF)" links), talk slides
          ("slides (PDF)" links), data sets (Zenodo DOIs) and papers (other DOIs).
        {%- endcomment -%}
        {%- assign n_posters = proj.content | split: "Poster (PDF)" | size | minus: 1 -%}
        {%- assign n_slides = proj.content | split: "slides (PDF)" | size | minus: 1 -%}
        {%- assign n_data = proj.content | split: "doi.org/10.5281/zenodo" | size | minus: 1 -%}
        {%- assign n_dois = proj.content | split: "doi.org/" | size | minus: 1 -%}
        {%- assign n_papers = n_dois | minus: n_data -%}
        {%- assign n_outputs = n_posters | plus: n_slides | plus: n_dois -%}
        <a href="{{ proj.url | relative_url }}" class="afai-reveal{% if n_outputs > 0 %} afai-proj-has-outputs{% endif %}">
          {{ proj.title }}
          {% if item.student %}
            <small>PhD project · {{ item.student }}</small>
          {% else %}
            <small>{{ proj.category | capitalize }}</small>
          {% endif %}
          {%- if n_outputs > 0 %}
            <span class="afai-proj-outputs">
              {%- if n_posters > 0 %}<span class="afai-out afai-out-poster">{{ n_posters }} poster{% if n_posters > 1 %}s{% endif %}</span>{% endif -%}
              {%- if n_papers > 0 %}<span class="afai-out">{{ n_papers }} paper{% if n_papers > 1 %}s{% endif %}</span>{% endif -%}
              {%- if n_slides > 0 %}<span class="afai-out">{{ n_slides }} talk{% if n_slides > 1 %}s{% endif %}</span>{% endif -%}
              {%- if n_data > 0 %}<span class="afai-out">{{ n_data }} data set{% if n_data > 1 %}s{% endif %}</span>{% endif -%}
            </span>
          {%- endif %}
        </a>
      {% endif %}
    {% endfor %}
  </div>

  <h2 class="afai-h" id="useful-links">Useful links</h2>
  <ul class="afai-links">
    {% for l in site.data.ai.links %}
      <li class="afai-reveal">
        <a href="{{ l.url }}" target="_blank" rel="noopener">{{ l.title }}</a>
        <span>{{ l.summary }}</span>
      </li>
    {% endfor %}
  </ul>
  </div>
  </div>
</div>

<script>
  document.addEventListener("DOMContentLoaded", () => {
    const root = document.querySelector(".afai");
    if (!root) return;
    const upcoming = root.querySelector(".afai-upcoming");
    const today = new Date();
    today.setHours(0, 0, 0, 0);
    const day = 86400000;
    const parse = (s) => {
      const [y, m, d] = s.split("-").map(Number);
      return new Date(y, m - 1, d);
    };

    // Remove finished events and label the upcoming ones with a countdown.
    const items = Array.from(upcoming.children);
    items.filter((li) => parse(li.dataset.end) < today).forEach((li) => li.remove());

    // AFESP conferences and workshops: finished ones go into the collapsible "Past AFESP conferences and workshops" archive, grouped into
    // collapsible years (newest first; only the newest year starts open).
    const afesp = root.querySelector(".afai-afesp-upcoming");
    const archive = root.querySelector(".afai-archive");
    const pastAfesp = Array.from(afesp.children).filter((li) => li.dataset.past === "1" || parse(li.dataset.end) < today);
    if (pastAfesp.length) {
      const byYear = new Map();
      pastAfesp
        .sort((a, b) => parse(b.dataset.end) - parse(a.dataset.end))
        .forEach((li) => {
          const y = li.dataset.end.slice(0, 4);
          if (!byYear.has(y)) byYear.set(y, []);
          byYear.get(y).push(li);
        });
      const years = archive.querySelector(".afai-archive-years");
      Array.from(byYear.keys())
        .sort((a, b) => Number(b) - Number(a))
        .forEach((y, i) => {
          const det = document.createElement("details");
          det.className = "afai-year-group";
          det.open = i === 0;
          const sum = document.createElement("summary");
          sum.innerHTML = `<span class="afai-year-label"></span><span class="afai-year-count"></span>`;
          sum.querySelector(".afai-year-label").textContent = y;
          sum.querySelector(".afai-year-count").textContent = byYear.get(y).length;
          const ul = document.createElement("ul");
          ul.className = "afai-grid afai-past";
          byYear.get(y).forEach((li) => ul.appendChild(li));
          det.append(sum, ul);
          years.appendChild(det);
        });
      archive.querySelector('[data-count="afesp-past"]').textContent = pastAfesp.length;
      archive.hidden = false;
    }
    root.querySelector('[data-count="afesp"]').textContent = afesp.children.length;
    root.querySelector('[data-empty="afesp"]').hidden = afesp.children.length > 0;

    let next = null;
    [...afesp.children, ...upcoming.children]
      .sort((a, b) => parse(a.dataset.start) - parse(b.dataset.start))
      .forEach((li) => {
      const start = parse(li.dataset.start);
      const days = Math.round((start - today) / day);
      const badge = document.createElement("span");
      badge.className = "afai-soon";
      if (days <= 0) {
        badge.textContent = "Happening now";
        badge.classList.add("now");
      } else if (days === 1) {
        badge.textContent = "Tomorrow";
      } else if (days < 60) {
        badge.textContent = `In ${days} days`;
      } else {
        badge.textContent = `In ${Math.round(days / 30)} months`;
      }
      li.querySelector(".afai-card").appendChild(badge);
      if (!next) next = { li, days };
    });

    const counts = () => {
      const visible = (list) => Array.from(list.children).filter((li) => !li.hidden).length;
      root.querySelector('[data-count="upcoming"]').textContent = visible(upcoming);
      root.querySelector('[data-empty="upcoming"]').hidden = visible(upcoming) > 0;
    };
    counts();

    // Count-up for the number of upcoming events, and a "next up" line in the banner.
    const stat = root.querySelector('[data-stat="upcoming"]');
    const total = upcoming.children.length + afesp.children.length;
    const reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    if (reduce) {
      stat.textContent = total;
    } else {
      const t0 = performance.now();
      const step = (now) => {
        const k = Math.min(1, (now - t0) / 900);
        stat.textContent = Math.round(total * (1 - Math.pow(1 - k, 3)));
        if (k < 1) requestAnimationFrame(step);
      };
      requestAnimationFrame(step);
    }
    if (next) {
      const box = root.querySelector(".afai-next");
      const title = next.li.querySelector(".afai-title").textContent;
      const link = next.li.querySelector("a.afai-card");
      const when = next.days <= 0 ? "happening now" : next.days === 1 ? "tomorrow" : `in ${next.days} days`;
      // Events without a url have no link; show the title as plain text.
      box.innerHTML = link ? `Next up, ${when}: <a></a>` : `Next up, ${when}: <b></b>`;
      const out = box.querySelector(link ? "a" : "b");
      out.textContent = title;
      if (link) {
        out.href = link.href;
        if (link.target) {
          out.target = link.target;
          out.rel = "noopener";
        }
      }
      box.hidden = false;
    }

    // Filter chips (apply to the upcoming events).
    root.querySelectorAll(".afai-chip").forEach((chip) =>
      chip.addEventListener("click", () => {
        root.querySelectorAll(".afai-chip").forEach((c) => c.classList.toggle("active", c === chip));
        const kind = chip.dataset.kind;
        root.querySelectorAll(".afai-upcoming > li").forEach((li) => {
          const k = li.dataset.kind;
          li.hidden = !(kind === "all" || k === kind || (kind === "Webinar" && k === "Seminar"));
        });
        counts();
      }),
    );

    // Fade cards in as they scroll into view.
    const reveal = root.querySelectorAll(".afai-reveal");
    if (reduce || !("IntersectionObserver" in window)) {
      reveal.forEach((el) => el.classList.add("shown"));
    } else {
      const io = new IntersectionObserver(
        (entries) =>
          entries.forEach((en) => {
            if (en.isIntersecting) {
              en.target.classList.add("shown");
              io.unobserve(en.target);
            }
          }),
        { rootMargin: "0px 0px -30px 0px" },
      );
      reveal.forEach((el) => io.observe(el));
    }

    // A slowly drifting network of nodes in the banner.
    const canvas = root.querySelector(".afai-hero canvas");
    const ctx = canvas.getContext && canvas.getContext("2d");
    if (!ctx) return;
    let w, h, nodes;
    const setup = () => {
      const r = canvas.getBoundingClientRect();
      w = canvas.width = r.width * devicePixelRatio;
      h = canvas.height = r.height * devicePixelRatio;
      const n = Math.max(18, Math.round((r.width * r.height) / 9000));
      nodes = Array.from({ length: n }, () => ({
        x: Math.random() * w,
        y: Math.random() * h,
        vx: (Math.random() - 0.5) * 0.35 * devicePixelRatio,
        vy: (Math.random() - 0.5) * 0.35 * devicePixelRatio,
      }));
    };
    const draw = () => {
      ctx.clearRect(0, 0, w, h);
      const link = 120 * devicePixelRatio;
      nodes.forEach((a, i) => {
        for (let j = i + 1; j < nodes.length; j++) {
          const b = nodes[j];
          const d = Math.hypot(a.x - b.x, a.y - b.y);
          if (d < link) {
            ctx.strokeStyle = `rgba(255,255,255,${0.35 * (1 - d / link)})`;
            ctx.lineWidth = devicePixelRatio;
            ctx.beginPath();
            ctx.moveTo(a.x, a.y);
            ctx.lineTo(b.x, b.y);
            ctx.stroke();
          }
        }
      });
      ctx.fillStyle = "rgba(255,255,255,0.85)";
      nodes.forEach((p) => {
        ctx.beginPath();
        ctx.arc(p.x, p.y, 2.2 * devicePixelRatio, 0, Math.PI * 2);
        ctx.fill();
      });
    };
    const tick = () => {
      nodes.forEach((p) => {
        p.x += p.vx;
        p.y += p.vy;
        if (p.x < 0 || p.x > w) p.vx *= -1;
        if (p.y < 0 || p.y > h) p.vy *= -1;
      });
      draw();
      requestAnimationFrame(tick);
    };
    setup();
    window.addEventListener("resize", setup);
    if (reduce) draw();
    else tick();
  });
</script>

<div class="social">
  <div class="contact-note">
    <a href="mailto:afesp-rse@reading.ac.uk">afesp-rse@reading.ac.uk</a>,
    <a href="mailto:s.ahmadi@reading.ac.uk">s.ahmadi@reading.ac.uk</a>,
    <a href="mailto:j.kukulies@reading.ac.uk">j.kukulies@reading.ac.uk</a>,
    <a href="mailto:mark.muetzelfeldt@reading.ac.uk">mark.muetzelfeldt@reading.ac.uk</a>,
    <a href="mailto:c.egan@reading.ac.uk">c.egan@reading.ac.uk</a>
  </div>
</div>
