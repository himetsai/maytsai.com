---
layout: default
title: Travel
permalink: /travel/
---

<h1>Travel</h1>

<p>
  Places, photographs, and stories collected along the way.
</p>

{% if site.categories.travel %}

  <div class="post-list">

    {% for post in site.categories.travel %}

      <article class="post-list-item">

        <p class="post-meta">
          {% if post.location %}
            {{ post.location }} ·
          {% endif %}

          {{ post.date | date: "%d %B %Y" }}
        </p>

        <h2>
          <a href="{{ post.url | relative_url }}">
            {{ post.title }}
          </a>
        </h2>

        {% if post.description %}
          <p>{{ post.description }}</p>
        {% endif %}

      </article>

    {% endfor %}

  </div>

{% else %}

  <p>No travel stories yet — this is where they’ll appear.</p>

{% endif %}
