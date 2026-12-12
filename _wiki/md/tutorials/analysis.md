---
layout: wiki
parent: tutorials
wiki_id: analysis
title: "Analyze and visualize"
description: "using python scripts and VMD"
permalink: /wiki/md/tutorials/analysis
pinned: true
order: 4
---

Load up the trajectory into VMD and visualize the system. This is often necessary in order to form hypotheses and validate our analyses. In reality, visualization and numerical analysis often happen in parallel.

In VMD, experiment with different representations. For example try `same residue as (water and within 3 of ions)`. Experiment with that cutoff.

```vmd step3_input.psf step5_?.dcd step5_10.dcd```

In python, use the example script below, and the [MDAnalysis documentation](https://mdanalysis.org), to work through how to calculate these properties. Make sure you examine your results carefully, and determine if they make sense.

Objectives:
---
1. Energy, Temperature, Density, Pressure
1. Diffusion, mean square displacement
1. Solvation shell, radial distribution function
1. Ion distances
1. Another property, which answers a question you generate yourself!
1. Calculate these with error bars using block analysis

Calculating Energy with OpenMM and MDAnalysis
---
You have to read in much of the OpenMM setup in a similar way to the `openmm_run.py` script. With that done, the energy part is pretty simple, as illustrated below. Use can use this to examine how the equilibration simulation worked. What should this process look like, especially as compared to the production simulations. This script uses `argparse` to read in command-line arguments, and will save data to a new csv file. This is a powerful way to write scripts that do one thing well, eg analysis, and then use a separate `python` or `gnuplot` script to make a plot.

```python
total_frames = 0
u = mda.Universe(args.topfile, args.dcdfiles)
n_frames = len(u.trajectory)

with open(args.outfile, 'w', newline='') as f:
  writer = csv.writer(f)
  writer.writerow(['time_ns', 'potential_energy_kcal_mol'])

  for frame_idx, ts in enumerate(u.trajectory):

    # Update periodic box vectors
    box = ts.triclinic_dimensions

    if box is not None:
      if np.all(np.isfinite(box)) and abs(np.linalg.det(box)) > 0:
        box_vectors = [ Vec3(*v) * angstrom for v in box ]
        simulation.context.setPeriodicBoxVectors(*box_vectors)

    # Update atomic coordinates
    simulation.context.setPositions(ts.positions * angstrom)

    # Calculate potential energy
    state = simulation.context.getState(getEnergy=True)
    energy_kcal = state.getPotentialEnergy().value_in_unit(kilocalories_per_mole)

    # Time in ns
    time_ns = timestep * nstdcd / 1000 * total_frames

    # Write results
    writer.writerow([time_ns, energy_kcal])
    total_frames += 1

print(f"Results saved to: {args.outfile}")
```

Gnuplot plot example:
```bash
gnuplot> set datafile separator ','
gnuplot> p 'energies.csv' u 1:2 w l
```

Example MDAnalysis script
---
This is a different style of script, which contains the elements to calculate the radial distribution function (RDF) as well as do block-analysis to assess our confidence in the result, or put another way, how well the simulation **converged** onto a result. It also does the plotting within the script, but this could easily be separated out. If a calculation takes a long time, and we need to explore different ways to constructing plots, then separating analysis calculations and their plotting/visualization makes sense.

Try making VMD snapshots to illustrate the first two peaks on the RDF for sodium and chloride. Does your visual inspection of the trajectory in VMD agree with the calculated peaks?

```python
import MDAnalysis
from MDAnalysis.analysis import *
import numpy as np
import matplotlib.pyplot as plt

psf = 'step3_input.psf'
dcd_list = [f"step5_{i}.dcd" for i in range(1,8)]
u = MDAnalysis.Universe(psf, dcd_list)
n_frames = len(u.trajectory)

# define groups water = u.select_atoms('resname TIP3')
sodium = u.select_atoms('resname SOD')
chloride = u.select_atoms('resname CLA')

def calculate_rdf(group1, group2, n_frames, nbins=75, r_range=(0.0, 15.0)):
  # intialize and execute the analysis object
  full = rdf.InterRDF(group1, group2, nbins=nbins, range=r_range, backend='OpenMP')
  full.run()

  # Split trajectory into two blocks
  midpoint = n_frames // 2

  block0 = rdf.InterRDF(group1, group2, nbins=nbins, range=r_range, backend='OpenMP')
  block0.run(start=0, stop=midpoint)

  block1 = rdf.InterRDF(group1, group2, nbins=nbins, range=r_range, backend='OpenMP')
  block1.run(start=midpoint, stop=n_frames)

  # Block-based uncertainty
  rdf1 = block0.results.rdf
  rdf2 = block1.results.rdf
  error = np.abs(rdf1 - rdf2) / np.sqrt(2)

  return full.results.bins, full.results.rdf, error

# calculate rdfs
bins, na_rdf, na_error = calculate_rdf(water, sodium, n_frames)
_, cl_rdf, cl_error = calculate_rdf(water, chloride, n_frames)

# plot
plt.errorbar(bins, na_rdf, yerr=na_error, label=r'Na$^+$', capsize=2)
plt.errorbar(bins, cl_rdf, yerr=cl_error, label=r'Cl$^-$', capsize=2)

# clean plot
plt.xlabel(r'Distance ($\bf{\AA}$)', fontweight='bold')
plt.ylabel('RDF', fontweight='bold')
plt.grid()
plt.tight_layout()
plt.show()
```
