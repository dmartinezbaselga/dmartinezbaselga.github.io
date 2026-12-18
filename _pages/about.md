---
permalink: /
title: "Diego Martinez-Baselga"
excerpt: "Assistant Professor at University of Zaragoza."
author_profile: true
redirect_from:
  - /about/
---

## Assistant Professor, University of Zaragoza

I received the PhD. Degree in Computer Science and Systems Engineering from the Universidad de Zaragoza in 2026, supervised by Prof. Luis Riazuelo and Prof. Luis Montano. I visited Prof. Javier Alonso-Mora at TU Delft in 2023, and Prof. Jana Tumova at KTH in 2025. I was a postdoctoral researcher at the Autonomous Multi-Robots Lab, TU Delft, from November 2025 to September 2026. Now, I am assistant professor at University of Zaragoza. I belong to the Scene Understanding and Robotics (SUR) Lab and to the Robotics, Perception and Learning group (Ropert). My research interests are robotic navigation, robot learning, and multi-robot systems. I currently serve as associate editor in IEEE Robotics and Automation Letters.

## Research topics

<div class="research-themes">
{% for theme in site.data.research.themes %}
  <section class="research-theme">
    <h3>{{ theme.title }}</h3>
    <p>{{ theme.description }}</p>
  </section>
{% endfor %}
</div>

## Connect

- [Google Scholar]({{ site.author.googlescholar }})
- [ORCID]({{ site.author.orcid }})
- [GitHub](https://github.com/{{ site.author.github }})
- [Email](mailto:{{ site.author.email }})
