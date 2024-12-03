## PURPOSE

The main program orchestrates the overall simulation. It handles initialization, simulation progression, and final output.

## DATA STORAGE AND MAINTENANCE
- Stores refresh rates and simulation limits as integers.
- Coordinates data flow between Map, Cell, and other components.

## FUNCTIONALITY
- Reads configuration using the `setMaps()` function.
- Manages the simulation loop:
  - Calls `simulateGrowth()` to update the map state.
  - Periodically invokes printState() for output.
- Once growth simulation has stopped:
  - Calls `printState()` for Final State
  - Calls `spreadPollution()` and `printPollutionMap()` to simulate and show how pollution spread during growth.
  - Requests the user to input specific x1, x2, y1, y2 values for closer inspection, then calls `printState(x1, x2, y1, y2)` and `printPollutionMap(x1, x2, y1, y2)` on the specified coordinates.

[back to Home](Home)