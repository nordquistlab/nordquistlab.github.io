---
layout: wiki
parent: tutorials
wiki_id: drude-toppar
title: "Drude Toppar"
description: "one way that atomic polarizability represented in an MM simulation"
permalink: /wiki/md/tutorials/drude-toppar
pinned: true
order: 7
---

Here we dissect the anatomy of water, Na<sup>+</sup> and Cl<sup>-</sup> molecules, but this time having added back an electronic degree of freedom. This is in the form of a fluctuating electrostatic dipole. In the additive or non-polarizable MM force field, atoms have a fixed atomic partial charge (monopole). I have constructed two diagrams of the additive water model in CHARMM, the TIP3P model (red), as well as the Drude water model SWM4-HLJ (gold). The colors depict the Lennard-Jones potential where is it negative. The $$R_{min}$$ is drawn as a dashed line where the atom has an LJ potential. The table below allows you to examine the charge distribution. **NOTE:** The Drude particle does indeed sit at least that close to the oxygen site, but that distance does fluctuate and it's position/angle with respect to the other atoms can also respond dynamically to the environment.

<img src="/images/tip3p.jpg" width=450> <img src="/images/swm4hlj.jpg" width=450>

Let's compare the nonbonded parameters of the TIP3P water and the latest CHARMM Drude FF water model, SWM4-HLJ ([Teng, Yu, MacKerell, JCTC, 2024](https://drive.google.com/file/d/13An5Gv-68pRIN_Gl-sets1kvJQTnhBIP/view)). I've also included another model, a 4-site relative of TIP3P. Reading the paper, you can see that SWM4-HLJ was trained on molecular interactions and is quite good at reproducing many key experimental bulk properties!

|----|----|----|----|
| Property | TIP3P | TIP4P-Ew | SWM4-HLJ |
|----|----|----|----|
| OH Bond length (Å) | 0.9572	| 0.9572 | 0.9572 |
|----|----|----|----|
| HOH Angle (deg) | 104.52 | 104.52| 108.12 |
|----|----|----|----|
| O-M Distance (Å) | -- | 0.125 | 0.217 |
|----|----|----|----|
| $$q_O$$ (e) | -0.834 | 0.0 | 1.6626 |
|----|----|----|----|
| $$q_H$$ (e) | 0.417 |	0.52422 | 0.52855 |
|----|----|----|----|
| $$q_M$$ (e) | -- | -1.04844 | -0.9571 | 
|----|----|----|----|
| $$q_D$$ (e) | -- | -- | -1.7626 |
|----|----|----|----|
| $$μ_0$$ (D) | 2.35 |	2.32 | 1.855 |
|----|----|----|----|
| $$μ_0$$ (D) | 2.35 |	2.32 | 1.855 |
|----|----|----|----|
| $$\epsilon_O$$ (kcal/mol) | -0.1521 |	-0.16275 | -0.1177 |
|----|----|----|----|
| $$\epsilon_H$$ (kcal/mol) | -- |	-- | -0.005 |
|----|----|----|----|
| $$R_{min,O}$$ (Å) | 1.7682 | 1.7759 | 1.8081 |
|----|----|----|----|
| $$R_{min,H}$$ (Å) | -- |	-- | -0.005 |
|----|----|----|----|

