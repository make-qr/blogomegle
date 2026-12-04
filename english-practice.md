---
layout: default
title: English practice
permalink: /english-practice/
full_width: true
page_kind: archive
excerpt: Ten English words a day, then a short conversation that uses those words.
pillar: english-practice
---

<section class="archive-header">
  <h1>English practice</h1>
  <p class="archive-lead">Learn 10 words. Then read a short conversation that uses them. One day at a time. This is practice, not a certificate, and a chat does not come with a teacher or a native speaker.</p>
</section>

{% include category-pills.html active='english-practice' %}

<section class="home-section archive-listing">
  <div class="post-card-grid">
    {% for post in site.posts %}
      {% if post.pillar == 'english-practice' %}
        {% include post-card.html post=post %}
      {% endif %}
    {% endfor %}
  </div>
</section>
