# Room \[abstract]

## Instance parameters

- `int width` bounding box for placement collision
- `int height` bounding box for placement collision
- `int length` bounding box for placement collision
- `TBD` position/direction of every door

## Abstract methods to override

- `build(Random random, LocalWithRotationPlacer placer)`
- `getNextRoom(int door, Random random)`