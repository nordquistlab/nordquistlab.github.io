---
layout: wiki
parent: tutorials
wiki_id: run
title: "Running the calculation"
description: "using an OpenMM script and a bash run script"
permalink: /wiki/md/tutorials/run
pinned: true
order: 3
---

Here, the goal is to read the OpenMM python script, develop familiarity with how it could be used, and (possibly) edit it slightly to make it suitable to our version of OpenMM. We will also create a `bash` script to run a minimization and equilibration simulation, then a series of production simulations. Check out the two input files, `step4_equilibration.inp` and `step5_production.inp`. They have a lot of information to give to OpenMM about how the numerical calculation should be carried out.

CHARMM-GUI probably gave you a `README` file which is written in `csh` rather than `bash`. You can still use it like `csh ./README`, or use a version written for `bash`. However, to run the simulations initially, you really only need a few commands:

```bash
mamba activate omm8.7
python -u openmm_run.py -i step4_equilibration.inp -t toppar.str -p step3_input.psf -c step3_input.crd -b sysinfo.dat -orst step4_equilibration.rst -odcd step4_equilibration.dcd
python -u openmm_run.py -i step5_production.inp -t toppar.str -p step3_input.psf -c step4_equilibration.crd -b sysinfo.dat -orst step5_1.rst -odcd step5_1.dcd
```

Try running these commands, fix any small issues that may arise, and then try putting them (or any slightly more elegant script you wish) into a bash script and run that in the background while you continue to explore by running the command with a trailing `&`. That way, we can look at some of what's going on while the magic is happening. We often want to run simulations in the background like this!
```
bash run_me.sh &
```

Example input file for Minimization and Equilibration
---
```bash
mini_nstep  = 5000                              # Number of steps for minimization
mini_Tol    = 100.0                             # Minimization energy tolerance
                                         
gen_vel     = yes                               # Generate initial velocities
gen_temp    = 303.15                            # Temperature for generating initial velocities (K)
nstep       = 125000                            # Number of steps to run
dt          = 0.001                             # Time-step (ps)
nstout      = 1000                              # Writing output frequency (steps)
nstdcd      = 5000                              # Writing coordinates trajectory frequency (steps)
                                         
coulomb     = PME                               # Electrostatic cut-off method
ewald_Tol   = 0.0005                            # Ewald error tolerance
vdw         = Force-switch                      # vdW cut-off method
r_on        = 1.0                               # Switch-on distance (nm)
r_off       = 1.2                               # Switch-off distance (nm)
temp        = 303.15                            # Temperature (K)
fric_coeff  = 1                                 # Friction coefficient for Langevin dynamics
pcouple     = no                                # Turn on/off pressure coupling
cons        = HBonds                            # Constraints method
```

Key Ideas (see the [reading list](/wiki/md/readinglist)):
---
1. Minimization
2. Equilibration
3. Thermodynamic ensembles, thermostats, barostats
  - constant NVT, canonical ensemble
  - constant NPT, isobaric-isothermal ensemble
4. Constraints and restraints
  - Constraint: degree of freedom is frozen, no longer dynamically-updated (e.g. SHAKE, and the hydrogen-containing bond vibrations)
  - Restraint: degree of freedom is restrained by additional potential energy term (e.g. harmonic potential restraint)

