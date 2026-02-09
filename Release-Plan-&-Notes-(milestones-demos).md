# Release Plan

## March 8th

Our goal is to have a minimum viable product finalized by March 8th. This MVP will showcase the simulation at a much smaller scale and work as a proof of concept for our design architecture.

# Notes

## February 4

The team recognized that not having all branches consolidated is proving to be a considerable blocker. The team has made the decision to divert all available members to 'Getting a boy on the screen' by February 11th. This means having being able to render the environment, place an entity in that environment, and watch it interact. 

To achieve this, we have compiled a list of tasks that must be completed.

1. Merge all branches (entity, brain, environment, resource/runtime, perception/movement)
2. Construct a Simulation class that can access each module
3. The simulation constructs a simple environment of 20x20 tiles
4. The simulation displays this environment to CLI
5. The simulation initializes a resource manager
6. The resource manager populates the environment with random resource nodes
7. The simulation can view tiles and resource data
8. The simulation can display this to the CLI
9. The simulation can construct an entity
10. The entity can construct a biology
11. The biology can produce a valid genome
12. The Entity can construct a valid brain (based on genome? Or fixed at this stage).
13. The simulation can access the entity and see attributes
14. The simulation displays the environment to the CLI (with entity).

Boy is on the screen



