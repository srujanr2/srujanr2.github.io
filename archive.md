---
layout: page
title: Posts
---

<ol>
<h2>Blog Posts and Notes:</h2>
<ul>
    {% for post in site.posts %}   
      <li><a href="{{ post.url }}">{{ post.date | date: "%B %Y" }} - {{ post.title }}</a></li>
    {% endfor %}
</ul>

<h2>Problem Solving Journal:</h2>
<ul>
    {% for problem in site.problems %}   
      <li><a href="{{ problem.url }}">{{ problem.date | date: "%D" }} - {{ problem.title }}</a></li>
    {% endfor %}
</ul>
</ol>
