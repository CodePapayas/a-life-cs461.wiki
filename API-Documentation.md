# API Documentation

This page serves as a repository and reference for methods, datatypes, and classes used in our project. 

## Table of Contents

coming soon

### Biology

#### Constants

Parameters that affect the underlying properties of the organism. located in biology_constants.hpp.

* __ENERGY_DRAIN_COEFFICIENT__
  * Double
  * Default value: TBD
  * Affects how much energy is drained at the end of every simulation tick. Recommended values are below .5.

* __TERRAIN_ENERGY_COEFFICIENT__
  * Double
  * Default value: TBD
  * Affects how much energy is lost when executing a move action.

* __TERRAIN_WATER_COEFFICIENT__
  * Double
  * Default value: TBD
  * Affects how much water is lost when executing a movement action

* __HEALTH_COEFFICIENT__
  * Double
  * Default value: TBD
  * Affects how much health is lost or gained at the end of every simulation tick. 

#### Methods

* __set_coordinates__
  * Sets the x and y position of the organism. Due to this being stored on the entity, it can cause desync between sim state or issues of multiple entities in the same space.
  * ex: entity->set_coordinates(<2,-1>)

* __get_coordinates__
  * Returns the current coordinates as a 2d vector of <x,y>.

* __biology_add_chemical__
  * adds a quantity of a given chemical to the entity's biology. Calls add_chemical within Biology.

* __biology_rem_chemical__
  * removes a quantity of a given chemical from the entity's biology. Calls add_chemical within Biology.

ex.
```c++
// Suppose we had an Entity already created with the name Sam
Sam.biology_add_chemical("Chem 1", .5) // Adds .5 of chemical 1 to sams biology.
Sam.biology_rem_chemical("Chem 1", .24) // Removes .24 of chemical 1 from sams biology```

* __biology_eat__
  * Has the organism consume a quantity of food. The net amount of energy gained is affected by the genetic traits of the organism.