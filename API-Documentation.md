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

### ResourceNode

Located in `include/resource_node.h` and `src/resource_node.cpp`.

#### Methods

* __getPosition__
  * Returns the grid position of this resource as a `Position` struct (`{int32_t x, int32_t y}`).

* __getType__
  * Returns the `ResourceType` enum value: `FOOD`, `WATER`, `MINERAL`, `PLANT`, or `CUSTOM`.

* __getEnergyValue__
  * Returns the current available energy as a `double`. Decreases as the resource is consumed.

* __getMaxEnergy__
  * Returns the maximum energy capacity this node was initialized with.

* __isDepleted__
  * Returns `true` if current energy is at or below 0.

* __isRenewable__
  * Returns `true` if the node regenerates over time.

* __getID__
  * Returns the unique `uint64_t` identifier assigned at construction.

* __consume__
  * `double consume(double amount)`
  * Extracts up to `amount` energy from the node. Returns the actual amount consumed, which may be less than requested if the node is nearly empty.

* __update__
  * `void update(double deltaTime)`
  * Regenerates energy proportional to `deltaTime` if the node is renewable and not at max capacity. Should be called once per tick by the simulation loop.

* __isInRange__
  * `bool isInRange(const Position& agentPos, int32_t interactionRange = 1) const`
  * Returns `true` if the Manhattan distance between the resource and `agentPos` is within `interactionRange`.

### ResourceManager

Located in `include/resource_node.h` and `src/resource_node.cpp`.

#### Methods

* __createResource__
  * `ResourceNode* createResource(Position pos, ResourceType type, double energyValue, bool renewable = false)`
  * Constructs a new ResourceNode, transfers ownership to the manager, and returns a non-owning pointer for immediate use.

* __findResourcesInRange__
  * `vector<ResourceNode*> findResourcesInRange(const Position& pos, int32_t range)`
  * Returns all non-depleted resources within Manhattan distance `range` of `pos`.

* __findNearestResource__
  * `ResourceNode* findNearestResource(const Position& pos, int32_t maxRange = 0)`
  * Returns the closest non-depleted resource by Euclidean distance. Pass `maxRange = 0` for an unlimited search. Returns `nullptr` if nothing is found.

* __removeDepletedResources__
  * `size_t removeDepletedResources()`
  * Removes non-renewable resources that have been fully consumed. Renewable nodes are retained. Returns the number of nodes removed.

* __getAllResources__
  * `vector<ResourceNode*> getAllResources() const`
  * Returns non-owning pointers to every resource currently tracked. Used by the save system to snapshot resource state.

* __getTotalEnergy__
  * Returns the sum of current energy across all tracked resources.

* __update__
  * `void update(double deltaTime)`
  * Calls `update(deltaTime)` on every tracked resource. Should be called once per tick.

### SaveManager

Located in `include/save_manager.h` and `src/save_manager.cpp`.

#### Methods

* __initSchema__
  * `void initSchema(const std::string& schemaPath)`
  * Reads and applies the SQL schema file at `schemaPath`. All statements use `IF NOT EXISTS` so this is safe to call on every startup. Must be called before any save or load operations.
  * ex: `sm->initSchema("db/schema.sql")`

* __save__
  * `int save(const SimulationSavePayload& payload)`
  * Writes a full simulation snapshot to the database under `payload.slotName`. If a slot with that name already exists it is replaced atomically. Returns the new slot ID on success or -1 on failure.

* __load__
  * `bool load(const std::string& slotName, SimulationSavePayload& outPayload)`
  * Populates `outPayload` with the state stored under `slotName`. Returns `false` if the slot does not exist.

* __listSaves__
  * `vector<SaveSlotInfo> listSaves() const`
  * Returns metadata for all save slots, most recent first.

* __deleteSlot__
  * `bool deleteSlot(const std::string& slotName)`
  * Removes the named slot and all its associated agent, resource, and history rows.

### AutoSave

Located in `include/auto_save.h` and `src/auto_save.cpp`.

#### Methods

* __configure__
  * `void configure(const AutoSaveConfig& cfg)`
  * Applies a new configuration and persists it to the database. `AutoSaveConfig` fields: `intervalTicks` (save every N ticks), `maxAutoSaves` (rotating pool size), `slotPrefix` (slot name prefix), `enabled`.

* __tick__
  * `bool tick(uint64_t currentTick, function<SimulationSavePayload()> payloadBuilder)`
  * Should be called once per simulation tick. Invokes `payloadBuilder` and performs a save only when the interval is due. Returns `true` if a save was performed this tick.

* __forceSave__
  * `int forceSave(const SimulationSavePayload& payload)`
  * Saves immediately regardless of the tick interval. Returns the slot ID.

* __stats__
  * `const AutoSaveStats& stats() const`
  * Returns the latest auto-save statistics: last save tick, total saves done, current slot index, and any error message.

* __loadLatest__
  * `bool loadLatest(SimulationSavePayload& outPayload) const`
  * Loads the most recent auto-save into `outPayload`. Returns `false` if no auto-saves exist.

### DataVisualizer

Located in `data_visualization/DataVisualizer.hpp` and `data_visualization/DataVisualizer.cpp`.

#### Methods

* __fetchHistory__
  * `vector<SnapshotData> fetchHistory(int limit = 50)`
  * Queries the database for the most recent `limit` save snapshots. Returns a time-ordered vector of `SnapshotData` structs containing tick, timestamp, agent count, resource count, total energy, and average fitness.

* __plotAgentCount__
  * `void plotAgentCount(const vector<SnapshotData>& data) const`
  * Renders an ASCII line chart of agent count over time to stdout.

* __plotTotalEnergy__
  * `void plotTotalEnergy(const vector<SnapshotData>& data) const`
  * Renders an ASCII line chart of total environment energy over time to stdout.

* __exportToCSV__
  * `void exportToCSV(const vector<SnapshotData>& data, const string& filepath) const`
  * Writes snapshot history to a CSV file at `filepath` for use in external analysis tools.

### LiveVisualizer

Located in `data_visualization/LiveVisualizer.hpp` and `data_visualization/LiveVisualizer.cpp`.

#### Constructor

```cpp
LiveVisualizer(std::shared_ptr<DBConnector> db, int pollIntervalSeconds = 2, int historyLimit = 60);
```

`pollIntervalSeconds` controls how often the display is refreshed. `historyLimit` controls how many recent ticks are shown in the charts.

#### Methods

* __run__
  * `void run()`
  * Blocks and loops indefinitely, clearing the terminal and redrawing the summary table and charts at each poll interval. Exits cleanly on Ctrl+C (SIGINT).