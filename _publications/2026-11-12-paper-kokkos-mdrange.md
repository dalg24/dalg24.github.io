---
title: "Performance Improvement of Multi-Dimensional Parallel Loops in Kokkos"
collection: publications
category: conferences
permalink: /publication/2026-11-12-paper-kokkos-mdrange
date: 2026-11-12
venue: "SC '26: Proceedings of the Workshops of the International Conference for High Performance Computing, Networking, Storage and Analysis"
paperurl: 'https://dalg24.github.io/files/2026-paper-sc-p3hpc-kokkos-mdrange.pdf'
citation: "Taberner et al. (2026). &quot;Performance Improvement of Multi-Dimensional Parallel Loops in Kokkos.&quot; <i>SC '26: Workshops of the International Conference for High Performance Computing, Networking, Storage and Analysis</i>. Pages 378-392."
---

DOI Bookmark: [10.1109/SCW72768.2026.00085](https://doi.org/10.1109/SCW72768.2026.00085)

This paper describes the redesign of `MDRangePolicy`, the Kokkos Core
abstraction for tightly nested multi-dimensional parallel loops, which improves
performance on both GPU and CPU backends as of Kokkos 5.2.

# Abstract:
This paper presents performance improvements for tightly nested
multi-dimensional parallelism in the Kokkos library. We show how this can be
implemented for GPU and CPU backends, which leads to improved performance and
code maintainability. A widely used library like Kokkos needs to be updated in
a manner that is friendly to the users and the developers. Using various
benchmarks, we show how our work enables Kokkos users to write
performance-portable code in a productive manner.
