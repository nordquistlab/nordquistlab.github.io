---
layout: wiki
parent: tutorials
wiki_id: toppar
title: "Topology and Parameters"
description: "how atoms & molecules are represented in an MM simulation"
permalink: /wiki/md/tutorials/toppar
pinned: true
order: 3
---

Here we dissect the anatomy of water, Na<sup>+</sup> and Cl<sup>-</sup> molecules. First things first, go check out the parameters using your bash skills. `ls` all the files within the `toppar` directory and identify the one which has water and ions. Use `less` to read through and get a sense of the layout of the parameters. There are two major sections, which are separated in the protein force field into two separate files:

1. The TOPology file (.rtf): contains connectedness and partial charges.
2. The PARameter file (.prm): contains the [force field parameters](/wiki/md/forcefields) (other than charge).

But `toppar_water_ions.str` conveniently combines them. Check out the modified TIP3P model used in CHARMM (mTIP3P). It is a RESIdue in reference to the fact that the CHARMM force fields were originally developed for proteins, so the (amino acid) RESIdue refers to a molecules or specific chemical group. This section describes the topology, or connectedness, of the water model, as well as the fundamental property of each atom: the fixed atomic partial charge. 

Water (TIP3P)
---
```bash
$ grep 'RESI TIP3' toppar/toppar_water_ions.str -A 10
RESI TIP3         0.000 ! tip3p water model, generate using noangle nodihedral
GROUP
ATOM OH2  OT     -0.834
ATOM H1   HT      0.417
ATOM H2   HT      0.417
BOND OH2 H1 OH2 H2 H1 H2    ! the last bond is needed for shake
ANGLE H1 OH2 H2             ! required
DONOR H1 OH2
DONOR H2 OH2
ACCEPTOR OH2
PATCHING FIRS NONE LAST NONE
```

Sodium (SOD) and Chloride (CLA)
---
```bash
$ grep -E 'RESI SOD|RESI CLA' toppar/toppar_water_ions.str -A 3
RESI SOD       1.00 ! Sodium Ion
GROUP
ATOM SOD  SOD  1.00
PATCHING FIRST NONE LAST NONE
--
RESI CLA      -1.00 ! Chloride Ion
GROUP
ATOM CLA  CLA -1.00
PATCHING FIRST NONE LAST NONE
```

Read through the bonded paramters, which in this case includes only bonds and angles in water, and none in the ions. I've ignored the parameters for hydroxide.
```bash
BONDS
!
!V(bond) = Kb(b - b0)**2
!
!Kb: kcal/mole/A**2
!b0: A
!
!atom type Kb          b0
!
HT    HT      0.0       1.5139  ! from TIPS3P geometry (for SHAKE w/PARAM)
HT    OT    450.0       0.9572  ! from TIPS3P geometry

ANGLES
!
!V(angle) = Ktheta(Theta - Theta0)**2
!
!V(Urey-Bradley) = Kub(S - S0)**2
!
!Ktheta: kcal/mole/rad**2
!Theta0: degrees
!Kub: kcal/mole/A**2 (Urey-Bradley)
!S0: A
!
!atom types     Ktheta    Theta0   Kub     S0
!
HT   OT   HT     55.0      104.52   ! FROM TIPS3P GEOMETRY
```

Now, for perhaps the most-important part: the Lennard-Jones parameters! This is what sets the liquid properties. Which parameters do you think are more relevant for a property like density, as opposed to a property like the heat of vaporization? As a reminder, here's what that potential looks like:
<br>$$V_{LJ}(r) = \epsilon\left[\left(\frac{R_{min}}{r}\right)^{12} - 2\left(\frac{R_{min}}{r}\right)^6\right]$$

{% include lennardjones.md %}

You should continue to read through with `less`, but I've decided to make a pretty table with the LJ parameters for water, sodium, and choride.

|----|----|----|----|
| Name | $$\epsilon$$ | $$R_{min}$$ | Historical CHARMM notes |
|----|----|----|----|
| HT | -0.0460 | 0.2245 | |
|----|----|----|----|
| OT | -0.1521 | 1.7682 | |
|----|----|----|----|
| SOD | -0.0469 | 1.41075 | ddG of -18.6 kcal/mol with K+ from S. Noskov [Lammoureux & Roux 2006 JPC B](https://drive.google.com/file/d/1gxJZeR35c7SFEKcBuRIDLm0tP5Si3JI3/view) |
|----|----|----|----|
| CLA | -0.1500 | 2.2700 | D. Beglovd and B. Roux, dA=-83.87+4.46 = -79.40 kcal/mol |
|----|----|----|----|
