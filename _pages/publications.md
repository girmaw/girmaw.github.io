---
layout: archive
title: "Selected Publications"
permalink: /publications/
author_profile: true
---

**For my up-to-date publication list, visit [Google Scholar](https://scholar.google.com/citations?user=ZWfuPHUAAAAJ&hl=en&sortby=pubdate).** This page contains a curated selection. Articles are also available on my [Microsoft Research page](https://www.microsoft.com/en-us/research/people/gtadesse/publications/).

{% include base_path %}

{% assign publications_by_date = site.publications | sort: "date" | reverse %}
{% for post in publications_by_date %}
  {% include archive-single.html %}
{% endfor %}
