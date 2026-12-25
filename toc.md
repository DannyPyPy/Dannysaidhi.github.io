---
layout: page
title: Table of Contents
permalink: /toc/
---

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ day1.url }}">{{ day1.title }}</a> 
      <span>- {{ post.date | date: "%B %d, %Y" }}</span>
    </li>
  {% endfor %}
</ul>
