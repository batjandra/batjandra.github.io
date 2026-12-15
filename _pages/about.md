---
layout: research
permalink: /
title: "About"
header:
  image: aaron-neutral.jpg
redirect_from:
  - /about/
  - /about.html
---

<section class="intro" aria-labelledby="name">
  <h1 id="name">{{ site.author.name }}</h1>
  <img class="portrait" src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" width="800" height="800" alt="Portrait of {{ site.author.name }}">
  <div class="bio">
    <p>I’m an AI researcher in London. My interests span pretraining and continual learning.</p>
    <p>Previously, I was at <a href="https://deepmind.google/">Google DeepMind</a> as a Senior Research Engineer, where I led one of the major modelling streams for <span>Gemini pretraining</span> and did some work on continual learning and information propagation theory. I’m currently on garden leave.</p>
    <p>In the next several months, I’ll be joining <a href="https://elevenlabs.io/">ElevenLabs</a> to take part in leading their pretraining efforts.</p>
    <nav class="contact" aria-label="Contact and profiles">
      <a href="mailto:{{ site.author.email }}">{% include icon.html name="mail" %} Email</a>
      <a href="{{ site.author.googlescholar | escape }}">{% include icon.html name="scholar" %} Google Scholar</a>
      <a href="https://github.com/{{ site.author.github }}">{% include icon.html name="github" %} GitHub</a>
    </nav>
  </div>
</section>

<section class="background" aria-labelledby="background">
  <h2 id="background">Background</h2>
  <div>
    <p>I completed my MSc in Advanced Computer Science at Oxford, where I worked with <a href="https://www.cs.ox.ac.uk/people/yarin.gal/website/">Yarin Gal</a> in <a href="https://oatml.cs.ox.ac.uk/">OATML</a> on uncertainty in language models and with <a href="https://www.cs.ox.ac.uk/people/michael.bronstein/">Michael Bronstein</a> on temporal graph learning. Before that, I graduated as valedictorian of my cohort at Cambridge.</p>
    <p>I’ve held research positions at Oxford, Cambridge, Mila and EMBL-EBI.</p>
  </div>
</section>

<section class="selected" aria-labelledby="selected-publications">
  <div class="section-heading">
    <h2 id="selected-publications">Selected publications</h2>
    <a class="direction" href="{{ '/publications/' | relative_url }}">All publications {% include icon.html name="right" %}</a>
  </div>
  {% assign selected = site.publications | where_exp: "paper", "paper.selected_order != nil" | sort: "selected_order" %}
  {% for paper in selected %}
    {% include publication-card.html paper=paper compact=true %}
  {% endfor %}
</section>

{% include figure-viewer.html %}
