---
layout: profile
title: "Selected Projects"
permalink: /projects/
excerpt: "Collaborative research in agricultural decision-making, public health, geospatial AI and cultural heritage."
author_profile: false
---

These projects connect AI research with questions faced by public institutions and research partners. Each entry describes the collaboration, available outputs and the limits of the evidence so far.

<nav class="profile-sections" aria-label="Projects on this page">
  <ul>
    {% for project in site.data.projects %}
    <li><a href="#{{ project.id }}">{{ project.title | escape }}</a></li>
    {% endfor %}
  </ul>
</nav>

{% include project-cards.html detailed=true %}

More research on land-use mapping, irrigation and trustworthy AI appears in my [publications]({{ site.baseurl }}/publications/).
