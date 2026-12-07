---
layout: page
title: Blog
permalink: /blog/
---

{% assign blog_posts = site.posts | where_exp: "post", "post.url contains '/blog/'" %}
{% if blog_posts.size > 0 %}
<ul class="post-list">
  {% for post in blog_posts %}
  <li>
    <span class="post-meta">{{ post.date | date: "%B %-d, %Y" }}</span>
    <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
    <p><a href="{{ post.url | relative_url }}">Read the post</a></p>
  </li>
  {% endfor %}
</ul>
{% else %}
<p>There are no posts here yet.</p>
{% endif %}
