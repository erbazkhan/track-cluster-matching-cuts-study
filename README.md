# Track–ECAL Cluster Matching Study (HPS MiniDST)

This repository contains a study of the performance of track–ECAL cluster matching in the Heavy Photon Search (HPS) experiment using MiniDST data 5 percent data. The goal of this analysis is to evaluate how effectively spatial and timing consistency between SVT tracks and ECAL clusters can uniquely identify true particle matches and to investigate whether the current matching strategy can be improved.

---

## Overview

Charged particles reconstructed in the Silicon Vertex Tracker (SVT) are propagated to the Electromagnetic Calorimeter (ECAL), where their projected impact position is compared to reconstructed ECAL clusters. Matching between tracks and clusters is based on:

- Spatial residuals:
  - Δx = x<sub>track@ECAL</sub> − x<sub>cluster</sub>
  - Δy = y<sub>track@ECAL</sub> − y<sub>cluster</sub>
- Timing consistency:
  - Δt = (t<sub>cluster</sub> − t<sub>track</sub>) − μ

where μ is the relative timing offset between the SVT and ECAL subsystems determined from data.

This study:

- Measures Δx, Δy, and Δt distributions for matched track–cluster pairs
- Separates electron (PDG 11) and positron (PDG −11) populations
- Determines detector resolution (σ) from Gaussian core fits
- Uses log-scale residual distributions to derive data-driven matching cuts
- Evaluates ambiguity by counting candidate clusters per track before and after applying timing and spatial selections

---

## Analysis Goals

1. Quantify how well timing cuts reduce accidental track–cluster combinations
2. Evaluate the effectiveness of spatial cuts (Δx, Δy) in resolving matching ambiguity
3. Determine optimal matching windows using Nσ-based or log-tail-driven cuts
4. Compare matching performance between electrons and positrons
5. Assess potential charge-dependent spatial biases that may affect efficiency

---

## Data

The analysis uses HPS MiniDST ROOT files containing:

- Track parameters and projections to the ECAL
- ECAL cluster positions and timing
- Particle–track and particle–cluster association indices
- Particle identification (PDG codes)

Matched pairs are defined using:

- `part_track`
- `part_ecal_cluster`

All-pairs studies additionally consider every track–cluster combination within each event.

---

## Methodology

- Determine SVT–ECAL timing offset μ from the peak of Δt distributions
- Construct corrected timing residual:
  