---
layout: page
title: Optimal 1D Fermi-Hubbard Compilation
description: Novel pair-interleaved ordering that is optimal on heavy-hex topology and optimal for 1D FH + spin-flip terms on arbitrary topology
img: assets/img/transmon.jpg
importance: 0.5
category: talk
slides_drive_id: 1cJV5A0N66-it53zYaqxuqaMQpoAvEuR-
---

As part of our work on digital Fermi-Hubbard simulation, I designed and co-implemented the pair-interleaved fermion-to-qubit ordering and its fSWAP network. [Paper](https://arxiv.org/abs/2605.04025)

This compilation enabled a record-depth digital Fermi-Hubbard simulation on quantum hardware, reaching a two-qubit depth of 452 on 62 qubits, and let us scale to 120 qubits. We observed spin-charge separation across coupling regimes in quantitative agreement with tensor-network simulations. [CV]({{ '/curriculum_vitae/#experience' | relative_url }})

For 60 sites and 10 second-order Trotter steps, pair interleaving reduces two-qubit depth by 37% and the CZ gate count by 28% compared with conventional interleaving.

{% if page.slides_drive_id %}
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
