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

The environment is a component of the simulation responsible for providing constraints and resources to the agent's surroundings in order to drive interaction and promote evolution through subjecting them to unique difficulties. The environment, in its most basic form, is a 2D array of values that represents some aspect of the surrounding.

Creating and using the environment can be done through utilizing the "Environment" class to initialize a new environment, recommended as so:
```
#include "Environment.h"

int size_x, size_y;
Environment *env = new Environment(size_x, size_y); // construct the current environment.
```

An environment is comprised of Tile objects containing a dynamic number of values that represent whatever is needed by the agent.

## Tile

A tile is a singular element of the 2D array, responsible for holding the values of the environment that arbitrarily represent whatever is needed of the information inside. Accessing information from a tile can be done like so:

```
#include "Environment.h"
#include "MathVector.hpp"

int size_x, size_y;
Environment *env = new Environment(size_x, size_y); // construct the current environment to the specified size.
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

Displayed as a .bmp file in black and white, it looks like this. Each pixel is a value sampled from the noise at that respective (x,y) position on the image.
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

## Temperature & Moisture

Temperature and moisture values are available within the environment as well, adding extra conditions and loose "biome"-esque aspects to the environment. Temperature and moisture are generated from noise, similar to already-existing arbitrary height values. There is a key difference to temperature from height and moisture though, it has a dynamic aspect that is updated every tick. At simulation initialization, every tile is populated with a value for the baseline average temperature and a multiplier for that tile, each tick, a positional value is incremented diagonally, and the values from the previous temperature noise are sampled, then multiplied and added to the base to give variance to the tile's temperature each tick, giving the appearance of 'moving' temperature noise. The temperature and moisture values can be integrated into the agents as further external stimuli and pressures.

# Resources

Resources are consumable energy sources distributed across the simulation grid. Agents must locate and consume resources to maintain their energy and water levels. The resource system is designed to reward active foraging behavior and to create spatial pressure that drives movement and evolution.

## ResourceNode

A ResourceNode represents a single source of energy at a fixed position on the grid. Each node has a type (FOOD, WATER, MINERAL, PLANT, or CUSTOM), a current energy value, and a maximum capacity. Non-renewable nodes deplete permanently once consumed. Renewable nodes regenerate at 1% of their maximum energy per tick, and persist in the simulation even when empty so they can recover over time.

Every node is assigned a unique monotonically increasing ID at construction, which is used by the persistence system to track individual resources across save and load cycles.

```cpp
#include "resource_node.h"

ResourceManager mgr;
ResourceNode* food = mgr.createResource({5, 10}, ResourceType::FOOD, 0.8, /*renewable=*/true);

food->consume(0.3);  // Returns actual consumed amount (may be less if near empty)
food->update(1.0);   // Regenerate based on time delta
```

## ResourceManager

The ResourceManager owns all ResourceNode instances in the simulation and provides spatial query methods used by agent perception and the AI decision loop. Resources are held via `unique_ptr` so the manager is the sole owner, and non-owning raw pointers are handed out for read or consume operations.

### Spatial Queries

Two distance functions are used depending on context. Manhattan distance is used for `isInRange` checks (grid-aligned movement), while Euclidean distance is used for `findNearestResource` to give smooth proximity ordering.

`findResourcesInRange` returns all non-depleted resources within a given interaction radius. `findNearestResource` returns the single closest non-depleted resource, with an optional maximum range cap (0 = unlimited). Both skip depleted non-renewable nodes automatically.

### Lifecycle Management

`removeDepletedResources` applies the erase-remove idiom to clear out non-renewable nodes that have reached zero energy. Renewable nodes are intentionally retained even when empty, as they will eventually regenerate.

# Persistence

The persistence system saves and loads the full simulation state to and from a PostgreSQL database, enabling long-running experiments to survive restarts and providing a historical record for visualization and analysis.

## SaveManager

The SaveManager handles all database I/O for saving and loading simulation state. It serializes agents (position, energy, genome, fitness statistics), resource nodes (position, type, energy, renewability), environment dimensions, and the circular buffer of recent tick history. Saves are performed inside a single database transaction: existing data for the target slot is deleted and replaced atomically to prevent partial writes.

Slots are identified by a string name. The same slot name can be saved to multiple times; each save replaces the previous contents of that slot.

```cpp
auto db = std::make_shared<DBConnector>(DBConnectionParams::fromEnv());
auto sm = std::make_shared<SaveManager>(db);
sm->initSchema("db/schema.sql");  // Idempotent — safe to call on every startup

SimulationSavePayload payload;
payload.slotName    = "manual_save_1";
payload.description = "Before reproduction event";
payload.tick        = sim.currentTick();
payload.agents      = buildAgentSnapshots();
payload.resources   = mgr.getAllResources();

sm->save(payload);
```

## AutoSave

The AutoSave system wraps SaveManager with a tick-driven rotating slot pool. It is configured with an interval (save every N ticks) and a maximum pool size. When the pool is full the oldest slot is overwritten, so only the most recent N auto-saves are retained at any time.

AutoSave is designed to be called unconditionally on every tick. It only performs a save when the interval is due, and only invokes the payload builder lambda at that point, avoiding the cost of snapshotting state on every tick.

```cpp
AutoSaveConfig cfg;
cfg.intervalTicks = 3;
cfg.maxAutoSaves  = 5;
cfg.slotPrefix    = "autosave";

auto autoSave = std::make_shared<AutoSave>(sm, /*loadConfigFromDB=*/false);
autoSave->configure(cfg);
sim.enableAutoSave(autoSave);

// Inside the tick loop:
autoSave->tick(currentTick, [&]() {
    return buildPayload(sim, mgr);
});
```

## Database Schema

The schema is defined in `db/schema.sql` and applied once via `SaveManager::initSchema`. All `CREATE TABLE` statements use `IF NOT EXISTS`, making the schema idempotent across restarts. The primary tables are:

* `save_slots` — one row per named save with metadata (tick, timestamp, world dimensions, aggregate statistics)
* `agents` — one row per agent per save slot containing position, energy, genome bytes, and fitness metrics
* `resources` — one row per resource node per save slot containing position, type, energy levels, and renewability flag
* `tick_history` — serialized circular buffer entries for recent tick state snapshots
* `auto_save_config` — persisted auto-save settings so configuration survives restarts

# Data Visualization

The data visualization module reads simulation history from the database and renders it as terminal-based ASCII charts. It is decoupled from the simulation runtime, running as a separate executable that polls the database independently.

## DataVisualizer

DataVisualizer queries the `save_slots` table to build a time series of simulation snapshots. It renders two ASCII line charts: agent count over time and total environment energy over time. Data can also be exported to CSV for analysis in external tools.

```cpp
auto db = std::make_shared<DBConnector>(DBConnectionParams::fromEnv());
DataVisualizer viz(db);

auto history = viz.fetchHistory(/*limit=*/60);
viz.plotAgentCount(history);
viz.plotTotalEnergy(history);
viz.exportToCSV(history, "simulation_stats_out.csv");
```

## LiveVisualizer

LiveVisualizer combines DataVisualizer with a polling loop to produce a continuously updating terminal dashboard. It clears the screen and redraws the summary table and ASCII charts at a configurable interval. The process blocks until interrupted with Ctrl+C.

The live visualizer and the main simulation executable are run simultaneously in separate terminals, allowing real-time observation of a running simulation without modifying the simulation process itself.

```
# Terminal 1 — run the simulation (from project root)
./build_main/main_exe

# Terminal 2 — watch it live (defaults: poll every 2s, show last 60 ticks)
./build_main/data_visualization/live_visualizer_tool 2 60
```

Displaying it as a .bmp again, the result appears a lot more 'natural', and fitting of an environment. Full integration of perlin noise into the environment is still needed, but at current, we can iterate through each tile of the environment, sample the noise, and store it in the tile after the environment is constructed.