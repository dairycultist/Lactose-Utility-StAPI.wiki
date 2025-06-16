# StructureFeature \[extends Feature]

## Instance parameters

- `Room initialRoom` The first room that is placed, and the 'seed' for all following rooms
- `int maxDepth` maximum depth for recursive room placement; not every branch may reach this depth due to placement failure
- `int y` the y-position for the initial room's placement
- `boolean fromSurface` if true, the surface height is added to `y`
- `int chance` the chance of the structure being placed (for every chunk, if random(chance) == 0 then place structure)