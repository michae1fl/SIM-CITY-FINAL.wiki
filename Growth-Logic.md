## PURPOSE
Defines growth rules for different zones and updates map state accordingly.

## DATA STORAGE AND MAINTENANCE
- Keeps a record of resources (totalWorkers, totalGoods).
- Tracks previous population states for stability checks.

## FUNCTIONALITY
- `simulateGrowth()`: Iterates through zones, applying growth rules.
- `applyResidentialGrowthRules()`, `applyCommercialGrowthRules()`, `applyIndustrialGrowthRules()`: Define zone-specific conditions for growth.

[back to Home](Home)