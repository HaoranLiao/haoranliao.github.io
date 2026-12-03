---
layout: page
title: Optimal 1D Fermi-Hubbard Compilation
description: Novel pair-interleaved ordering and its fSWAP network for the Jordan-Wigner transformation
img: assets/img/transmon.jpg
importance: 0.5
category: talk
slides_drive_id: 1cJV5A0N66-it53zYaqxuqaMQpoAvEuR-
---

As part of our work on [1D Fermi-Hubbard quantum simulation](https://arxiv.org/abs/2605.04025), I came up with and implemented the new *pair-interleaved* fermion-to-qubit ordering and its fSWAP network for the Jordan-Wigner transformation.

On quantum hardware, we reached 90 first-order Trotter steps (45 second-order Trotter steps) on 62 qubits in our record-depth digital 1D Fermi-Hubbard simulation, whose efficient compilation also let us scale to 120 qubits. We observed spin-charge separation across coupling regimes in quantitative agreement with tensor-network simulations.

On heavy-hex hardware, the pair-interleaved ordering significantly reduces two-qubit depth and gate count compared with interleaved and block orderings. It also opens up the possibility of efficiently simulating additional spin-flip terms on arbitrary hardware topologies.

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
