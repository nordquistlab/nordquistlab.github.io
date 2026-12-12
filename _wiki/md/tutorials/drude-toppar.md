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

Here we dissect the anatomy of water, Na<sup>+</sup> and Cl<sup>-</sup> molecules, but this time having added back an electronic degree of freedom. This is in the form of a fluctuating electrostatic dipole. In the additive or non-polarizable MM force field, atoms have a fixed atomic partial charge (monopole).

Let's compare the nonbonded parameters of the TIP3P water and the latest CHARMM Drude FF water model (Teng, MacKerell, 2024, JCTC), SWM4-HLJ.

|----|----|----|
| Name | $$\epsilon$$ | $$R_{min}$$ |
|----|----|----|
| HT | -0.0460 | 0.2245 |
|----|----|----|
| OT | -0.1521 | 1.7682 |
|----|----|----|

