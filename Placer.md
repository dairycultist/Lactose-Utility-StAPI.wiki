# Placer \[abstract]

- Has three basic utilities: `placeBlock(...)`, `fillRect(...)`, and `hollowRect(...)`
  - The rect utilities are implemented by using `placeBlock`; Only `placeBlock` must be implemented when extended (for every overloading!)
- Each utility is overloaded so it either takes `(int blockId)`, `(int blockId, int meta)`, or `(BlockWrapper block)`