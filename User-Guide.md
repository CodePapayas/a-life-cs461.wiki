## Alpha User Guide: [Download PDF](alife_alpha_user_guide.pdf)


# Getting Started

This guide covers how to build and run the A-Life simulation and its associated tools.

## Prerequisites

* macOS or Linux
* CMake 3.16+
* C++17-compatible compiler (clang++ or g++)
* PostgreSQL 14+ (macOS: `brew install postgresql@14`)

## Database Setup

Create the database once before the first run:

```
psql -U <your_user> -d postgres -c "CREATE DATABASE alife_sim;"
psql -U <your_user> -d alife_sim -f db/schema.sql
```

Set the following environment variables (add to `~/.zshrc` to persist):

```
export ALIFE_DB_HOST=localhost
export ALIFE_DB_PORT=5432
export ALIFE_DB_NAME=alife_sim
export ALIFE_DB_USER=<your_user>
```

## Building

All commands are run from the project root.

```
mkdir -p build_main && cd build_main
cmake ..
make -j4
```

This produces three executables:

* `build_main/main_exe` — the main simulation
* `build_main/data_visualization/live_visualizer_tool` — real-time terminal stats dashboard
* `build_main/data_visualization/visualizer_tool` — one-shot stats snapshot

## Running the Simulation

Always run from the project root so that `db/schema.sql` resolves correctly.

```
./build_main/main_exe
```

The simulation will print environment seeding output, then run its tick loop. Auto-saves are written to the database every N ticks (configurable in `main.cpp`).

## Running the Live Visualizer

In a second terminal, also from the project root:

```
./build_main/data_visualization/live_visualizer_tool
```

Optional arguments (no brackets):

```
./build_main/data_visualization/live_visualizer_tool <poll_interval_seconds> <history_limit>
# Example: poll every 2 seconds, show last 60 ticks
./build_main/data_visualization/live_visualizer_tool 2 60
```

The live visualizer polls the database and redraws an ASCII stats dashboard in the terminal. It can be started before, during, or after the simulation runs. Press Ctrl+C to exit.

## Running Tests

Build and run the persistence test suite:

```
mkdir -p build && cd build
cmake ../persistence
make -j4
./test_persistence
./test_auto_save
```