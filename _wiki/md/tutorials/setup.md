---
layout: wiki
parent: tutorials
wiki_id: setup
title: "CHARMM-GUI Setup"
description: "set up the water box, and learn a bit about topology and parameters"
permalink: /wiki/md/tutorials/setup
pinned: true
order: 2
---

Here, the goal is to get a salt water box setup and ready to run.

Instructions:
---
Go to [CHARMM-GUI](charmm-gui.org) > Input Generator > Solution Builder.

Water Box Only System > Rectangular > X,Y,Z = 50 Å

Include Ions

Ion Concentration: 0.15 M NaCl

Ion Placing Method: Distance

Visualize the structure of the water box using view structure. Notice there is periodicity. Potential issues?

Force field: CHARMM36

MD engine: OpenMM

Download and extract the setup using `tar`. Rename to something informative, yet concise, and move it to an appropriate place for later reference, such as `~/tutorials/`. Take some time to look at all the files that were created, and use vmd to visualize the molecular files. Take your time, have a look around, and ask questions.

```bash
$ tar -xzf charmm-gui.org
$ mkdir -p ~/tutorials
$ mv charmm-gui-* ~/tutorials/charmm-gui-saltwater
$ cd tutorials/charmm-gui-saltwater/
$ ls
$ cd openmm
$ ls
$ vmd step3_input.psf step3_input.pdb
```
