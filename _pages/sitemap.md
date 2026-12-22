---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

Everything on the site. For you robots out there, there's an [XML version]({{ base_path }}/sitemap.xml) for digesting as well.

## Pages

{% assign pages = site.pages | where_exp: "p", "p.title" | sort: "title" %}
{% for p in pages %}{% unless p.sitemap == false or p.url == page.url %}
- [{{ p.title }}]({{ base_path }}{{ p.url }}){% endunless %}{% endfor %}

## Portfolio

{% for p in site.portfolio reversed %}
- [{{ p.title }}]({{ base_path }}{{ p.url }}){% endfor %}

## Posts

{% for p in site.posts %}
- [{{ p.title }}]({{ base_path }}{{ p.url }}){% endfor %}
