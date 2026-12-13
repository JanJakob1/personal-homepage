---
title: "Theoretical Investigation of Resonant Multi-Mode Readout Schemes"
authors:
- admin
date: "2026-07-08T00:00:00Z"
doi: ""

# Schedule page publish date (NOT publication's date).
publishDate: "2026-12-13T00:00:00Z"

# Publication type.
publication_types: ['Semester Thesis']

# Publication name and optional abbreviated publication name.
publication: "Semester thesis in the Hybrid Quantum Systems Group of Prof. Yiwen Chu, ETH Zurich"
publication_short: "Semester thesis, ETH Zurich"

abstract: |-
  This thesis develops an analytical framework for resonant multi-mode readout, a protocol for reconstructing the joint quantum state of several bosonic modes by sequentially coupling them to a shared qubit. On resonance, vacuum Rabi oscillations encode the phonon-number distribution of each mode in the time-resolved qubit signal. Since the readout is directly sensitive only to density-matrix populations, phase-space displacements are used to map coherences onto measurable number statistics. We derive a closed-form expression for the qubit excited-state probability, first for two modes and then for an arbitrary number of modes. The resulting signal is described by a Hermitian measurement operator that determines which populations and coherences are probed for a given choice of interaction times and displacements. Based on this framework, we investigate the reconstruction of the Wigner function and density matrix in the presence of finite sampling and decoherence. Finally, we develop an adaptive Bayesian protocol that optimizes the measurement settings after each iteration to maximize the expected improvement in reconstruction fidelity. Simulations under near-experimental conditions demonstrate that the protocol substantially reduces the time required for accurate state reconstruction.

# Summary. An optional shortened abstract.
summary: An analytical framework for reconstructing the joint quantum state of several bosonic modes by resonantly coupling them to a shared qubit, with an adaptive Bayesian protocol that shortens the reconstruction time.

tags:
- Hybrid Quantum Systems | Quantum State Tomography

featured: true

# The PDF in this folder (multimode-readout.pdf) is linked automatically.
# It is the thesis without the signed declaration of originality (last page).
url_pdf: ''
url_code: 'https://github.com/JanJakob1/resonant_multimode_readout'

# Featured image: featured.png in this folder (Figures 3.5 and 3.6 of the thesis).
image:
  caption: 'Reconstructed and true Wigner functions of a Fock state and a cat state under decoherence and finite sampling (Figures 3.5 and 3.6 of the thesis).'
  focal_point: ""
  preview_only: false

projects: []
slides: ""
---
