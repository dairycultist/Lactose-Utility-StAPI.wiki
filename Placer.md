# Placer \[abstract]

## Methods

- `fillRect(...)`
- `hollowRect(...)`

> [!TIP]
> The rect utilities are implemented by using `placeBlock` and so need not be overridden.

## Abstract methods to override

- `placeBlock(int x, int y, int z, int blockId)`
- `placeBlock(int x, int y, int z, int blockId, int meta)`
- `placeBlock(int x, int y, int z, BlockWrapper block)`