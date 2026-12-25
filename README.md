# CC-4K Cartridge Firmware

This firmware allows the Chameleon Cart to be flashed with a standard 4KB game. Use this firmware if you want to test or publish a 4KB game using the Chameleon Cart.

## Assembling with dasm

`cc-4k.asm` includes the three parts in order. Before the first run you must edit cc-4k.asm to replace game.bin with the full file path of the 4k game. Optionally you may also change the output name from game-cc-4k.elf, but it should retain the .elf extension so the flash tool can use it.

```
dasm cc-4k.asm -f3 -ogame-cc-4k.elf
```

The resulting `game-cc-4k.elf` is a flat image of `pre + ROM + post`
ready to be flashed.
