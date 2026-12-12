---
layout: wiki
parent: tutorials
wiki_id: drude-setup
title: "Setup Drude simulations"
description: "using CHARMM-GUI"
permalink: /wiki/md/tutorials/drude-setup
pinned: true
order: 4
---

Here we will setup and run Drude Force Field polarizable simulation of salt water, the same system we built and analyzed previously. We will use CHARMM-GUI, but please keep in mind that the scripts and toppar files we will obtain from CHARMM-GUI are not the latest or most-optimal for Drude FF, which is under active development (as of writing, 2026-2027). These scripts and toppar files are perfectly OK for our tutorial's purposes, but to generate results consistent with the best tools available, these simply should be swapped in. Prof. Nordquist can point you to the place to obtain the latest toppar files, which can be swapped in with a few small steps.

Setup
---
CHARMM-GUI > Input Generator > Drude Prepper > Upload PSF and CRD files (step3_input.psf/crd)

Simulation box is still 50 Å<sup>3</sup>. Proceed to the final step and download the input files needed for minimization, equilibration, and production. These will be similar to those for the additive simulations we already did, but with some important differences, as well as some minor differences. Feel free to explore and change different parameters, to determine what the results/consequences may be! Consult back with the reading list and elsewhere to get a sense of what the parameters are generally controlling.

Run
---
Run the calculation by copying in and modifying the same `bash` script you used previously! It should only need a few minor modifications, but you will need to determine what's different, and which files correspond to the ones in the additive case. It is still a simple script to read in the key elements:

1. PSF or Protein Sturcture File (params and topology)
1. CRD / PDB, the system's initial coordinates
1. Toppar files, for the overall topolgy and parameters for the chemical universe
1. Run minimization and equilibration (NVT), then run a series of production simulations (NPT)

Visualize
---
Take time with VMD and visualize the system and trajectory. Can you see the drude particles? How does this simulation appear different or similar? Once again, experiment with different representations. For example try `same residue as (water and within 3 of ions)`.

```vmd step3_input.psf step5_?.dcd step5_10.dcd```

