---
layout: wiki
parent: tutorials
wiki_id: drude-analysis
title: "Analyze Drude Simulations"
description: "using python scripts and VMD"
permalink: /wiki/md/tutorials/drude-analysis
pinned: true
order: 6
---

In python, use the example script below, and the [MDAnalysis documentation](https://mdanalysis.org), to work through how to calculate these properties. Make sure you examine your results carefully, and determine if they make sense.

Objectives:
---
1. Energy, Temperature, Density, Pressure
1. Diffusion, mean square displacement
1. Solvation shell, radial distribution function
1. Ion distances
1. Another property, which answers a question you generate yourself!
1. Dipole moments (mean, standard deviation)
1. Calculate these with error bars using block analysis

Similarities and Differences between additive and polarizable analysis in OpenMM and MDAnalysis
---
This can be done is many similar ways. But, there are key differences! For example, many residues have different names (water is called TIP3 in additive, and drude it's called SWM4).
