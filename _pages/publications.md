---
layout: page
permalink: /publications/
title: Publications
description: publications by categories in reversed chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

<div class="alert alert-secondary mt-3" role="alert">
  PDFs linked below are the author's version of each work, provided for personal, non-commercial use only and not for redistribution. Please refer to the DOI link for the version of record.
</div>

{% include bib_search.liquid %}

{% include slide_rule.liquid source="publications" caption="Hover over a paper to move the cursor to its year." %}

{% include publications_by_type.liquid jump=true %}
