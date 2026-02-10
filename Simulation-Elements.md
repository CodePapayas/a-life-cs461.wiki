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

The environment is a component of the simulation responsible for providing constraints and resources to the agent's surroundings in order to drive interaction and promote evolution through subjecting them to unique difficulties. The environment, in its most basic form, is a 2D array of values that represents some aspect of the surrounding. For our project, we have complicated this concept slightly by adding chunks and tiles, but functionally it acts the same as it's simplification.

Creating and using the environment can be done through utilizing the "Environment" class to initialize a new environment, recommended as so:
```
#include "Environment.h"

Environment *env = new Environment(); // construct the current environment.
```

The current structure of the environment, as of 2/9/2026, is as follows:
The Environment is comprised of Chunks, a Chunk is comprised of Tiles, a Tile holds data associated with the environment.

## Chunk

Chunks are a container for multiple tiles, their current necessity in the project is still yet-to-be-decided, and this section may see a rework or removal in the future. In initial concepting, these were intended to be utilized to manage environmental data at scale, by only reading/generating/updating tiles in active chunks. Due to their tentative nature at this time, this section can be overlooked.

## Tile

A tile is a singular element of the 2D array, responsible for holding the values of the environment that arbitrarily represent whatever is needed of the information inside. Accessing information from a tile can be done like so:

```
#include "Environment.h"
#include "MathVector.hpp"

Environment *env = new Environment(); // construct the current environment.
int x, y;                             // integer values for the desired tile to be accessed.
double value = env->getTileValue(Vector2d(x,y));
```

### MathVector class

The MathVector class is intended as a placeholder class until OpenGL is implemented, and is an attempt at a more intuitive way of storing and referencing coordinate positions on the environment. It is functionally a ```{float, float}``` tuple, with the addition of the ```dot()``` function for dot product vector calculation in the PerlinNoise class.

## Noise

Noise, in the context of the Environment class, is random, irrelevant, and meaningless data. We utilize a form of noise in this project, Perlin noise, to generate a widely varied, pseudo-random range of values that broadly mimic natural displacements. This is not "true" noise, as it involves sampling values from a table and associated vectors to generate the appearance of randomness, and will eventually repeat itself if sampled enough. Similarly, if given the same table of values on different runtimes, the noise will be the same for both iterations.

Sources for the code used can be found in the associated PerlinNoise.cpp file, or under the [Credits](https://github.com/CodePapayas/a-life-cs461/wiki/Licenses-&-Credits#credits) section.

### Using Perlin Noise

Same as the to the Environment class, the PerlinNoise class must be constructed before it can be sampled for values.

```
#include "PerlinNoise.hpp"

PerlinNoise noise = PerlinNoise();
```

This generates the permutation table that the noise will be generated and sampled from.
Sampling the noise is as simple as so:

```
noise.SampleNoiseLayered(Vector2d(x,y));
```

...which returns a double value for the noise at the specified vector position.

<img width="128" height="128" alt="image" src="https://github.com/user-attachments/assets/89291590-b5bc-455a-b40a-c69ea09bf588" />

Displayed as a .bmp file in black and white, it looks like this. Each pixel is a value sampled from the noise at that respective x,y position on the image.
(Note: The amplitude needed to be bumped up to 100 for the noise to be visible.)

By default, the noise returned has an octave of 1, a frequency of 1, and an amplitude of 1, ensuring the noise is as close as possible to its original value, however, this lacks granular detail and can be seen as being "too smooth" up close, and "too small" for visual understanding.

To get a better result, we can set a new frequency, amplitude, and the number of octaves we want to sample. This can be done by utilizing the respective setters for each attribute.

```
#include "PerlinNoise.hpp"

PerlinNoise2d noise = PerlinNoise2d();
noise.SetFrequency(1);
noise.SetAmplitude(200);
noise.SetOctaves(8);

noise.SampleNoiseLayered(Vector2d(x,y));
```

By changing up the frequency, amplitudes, and octaves, we can modify the end value to create far more desirable results. For each octave, we sample the current position * frequency, then multiply the result by the amplitude and add it to the previous octave sample, then reduce the amplitude by half and double the frequency until we have done all octaves. For the following example, I set the frequency to 0.01, the amplitude to 200, and the octaves to 8. 

<img width="128" height="128" alt="image" src="https://github.com/user-attachments/assets/cece42aa-7c3b-4bc1-b6cd-1911791dd9a0" />

Displaying it as a .bmp again, the result appears a lot more 'natural', and fitting of an environment. Full integration of perlin noise into the environment is still needed, but at current, we can iterate through each tile of the environment, sample the noise, and store it in the tile after the environment is constructed.