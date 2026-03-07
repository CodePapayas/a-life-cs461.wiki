# Developer Setup

## Requirements

* CMake 3.16+
* C++17 compiler
* PostgreSQL 14+ client libraries (`libpq`)
  * macOS: `brew install postgresql@14`
  * Ubuntu: `sudo apt install libpq-dev`
* `cmake` and `make` available on PATH

## Environment Variables

DB connection is configured entirely through environment variables. Set these before building or running:

```
export ALIFE_DB_HOST=localhost
export ALIFE_DB_PORT=5432
export ALIFE_DB_NAME=alife_sim
export ALIFE_DB_USER=<your_user>
# ALIFE_DB_PASSWORD is optional if using peer/trust auth
```

`DBConnectionParams::fromEnv()` reads these at runtime. No hardcoded credentials anywhere in the codebase.

## Build System

The project uses CMake with subdirectory modules:

* `decision_center/` — (built as `decision_center` static lib)
* `persistence/` — save/load system (built as `alife_persistence` static lib)
* `data_visualization/` — visualizer tools (built as `data_visualization` static lib + two executables)
* Root `CMakeLists.txt` — wires everything into `main_exe`

To build everything:

```
mkdir -p build_main && cd build_main
cmake ..
make -j4
```

Always run executables from the **project root** — relative paths like `db/schema.sql` are resolved from the working directory, not the binary location.

## Project Structure

```
include/          Public headers (resource_node, circular_buffer, fitness_calculator, save_manager, auto_save, db_connector)
src/              Implementations for persistence-layer classes
source/           Simulation core (Simulation.cpp, Environment.cpp)
decision_center/  Brain and biology modules
perception_movement/ Perception and movement modules
data_visualization/  ASCII chart visualizer and live dashboard
db/               PostgreSQL schema (schema.sql)
test/             Integration and unit tests
```

## Adding a New Module

1. Create a subdirectory with its own `CMakeLists.txt` defining a static library target.
2. Add `add_subdirectory(<name>)` to the root `CMakeLists.txt`.
3. Add `target_link_libraries(main_exe PRIVATE <target>)` in the root `CMakeLists.txt`.
4. Add include paths via `include_directories()` or `target_include_directories()`.


# Project Conventions