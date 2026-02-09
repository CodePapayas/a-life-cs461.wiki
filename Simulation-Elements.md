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

***

The genome is greatly simplified in our alpha. The genome is a series of normalized floats that represent how good an entity is at something. On reproduction, these floats are truncated to 5 digits and each digit is converted to a 16 bit word. These are all concatenated together to form the entire  genome. Mutations occur as bit flips on this genome.

#### BETA

TBA  

### Health and Resources

There are 3 primary resources contained in an entities Biology: Health, Energy, and Water. These values are stored as a normalized float between 0 and 1.

#### Health

This resource is an abstraction for the organisms overall biological health. It represents the effects of aging, exposure, malnourishment, and toxins. An entity dies once its health reaches 0. 

Health can be lost or gained through natural decay or through ingestion of harmful resources.

##### Natural Decay

An entity naturally loses or gains some health at the end of every tick. This occurs by checking how much water and energy the organism has left, in relation to their Mass attribute. If the organism is considered to be dehydrated or low on energy, some damage is 'dealt' to its health. The strength of this 'damage' increases rapidly as the organism gets lower on water and energy.

##### Harmful Resources

The evironment contains chemicals which are ingested by the organism with energy. These are abstractions for minerals, nutrients, and contaminants. Each discreet chemical has an associated value in the entity's genome. This value determines whether or not the chemical increases or decreases health when consumed.

#### Energy

This resource abstracts an organism's ability to convert organic and inorganic matter into energy reserves. However, the net amount of reserves gained is determined by the "Energy Efficiency" multiplier in the genome. This is to represent how efficient the entity's digestion process is. 

Energy is lost by performing actions and ambiently from existing.

##### Action Energy Cost

Each entity performs actions with differing efficiencies and this comes in the form of energy costs. Travelling through one terrain type may only cost a little energy, while travelling through others may cost a large amount.

##### Ambient Drain

Simply existing requires energy. Every tick, the entity loses energy relative to its genetic values. This energy rate grows exponentially. This acts as a control mechanism to prevent overfitting; If a genome has 'perfect' values in every efficiency, the energy drain would be massive to maintain itself.

#### Water

Water is similar to energy, but is only drained through actions. This is a rough abstraction of temperature management.

We plan to expand on this greatly in future iterations.

### Organs

Organs are not yet implemented, but will be for our final project

## Brain

This the entity's decision center. The simulation queries each organism for its action every tick. Information about the environment and the entity itself are passed into the brain, where an action is then decided on. This action is fed back to the simulation, which then executes the action.

### Overview

The brain utilizes a convolutional neural network to make decisions. Each input is processed through many hidden layers and into a number of outputs
equal to the number of actions possible in the simulation. The brain outputs the index of the largest result, and this indicates the desired action.

### Structure

As a CNN, the structure of the brain is set during the creation of the organism and is not backprogated. However, during runtime, the weight to node mappings can change (within each layer). This emulates randomness in actual decisioning processes, and prevents entities from being stuck in a local maxima.

However, it is not purely random. Given the same sets of inputs, random testing would result in a uniform distribution of outcomes, while a deterministic method would result in a single outcome. Our method should result in a Poisson distribution, with certain outcomes favored over others.

### Genetics

Genetics largely determine the initial structure of the brain. Weights and biases are stored within the genome and a neural net is constructed from these instructions.

# Environment


