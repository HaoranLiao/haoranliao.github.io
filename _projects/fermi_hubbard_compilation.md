---
layout: page
title: Optimal 1D Fermi-Hubbard Compilation
description: Novel pair-interleaved ordering that is optimal on heavy-hex topology and optimal for 1D FH + spin-flip terms on arbitrary topology
img: assets/img/milky2.jpeg
importance: 0.5
category: talk
slides_drive_id: 1cJV5A0N66-it53zYaqxuqaMQpoAvEuR-
---

These slides explain the pair-interleaved fermion-to-qubit mapping and fSWAP routing used in our [1D Fermi-Hubbard simulation](https://arxiv.org/abs/2605.04025). For 60 sites and 10 second-order Trotter steps, pair interleaving reduces two-qubit depth by 37% and the CZ gate count by 28% compared with conventional interleaving.

{% if page.slides_drive_id %}
<p><a href="https://drive.google.com/file/d/{{ page.slides_drive_id }}/view">Open the slides in Google Drive</a></p>
<iframe
  src="https://drive.google.com/file/d/{{ page.slides_drive_id }}/preview"
  title="Optimal 1D Fermi-Hubbard Compilation on Heavy Hex Topology"
  width="770"
  height="850"
  style="max-width: 100%; border: 0;"
  loading="lazy"
  allow="autoplay"
></iframe>
{% endif %}
