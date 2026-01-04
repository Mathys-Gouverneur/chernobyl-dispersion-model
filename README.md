# Modeling the Chernobyl Nuclear Accident

This repository contains materials related to an academic project on the
modeling of the atmospheric dispersion of radioactive material following
the Chernobyl nuclear accident (April 1986).

The objective of the project is to model the long-range transport of
Cesium-137 over Europe during the first days after the explosion, using
a simplified physical and numerical framework.

## Overview
The model is based on a two-dimensional advection–diffusion–reaction equation
accounting for:
- wind-driven transport,
- turbulent diffusion,
- radioactive decay,
- dry and wet deposition processes.

A finite-difference scheme with explicit time integration is used to
numerically simulate the dispersion of the radioactive plume over a
European-scale domain.

## Report
The full methodology, parameterization, numerical scheme, and validation
against historical observations are presented in the report:

**[Report](REPORT.pdf)**

## Code
The computational experiments were conducted in a Jupyter notebook:

**[Notebook](notebooks/chernobyl_model.ipynb)**

## Context
This project was developed as part of the course *LINMA2510 – Mathematical
Modeling* (May 2024).