---
layout: profile
title: "Selected Projects"
permalink: /projects/
excerpt: "AI tools and collaborative projects in agriculture, public health, disaster response and cultural heritage."
author_profile: false
---

I work with partners to build and evaluate AI tools for practical decisions. The projects below cover agriculture, public health, disaster response and cultural heritage monitoring.

<nav class="profile-sections" aria-label="Projects on this page">
  <ul>
    {% for project in site.data.projects %}
    <li><a href="#{{ project.id }}">{{ project.title | escape }}</a></li>
    {% endfor %}
  </ul>
</nav>

{% include project-cards.html detailed=true %}

For related work on land-use mapping, irrigation and trustworthy AI, see my [publications]({{ site.baseurl }}/publications/).
