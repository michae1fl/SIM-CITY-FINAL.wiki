## PURPOSE
This component manages the city's layout, cell relationships, and pollution levels.

## DATA STORAGE AND MAINTENANCE
* Stores cells in a 2D vector (allCells).
* Tracks subsets of cells (allResidents, allCommerce, allIndustries).
* Maintains pollution levels in a 2D integer vector.

## FUNCTIONALITY
* `addCell()`: Adds cells to the map based on their type.
* `spreadPollution()`: Uses BFS to propagate pollution from industrial zones.
* `getTotalPopulation()`, `getTotalPollution()`: Calculates metrics over specified regions.
