# Engine Documentation

Justin Olbrantz (Quantam) published these two docs on the music format in Mother and Earth Bound Beginnings

https://github.com/TheRealQuantam/RetroDocs/blob/main/Mother%20Music%20Format.txt
https://github.com/TheRealQuantam/RetroDocs/blob/main/EarthBound%20Beginnings%20Music%20Format%20Addendum.txt

# Things to know
The DPCM channel gets muted whenever a window/menu opens, this is due to text being stored in CHR-ROM and thus needs to be transferred with the PPU. Apparently when the PPU is reading data at the same time as the APU fetches samples, the PPU data can get corrupted. (For more info, see https://www.nesdev.org/wiki/PPU_registers#Read_conflict_with_DPCM_samples)

For some reason though, the Hippie Battle theme has DPCM drums? why is this possible???