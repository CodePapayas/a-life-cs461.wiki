# Requirements

- A visual representation that is fun to watch.
- A “genome” for each species that can evolve from mutations (different kinds?).
- Ability to start, stop, save, and load simulations.
- Starting parameters can be set. Mutation rate, ?
- Ability to skip “frames” which speeds up the simulation (don't show every iteration, and disconnect the display from the actual simulation).
- Stats available that show things like timestep, # generations, the different evolved “species” (how to tell?), relative populations of species over time, lineages, and other important factors. How did this cool worm thing evolve? Why are these boring plant things dominating the whole ecosystem? How many species do I have here?

# Scope

- Run a simulation end-to-end (start → tick loop → stop) with configurable parameters
- Instantiate an agent whose initial attributes/traits are genome-derived
- Execute a minimal decision loop using energy-costed actions (simple emergent behavior foundation)
- Assess survival/termination using basic energy/fitness/health rules
- Persist run metadata and agent/state snapshots into PostgreSQL and validate that stored data supports inspection/reconstruction of key run facts
- Demonstrate modular separation between simulation logic and backend persistence (sets up later UI + analytics integration)