# Luxtelligence LTOI300

This python module implements the [Luxtelligence](https://luxtelligence.ai/)
LTOI300 PDK as components and technology specification for
[PhotonForge](https://docs.flexcompute.com/projects/photonforge/)

For LTOI300 design rules, design manual and PDK specifications, please [contact
Luxtelligence](https://luxtelligence.ai/service-request/).


## Installation

Installation via `pip`:

    pip install luxtelligence-ltoi300-forge


## Usage

The simplest way to use the this PDK in PhotonForge is to set its technology as
default:

    import photonforge as pf
    import luxtelligence_ltoi300_forge as lxt

    tech = lxt.ltoi300()
    pf.config.default_technology = tech


The `ltoi300` function creates a parametric technology and accepts a number of
parameters to fine-tune the technology.

PDK components are available in the `component` submodule. The list of
components can be discovered by:

    dir(lxt.component)
    
    print(lxt.component_names)

    pdk_component = lxt.component.mmi1x2_oband()


More information can be obtained in the documentation for each function:

    help(lxt.ltoi300)

    help(lxt.component.mmi1x2_oband)

Finally, an extrusion demo for the technology can be seen by running:

    lxt.plot_cross_section()


## Warnings

Please note that the 3D structures obtained by extrusion through this module's
technologies are a best approximation of the intended fabricated structures,
but the actual final dimensions may differ due to several fabrication-specific
effects. In particular, doping profiles are represented with hard-boundary,
homogeneous solids, but, in practice will present process-dependent variations
with smooth boundaries.


## Changelog

### 2.1.2 - 2026-12-17

- Added the periodic ridge layer (2, 11) to the LT ridge extrusion, so those shapes now show up in the 3D model.

### 2.1.1 - 2026-10-15

- Updated to PhotonForge 2.0.
- Fixed terminal names (FXC-10279).

### 2.1.0 - 2026-05-08

- Updated to PDK version 2.1.0.
- Added missing thumbnails for LTOI300 MZM components.
- Added phase shifter components and updated MZM implementations.

### 1.0.0 - 2026-03-12

- Initial release
