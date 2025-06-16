# BlockWrapper \[interface]

Lambda function optionally used by [Placer](https://github.com/dairycultist/Lactose-Utility-StAPI/wiki/Placer) to dynamically determine the block to be placed.

## Abstract methods to override

- `getBlock(int x, int y, int z, int prevBlock)`