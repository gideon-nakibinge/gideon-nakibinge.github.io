---
title: Blog
eyebrow: Blog
heading: Notes &amp; essays
lede: Writing on privacy-preserving machine learning, statistics, optimization and data science in practice.
permalink: /blog/
description: Blog posts by Gideon Nakibinge on privacy-preserving machine learning, statistics and data science.
---
<div class="content"><div class="wrap wrap-narrow">
{% if site.posts.size > 0 %}
<ol class="post-list">
  {% for post in site.posts %}
  <li>
    <time class="post-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%-d %b %Y" }}</time>
    <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    <p>{{ post.description | default: post.excerpt | strip_html | truncatewords: 40 }}</p>
  </li>
  {% endfor %}
</ol>
{% else %}
<p class="muted">Posts are on their way.</p>
{% endif %}
<p class="small muted feed-note">{% include icon.html name="rss" %} Follow new posts with the <a href="{{ '/feed.xml' | relative_url }}">RSS feed</a>.</p>
</div></div>
