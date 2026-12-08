---
layout: default
title: News
permalink: /blog/
---

<h1 class="mm-hero-title">News</h1>
<div class="mm-rule"></div>

<style>
  .mm-news-list { display: grid; gap: 1rem; margin-top: 1.5rem; }
  .mm-news-list .mm-news-item { padding: 1.25rem 1.5rem; }
  .mm-news-list .mm-news-heading { display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 0.35rem 1rem; margin-bottom: 0.65rem; }
  .mm-news-list h2 { margin: 0; padding: 0; border: 0; font-size: 1.15rem; line-height: 1.4; }
  .mm-news-list p { margin: 0 0 0.7rem; line-height: 1.65; }
  .mm-news-list p:last-child { margin-bottom: 0; }
  .mm-news-list .mm-news-year { white-space: nowrap; }
  .mm-news-list .mm-news-poster { display: grid; grid-template-columns: minmax(0, 1fr) minmax(11rem, 15rem); align-items: center; gap: 1.25rem; }
  .mm-news-list .mm-news-poster > * { min-width: 0; }
  .mm-news-list .mm-news-thumbnail { display: block; border: 1px solid #d9dfe6; border-radius: 6px; overflow: hidden; }
  .mm-news-list .mm-news-thumbnail img { display: block; width: 100%; height: auto; }
  .mm-news-list .mm-news-poster-link { display: inline-block; font-weight: 600; text-underline-offset: 0.2em; }
  .mm-news-list a:focus-visible { outline: 2px solid currentColor; outline-offset: 4px; }
  @media (max-width: 640px) {
    .mm-news-list .mm-news-item { padding: 1rem; }
    .mm-news-list .mm-news-poster { grid-template-columns: minmax(0, 1fr); }
    .mm-news-list .mm-news-thumbnail { max-width: 24rem; }
  }
</style>

<div class="mm-news-list">
  <article class="mm-card mm-news-item" aria-labelledby="mm-news-cseb">
    <div class="mm-news-heading">
      <h2 id="mm-news-cseb">CSEB Early Career Researcher Abstract Award</h2>
      <span class="mm-small mm-news-year">2026</span>
    </div>
    <p>
      I’m delighted to have received the Early Career Researcher Abstract Award (Epidemiology)
      at the 2026 <a href="https://www.linkedin.com/company/cseb-sceb/">CSEB</a> Conference
      for our work, <em>Machine Learning Approaches Identify Distinct Early-Life Exposure
      Profiles in Canadian Children: An Analysis of the CHILD Cohort Study.</em>
    </p>
    <p class="mm-small">
      Many thanks to <a href="https://www.linkedin.com/in/zihang-lu-55416456/">Dr. Zihang Lu</a>
      and all collaborators for their mentorship and support.
    </p>
  </article>

  <article class="mm-card mm-news-item" aria-labelledby="mm-news-ai4ph">
    <div class="mm-news-heading">
      <h2 id="mm-news-ai4ph">Poster presentation at AI4PH 2026</h2>
      <span class="mm-small mm-news-year">Montréal · 2026</span>
    </div>
    <div class="mm-news-poster">
      <div>
        <p>I presented our CHILD Cohort Study research at AI4PH 2026 in Montréal.</p>
        <p class="mm-small"><em>Multimodal machine learning approaches identify distinct early life exposome profiles in Canadian children: An analysis of the CHILD Cohort study.</em></p>
        <p>
          <a class="mm-news-poster-link" href="{{ '/assets/posters/AI4PH_2026_Montreal_Mukherjee.pdf' | relative_url }}" target="_blank" rel="noopener">View poster (PDF)</a>
        </p>
      </div>
      <a class="mm-news-thumbnail" href="{{ '/assets/posters/AI4PH_2026_Montreal_Mukherjee.pdf' | relative_url }}" target="_blank" rel="noopener" aria-label="Open the AI4PH 2026 poster PDF in a new tab">
        <img src="{{ '/assets/images/AI4PH_2026_Montreal_poster_preview.jpg' | relative_url }}" alt="Preview of the CHILD Cohort Study poster presented at AI4PH 2026" width="1200" height="720" loading="lazy">
      </a>
    </div>
  </article>

  {% for post in site.posts %}
  <article class="mm-card mm-news-item">
    <div class="mm-news-heading">
      <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
      <span class="mm-small mm-news-year">{{ post.date | date: "%Y-%m-%d" }}</span>
    </div>
    {% if post.excerpt %}
    <p class="mm-small">{{ post.excerpt | strip_html | truncate: 180 | escape }}</p>
    {% endif %}
  </article>
  {% endfor %}
</div>
