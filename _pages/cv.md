---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Work experience
======
* 2026–present: Computational Scientist
  * Los Alamos National Laboratory
* 2014–2026: Computational Scientist
  * Oak Ridge National Laboratory
  
Service and leadership
======
* Contributor to the [ISO C++ standards committee (WG21)](https://isocpp.org/std/the-committee) since 2018. Co-author of [`std::mdspan`]({{ base_path }}/wg21/p0009) (C++23) and the [`std::linalg` BLAS interface]({{ base_path }}/wg21/p1673) (C++26).
* [High Performance Software Foundation (HPSF)](https://hpsf.io/about/): Governing Board member and elected Chair of the Technical Advisory Council.
* Led the development and launch of the [CppCon Scientific Computing Track](https://cppcon.org/scientific-computing-track/), serving as Chair since 2022.

Skills
======
* Computer Programming
  * C++: expert
* Software Development
  * 15 years of contribution to open-source software for science
* Languages
  * English and German: fluent
  * French: native

Education
======
* Ph.D in Nuclear Engineering, Texas A&M University, USA, 2014
* M.S. in Physics, Karlsruhe Institute of Technology, Germany, 2010
* M.Eng. in Physics Engineering, Grenoble Institute of Technology, France, 2009

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
