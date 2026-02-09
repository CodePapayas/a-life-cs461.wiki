The simulation is made up of several elements.
# Agent

An "Agent" is a term used in this project for an entity or organism in our simulation. A single simulation environment will have multiple Agents that interact with each other and the environment at large. Each Entity is composed of several parts that coordinate together.

## Biology

An Entities Biology module handles the organism's genome, health and resources, and internal organs. These largely determine an Entities success rates in the environment. Over time and generations, the biology will act as (somewhat) a reward function for the neurology of the entity; decisions that are less taxing on resources will become favored during reproduction. The Biology module is largely self contained, but supplies important information to the simulation.

### Overview

The biology is queried 3 times during the main loop.

At the start of each tick, when the entity must make a decision on what to do, the biology is passed the perception object from the perception module. The biology then filters this information, using its perception genes to decide what it can and can't see. After filtering, it passes this information and its own health and resources up to the brain.

Once an action is made by the entity, the simulation passes any relevant object or event to the biology for handling. For example, if a decision to eat was made, then the biology will receive the resource and consume a proportion according to its genes. If movement was performed, the biology will drain energy and water based on its efficiency in that terrain type.

Finally, at the very end of the tick, the biology will update itself. It will run any organs and genes that it has, drain energy and water by an amount determined by its genetics, and check if it has died.

### Genome

#### ALPHA

The genome is greatly simplified in our alpha. The genome is a series of normalized floats that represent how good an entity is at something. On reproduction, these floats are truncated to 5 digits and each digit is converted to a 16 bit word. These are all concatenated together to form the entire  genome. Mutations occur as bit flips on this genome.

##### BETA

TBA  

### Health and Resources

There are 3 primary resources contained in an entities Biology: Health, Energy, and Water.
### Organs

## Brain

### Overview

### Structure

### Genetics
# Environment


