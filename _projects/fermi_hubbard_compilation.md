---
layout: page
title: Optimal 1D Fermi-Hubbard Compilation
description: Novel pair-interleaved ordering that is optimal on heavy-hex topology and optimal for 1D FH + spin-flip terms on arbitrary topology
img: assets/img/transmon.jpg
importance: 0.5
category: talk
slides_drive_id: 1cJV5A0N66-it53zYaqxuqaMQpoAvEuR-
---

As part of our work on 1D Fermi-Hubbard quantum simulation \[[Paper](https://arxiv.org/abs/2605.04025)\], I came up with and implemented the new *pair-interleaved* fermion-to-qubit ordering and its fSWAP network for Jordan-Wigner transformation.

This compilation enabled a record-depth digital 1D Fermi-Hubbard simulation on quantum hardware, reaching a two-qubit depth of 452 on 62 qubits, and let us scale to 120 qubits. We observed spin-charge separation across coupling regimes in quantitative agreement with tensor-network simulations.

Pair interleaving ordering significantly reduces two-qubit depth and count compared with previously known interleaving ordering and block ordering on heavy-hex topology, and also open up the possibility of efficiently simulating additional spin-flip terms on arbitrary topology.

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
