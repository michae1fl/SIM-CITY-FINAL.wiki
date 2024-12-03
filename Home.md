Welcome to the SIM-CITY-FINAL wiki!

## OVERVIEW

The Sim City project is a simulation-based program that models the growth of a city over time using C++. This system simulates residential, commercial, and industrial zones with unique growth rules influenced by resources (workers and goods), pollution levels, and population caps on different Residential Cell Types. The city layout and initial conditions are defined in a configuration file, and the simulation progresses through time steps until stability or a time limit is reached.


## MAJOR FUNCTIONALITY COMPONENTS

1. **Main Program**:
 - Manages overall flow, including configuration setup and simulation loop.
 - Coordinates between components to progress the simulation.

2. **Map Management**:
 - Stores and manages the layout and state of the city.
 - Handles operations on cells and zones, including pollution spreading and growth simulation.

3. **Cell Definition**:
 - Represents individual cells in the simulation, including their type, population, and zone-specific attributes.
 - Implements functionality for population growth and type-specific rules.

4. **Configuration Handling**:
 - Reads configuration files to initialize the simulation.
 - Validates input and prepares the map layout.

5. **Growth Logic**:
 - Defines and applies growth rules for residential, commercial, and industrial zones.
 - Tracks resource allocation like workers and goods.

6. **Visualization and Printing**:
 - Outputs the current state of the city map and pollution levels.
 - Allows users to view detailed analysis of specific regions.

## HOW COMPONENTS WORK TOGETHER

The simulation begins with the Main Program, which loads configuration data through the Configuration Handling component. This data initializes the Map Management component, creating cells using the Cell Definition module. The Growth Logic component processes the rules for each zone type during the simulation loop, updating data stored in the map. Finally, the Visualization and Printing component displays results at user-specified intervals or on request.

## MAJOR DATA STRUCTURES
 - **2D Vector (Grid)**: Represents the city map, storing pointers to Cell objects.
 - **Queue (BFS)**: Used for spreading pollution efficiently.
 - **Vectors**: Store subsets of cells grouped by type (e.g., residential, industrial).
 - **Enums**: Used for zone and residency type definitions.

## SYSTEM DIAGRAM

### CELL CLASS
![CELL CLASS UML](https://github.com/user-attachments/assets/efb89c54-844e-410f-ac63-636f32b2c536)

### MAP CLASS
![MAP CLASS UML](https://github.com/user-attachments/assets/88aa0923-9274-4aa4-bfd2-0d50702838d7)
