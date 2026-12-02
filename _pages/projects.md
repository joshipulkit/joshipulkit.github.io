---
layout: page
title: Research Interests
permalink: /research/
description: The questions I work on and why they matter.
nav: true
nav_title: Research
nav_order: 1
---

I work on how electrons in molecules and materials respond when they are disturbed, whether by light, by an electric field, by an extra electron, or by a molecule next door. Colour and chemical reactivity both follow from that response, so if we can calculate it reliably we can say a good deal about a material before anyone makes it.

I am a theorist, and what I contribute is methods and the software that runs them. I work on these problems partly because they are hard and interesting. I also want the calculations to be of use to the people who design new materials and medicines, and they will be only if those people can trust the numbers. Most of what follows is about earning that trust at the system sizes laboratories work with.

{% assign sorted_projects = site.projects | sort: "importance" %}

<div class="research-list">
  {% for project in sorted_projects %}
    {% assign row_side = "right" %}
    {% assign row_mod = forloop.index0 | modulo: 2 %}
    {% if row_mod == 1 %}{% assign row_side = "left" %}{% endif %}

    <hr class="research-row__sep">

    <section class="research-row clearfix reveal" id="{{ project.svg_id | default: project.title | slugify }}">
      <div class="research-row__media research-row__media--{{ row_side }}">
        {% case project.svg_id %}
          {% when "light" %}{% include svg/light.liquid %}
          {% when "nano" %}{% include svg/nano.liquid %}
          {% when "nir" %}{% include svg/nir.liquid %}
          {% when "methods" %}{% include svg/methods.liquid %}
        {% endcase %}
      </div>

      <h2 class="research-row__title">{{ project.title }}</h2>
      {% if project.description %}
        <p class="research-row__desc">{{ project.description }}</p>
      {% endif %}
      <div class="research-row__body">
        {{ project.content | markdownify }}
      </div>
    </section>

{% endfor %}

</div>

<hr class="research-row__sep">

I do not do experiments myself. If you measure spectra, electron attachment or the properties of nanoparticles and think a calculation might help, please [write to me](mailto:pulkit.joshi@uni-jena.de).
