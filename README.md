# Jun Young Hong

Materials Science & Engineering PhD candidate (University of Pittsburgh) working
on photonic sensing of electromagnetic fields -- magneto-optic fiber sensors,
polymer-nanocomposite sensors, and NV-nanodiamond photonic integrated circuits --
targeting silicon-photonics design and optical/electronic packaging roles.

The repos below are organized by the skill they demonstrate, not by which
research project they came from (several repos show up more than once).
Some are private for now (sponsor/internship provenance still being
confirmed) -- ask if you'd like access.

## Photonic IC Design & Simulation

Parametric layout generation linked directly to simulation, so the same
parameters drive both -- rather than hand-copying numbers between a
layout tool and a separate simulator.

- **[nv-passive-pic](https://github.com/juh112/nv-passive-pic)** -- SiN slot-waveguide NV-magnetometry PIC.
  gdsfactory parametric component library (slot waveguide, splitter tree, ring filters) +
  open-source MEEP/MPB mode simulation, used to resolve a real layout/simulation
  parameter mismatch found while porting the original design.
- **[ece2272-silicon-photonics](https://github.com/juh112/ece2272-silicon-photonics)** -- coursework
  covering the full MODE -> FDTD -> INTERCONNECT design flow (microring add-drop filter),
  plus new Python post-processing (Q-factor extraction, coupling-vs-gap) of the raw
  simulation exports.

## Optical Packaging & Fiber Coupling

Alignment-tolerance analysis and measurement automation for getting light
into and out of a chip or fiber -- the actual packaging problem, not just
the device physics.

- **[yig-scf-probe](https://github.com/juh112/yig-scf-probe)** -- YIG single-crystal-fiber Faraday
  probe. Gaussian-beam ball-lens coupling/tolerance analysis (lateral/angular/axial),
  and a measurement-automation pipeline (Malus's-law fit) for the Faraday-rotation readout.
- **[bell-labs-edwa](https://github.com/juh112/bell-labs-edwa)** *(private)* -- Er-doped waveguide
  amplifier on LiNbO3, Nokia Bell Labs internship. Full design -> fabricate -> measure loop.

## Multiphysics & Thermal/EM Modeling

- **[bpmi-position-sensor](https://github.com/juh112/bpmi-position-sensor)** *(private)* -- COMSOL
  magnetostatics model for a fiber-optic position sensor (sponsored project); a real
  191,547-DOF stationary solve, not just a referenced file.
- **[hbn-ptfe-dielectric](https://github.com/juh112/hbn-ptfe-dielectric)** -- effective-medium
  modeling (Parallel/Series/Lewis-Nielsen) for an anisotropic hBN-PTFE composite dielectric,
  for 5G/mmWave packaging substrates.

## Composite Materials / Effective-Medium Modeling

The same core technique -- predicting a composite's bulk property from
filler loading and orientation via effective-medium theory -- applied to
two different target properties.

- **[polymer-mnp-sensor](https://github.com/juh112/polymer-mnp-sensor)** -- Drude-Lorentz fit of
  bulk Fe3O4 optical constants + Maxwell-Garnett composite prediction, for a magneto-optic
  polymer-nanoparticle field sensor.
- **[hbn-ptfe-dielectric](https://github.com/juh112/hbn-ptfe-dielectric)** -- same class of model,
  applied to RF dielectric/thermal properties instead of magneto-optic response.
