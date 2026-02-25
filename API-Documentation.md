# API Documentation

This page serves as a repository and reference for methods, datatypes, and classes used in our project. 

## Table of Contents

coming soon

### Biology

#### Constants

Parameters that affect the underlying properties of the organism. located in biology_constants.hpp.

* ENERGY_DRAIN_COEFFICIENT
  * Double
  * Default value: TBD
  * Affects how much energy is drained at the end of every simulation tick. Recommended values are below .5.

* TERRAIN_ENERGY_COEFFICIENT
  * Double
  * Default value: TBD
  * Affects how much energy is lost when executing a move action.

* TERRAIN_WATER_COEFFICIENT
  * Double
  * Default value: TBD
  * Affects how much water is lost when executing a movement action

* HEALTH_COEFFICIENT
  * Double
  * Default value: TBD
  * Affects how much health is lost or gained at the end of every simulation tick. 