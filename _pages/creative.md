---
layout: page
title: creative work
permalink: /creative/
nav: false
---

{% assign works = site.creative | sort: 'date' | reverse %}
{% for work in works %}

## [{{ work.title }}]({{ work.redirect | default: work.url | relative_url }})

{{ work.description }}

{% endfor %}
