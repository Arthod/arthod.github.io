---
layout: page
permalink: /publications/
title: Publications
#description: publications by categories in reversed chronological order.
nav: true
nav_order: 2

_styles: |
  @media (max-width: 575.98px) {
    .publications .abbr {
      max-width: 160px;
      margin-left: auto;
      margin-right: auto;
    }
  }
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
