---
layout: page
permalink: /publications/
title: publications
description: publications in reverse chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<!-- Topic filter: topics are set per entry with `topics = {...}` in papers.bib -->
<div class="topic-filter" role="group" aria-label="Filter publications by topic">
  <button type="button" class="btn btn-sm z-depth-0 active" data-topic="all">All</button>
  <button type="button" class="btn btn-sm z-depth-0" data-topic="driving">Autonomous Driving</button>
  <button type="button" class="btn btn-sm z-depth-0" data-topic="monitoring">Misbehaviour Prediction</button>
  <button type="button" class="btn btn-sm z-depth-0" data-topic="dl">Deep Learning Testing</button>
  <button type="button" class="btn btn-sm z-depth-0" data-topic="llm">LLMs &amp; Foundation Models</button>
  <button type="button" class="btn btn-sm z-depth-0" data-topic="web">Web Testing</button>
  <button type="button" class="btn btn-sm z-depth-0" data-topic="studies">Empirical Studies</button>
</div>

<style>
  .topic-filter { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-bottom: 1.5rem; }
  .topic-filter .btn {
    border: 1px solid var(--global-divider-color);
    border-radius: 999px;
    color: var(--global-text-color);
    background: transparent;
    padding: 0.3rem 0.9rem;
    font-size: 0.95rem;
    text-transform: none;
  }
  .topic-filter .btn:hover { border-color: var(--global-theme-color); color: var(--global-theme-color); }
  .topic-filter .btn.active {
    background: var(--global-theme-color);
    border-color: var(--global-theme-color);
    color: var(--global-bg-color);
  }
  .publications .topic-hidden { display: none !important; }
</style>

<script>
  document.addEventListener("DOMContentLoaded", function () {
    const buttons = document.querySelectorAll(".topic-filter .btn");
    const apply = function (topic) {
      buttons.forEach((b) => b.classList.toggle("active", b.dataset.topic === topic));
      document.querySelectorAll(".publications ol.bibliography > li").forEach(function (li) {
        const row = li.querySelector("[data-topics]");
        const topics = row ? row.dataset.topics.split(",").map((t) => t.trim()) : [];
        li.classList.toggle("topic-hidden", topic !== "all" && !topics.includes(topic));
      });
      // hide year headings whose list has no visible papers
      document.querySelectorAll(".publications h2.bibliography").forEach(function (h) {
        const ol = h.nextElementSibling;
        if (!ol || !ol.matches("ol.bibliography")) return;
        const empty = ol.querySelectorAll(":scope > li:not(.topic-hidden)").length === 0;
        h.classList.toggle("topic-hidden", empty);
        ol.classList.toggle("topic-hidden", empty);
      });
    };
    buttons.forEach((b) => b.addEventListener("click", () => {
      apply(b.dataset.topic);
      try { history.replaceState(null, "", b.dataset.topic === "all" ? location.pathname : "#" + b.dataset.topic); } catch (e) {}
    }));
    const initial = location.hash.slice(1);
    if (initial && document.querySelector('.topic-filter .btn[data-topic="' + initial + '"]')) apply(initial);
  });
</script>

<div class="publications">

{% bibliography %}

</div>
