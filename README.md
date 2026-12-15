# PV Storage-Duration Bound Calculator

An interactive calculator accompanying the preprint [*Storage Duration for Grid-Constrained Solar PV: A Semi-Analytical Bound and Transmission Cost Allocation*](https://doi.org/10.2139/ssrn.7690340).

## Use the calculator

Download `index.html` and open it in a modern browser. The calculator runs locally and does not send inputs to a server. Choose a site and day, array configuration, effective clipping parameter `c`, grid connection limit `x`, round-trip efficiency, and altitude. The page plots the modelled clear-sky PV profile and reports surplus energy `S(x)`, required storage energy `E*`, duration `h*`, daylight length, and the theoretical daylight ceiling.

## Interpreting the result

`h*` is the physical storage-duration bound for absorbing the modelled clear-sky surplus on the selected day. It is not an economic optimum or a project-specific battery recommendation; economic sizing is analysed separately in the paper. `c` is the model's effective clipping parameter, not the DC/AC ratio. The calculator asks users to enter `c` and other scenario inputs.

## Validation in the associated study

The paper evaluates the method against hourly generation data from 107 utility-scale PV units in Australia's National Electricity Market, spanning latitudes 18.9°S–36.5°S. See the paper for the validation design and full results.

## Citation

If you use this calculator in research, please cite both the software release and the associated preprint:

Deng, X. (2026). *PV Storage-Duration Bound Calculator* (Version 1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25235439

Deng, X., Poletti, S., & Hazledine, T. (2026). *Storage Duration for Grid-Constrained Solar PV: A Semi-Analytical Bound and Transmission Cost Allocation*. SSRN. https://doi.org/10.2139/ssrn.7690340

## Rights

Copyright © 2026 Xiuyue Deng. All rights reserved. See `LICENSE.txt` for the terms applying to this software release.

## Citation files

Download the citation records in RIS format for EndNote or other reference managers:

- [Software release citation](Deng_2026_PV_storage_duration_calculator.ris)
- [Associated preprint citation](Deng_et_al_2026_preprint.ris)

The archived v1.0.0 release is available from [Zenodo](https://doi.org/10.5281/zenodo.25235439).
