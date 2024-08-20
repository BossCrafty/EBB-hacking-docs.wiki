# The NES Palette
Precursor to this whole thing that you only need to read if you aren't aware of how NES palettes work in general: Unlike the snes and later consoles, the NES has a preset global palettes built into the hardware, consisting of 64 possible values. When NES games choose their palettes for maps and sprites, they simply choose which entries from the master palette to use.

![nes palette](https://github.com/user-attachments/assets/6492b4d4-0e07-4701-8b7c-19a1ff74f46c)

# Map Palettes in EBB
Anyway, the palettes for the overworld map in EBB are located from `$29000` to `$291FF`, IGNORING THE iNES HEADER. (with header they start at $29010 bla bla bla.) Each Palette is a string of 16 bytes, aka 4 subpalette slots with 4 bytes each. There are 32 palettes total.

![palettes in hex editor](https://github.com/user-attachments/assets/168ef511-245e-46a8-9271-97f06c873c51)


As it goes with NES games, the first color (background color) of each subpalette must be the same, and in EBB they're all `0F`, which is black. However, notice how the 1st byte of every 4th subpalette (AKA the 13th byte of each palette) is different? Also, notice how the 15th byte of each palette (3rd byte of every 4th subpalette) is almost always something larger than `40`? 

![palettes highlighted in hex editor](https://github.com/user-attachments/assets/2e7cea5f-5db1-4e38-a6d5-6942b69f7f3c)


The 15th byte is what caught my eye in the first place, because the biggest NES palette value is `3F`. Catador helped me with some research, which you can find here: https://discord.com/channels/788839194197360654/809113956576264222/975914606860062792 (this is in the PK Hack server).

First off, when the game actually loads a palette into the PPU to use, that 15th byte is always replaced with color `30`, which is white. So it's basically hardcoded to white throughout the entire game. You can see this if you run around the world with a palette veiwer open, Indoors, in the city, in the train tunnel, on mt itoi... always white.

It turns out this byte controls which Chunk is repeated outside of bounds. If you're familiar with EarthBound for the snes, you probably know that the tile repeated out of bounds there is just the first tile in the tileset. But here in Earth Bound Beginnings, that repeated Chunk (which is 64 by 64 pixels) is controlled with this byte.

Inside of buildings, out of bounds is just black. This *happens* to be the first chunk of the tileset, but what if we change that byte in the palette? Here's Ninten's house, which uses palette 30

![indoors normally](https://github.com/user-attachments/assets/cb4ca847-cff2-493f-95e4-60fd142dc689)


The 15th byte of palette 30 is `40`. What if we change that to `41`?

![indoors when 0x41](https://github.com/user-attachments/assets/cac9a8df-9602-4c24-854b-adb459f8fe64)


Now the repeating chunk is the 2nd one in the tileset, which we can confirm by looking at the map editor

![0x41 equals the 2nd chunk](https://github.com/user-attachments/assets/c99f3174-04fd-468d-9970-bb5bb84b5bfc)

Here's what it looks like if we set the repeated chunk in Ninten's house to `01`:

![indoors when 0x01](https://github.com/user-attachments/assets/56de3fe6-ebbe-4d15-9be9-9824ee24c43c)


Meanwhile I have no idea what the 13th byte is for. I tried changing it and reloading rooms and nothing changed that I could tell. According to some early research by Catador it might have some unused functionality for bankswitching that later went unused?