## PURPOSE

The main program orchestrates the overall simulation. It handles initialization, simulation progression, and final output.

## DATA STORAGE AND MAINTENANCE
- Stores refresh rates and simulation limits as integers.
- Coordinates data flow between Map, Cell, and other components.

## FUNCTIONALITY
- Reads configuration using the setMaps() function.
- Manages the simulation loop:
- Calls simulateGrowth() to update the map state.
- Periodically invokes printState() for output.

[back to Overview](Overview)