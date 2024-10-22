This is a list of games that I observed as being tricky to emulate for one reason or another, which I hope will be helpful to anyone else who wants to write an emulator for one of these consoles.

This list is by no means comprehensive; it's simply a list of games that gave me trouble or that I observed giving someone else trouble.

See also this link for some more details on some of the Genesis games: https://gendev.spritesmind.net/forum/viewtopic.php?f=2&t=1308

## Master System / Game Gear

### Ys (Japan)

Status bar rendering depends on an SMS1 VDP hardware bug related to certain bits in VDP register #2 masking out part of the nametable address

***

### Codemasters games

Uses the VDP's infrequently-used 224-line mode

***

### F-16 Fighting Falcon

Uses the TMS9918 Graphics II mode

***

### Game Gear Sonic games
### Alex Kidd: The Lost Stars

Plays PCM samples through the PSG's tone channels by rapidly adjusting their volumes

## Genesis

### Aleste
### Langrisser II

Uses VRAM-to-VRAM copy DMA

***

### Contra: Hard Corps
### Thunder Force IV

Depends on correct emulation of VRAM fill DMA

***

### Galaxy Force II

Stage select graphics depend on correctly emulating X=0 sprite masking quirks

***

### Mega Turrican

Factor 5 logo is sensitive to VINT timing

***

### Sonic 3D Blast

Special stages are sensitive to HINT timing and the HV counter

***

### Legend of Galahad

Depends on stalling the 68000 during memory-to-VRAM DMA or there will be glitched graphics in the bottom part of the screen

Depends on correct HINT counter implementation or there will be a glitchy line near the bottom of the title screen

***

### Mickey Mania

3D chase stages depend on the VDP scanning fewer sprites for the next line if forced blanking is enabled during part of HBlank

This is difficult to emulate accurately, so some emulators (including mine in a previous version) fake this by checking for a certain number of X=0 sprites at the start of the sprite attribute table after filtering to which sprites are on the current line. This doesn't work for certain demos (e.g. Titan Overdrive) but it fixes Mickey Mania

***

### The Chaos Engine / Soldiers of Fortune

Screen tearing if VDP FIFO timing is not emulated

***

### Sol-Deace

Spinning planet animation in the intro depends on VDP FIFO timing

***

### Double Clutch

Title screen graphics depend on VDP FIFO timing

***

### Sonic the Hedgehog 2
### Combat Cars

Uses double-screen interlaced mode (320x448i)

***

### Sunset Riders

Title screen animation depends on the HV counter latch bit

***

### Panorama Cotton

Sensitive to HINT timing and the HV counter

Requires correct emulation of the HINT pending flag when HINTs are disabled

***

### Monster World IV

Intro text scroll is sensitive to HINT timing

***

### Castlevania: Bloodlines

Reflection effect in Stage 2 depends on the sprite attribute table cache

***

### The Adventures of Batman & Robin

Graphical effects during the Two-Face fight depend on writes to VDP nametable address registers taking effect immediately (these registers are not latched)

Some music is prone to have buzzing/popping noises if audio resampling is inaccurate

***

### Many EA games

EA logo animation depends on officially undocumented VDP port behaviors

***

### Lemmings

Depends on correctly handling 68000 interrupt priority and acknowledging when both HINT and VINT are pending

***

### Gargoyles

Depends on the 68000 TAS instruction never writing to memory because it can't lock the bus

***

### Bass Masters Classic: Pro Edition
### Captain Planet & the Avengers

Depends on ignoring writes to higher-numbered VDP registers while the VDP is in mode 4 (SMS mode)

***

### Clue

Depends on emulating VDP FIFO timing and memory refresh delay or main menu graphics will be corrupted

***

### Super Airwolf

Depends on emulating memory refresh delay or there will be a glitched line in the intro animation

***

### Wonder Boy in Monster World
### Mega Man: The Wily Wars
### Rings of Power
### Many sports games

Uses an EEPROM flash memory chip for save data instead of battery-backed SRAM

***

### OutRunners

Requires fairly accurate VDP DMA timing or graphics will be corrupted

***

### Phantasy Star IV

Depends on emulating the mapper register at $A130F1 (controls whether ROM or SRAM is mapped to the SRAM address range)

***

### Super Street Fighter II

Only officially licensed game that uses a bank-switching mapper

***

### Battletoads

Some graphics depend on the VDP ignoring sprite Y bit 9 outside of double-screen interlaced mode

***

### Streets of Rage
### Streets of Rage 2
### After Burner II
### Earthworm Jim 2

Some music sounds wrong if YM2612 DAC crossover distortion is not emulated (aka the "ladder effect")

***

### After Burner II

Music depends on initializing all YM2612 L/R panning flags to 1

***

### Earthworm Jim

Music tempo is heavily affected by whether games can read the YM2612 busy flag from $4000-$4003 or only $4000

This is technically a difference in behavior between early Model 1 consoles (busy only at $4000) and later consoles (busy at $4000-$4003)

***

### Trouble Shooter

Has bizarre code for reading controller inputs; will not read button presses correctly if not handled properly

***

### Arkagis Revolution

Depends on the Z80 BUSACK bit in $A11100 changing almost immediately in response to writes to the Z80 BUSREQ bit in $A11100

***

### Danny Sullivan's Indy Heat

Depends on unused bits in the Z80 BUSACK register ($A11100) not all reading 0; in actual hardware they're open bus

***

### Sesame Street: Counting Cafe

Depends on the 68000 getting to execute one more instruction before handling VINT if it re-enables VINTs while a VINT is pending

***

### Alex Kidd in the Enchanted Castle

Somewhat sensitive to the sprite overflow flag in the VDP status register

***

### Triple Play 96
### Triple Play: Gold Edition

Has an unusual ROM address mapping where it expects the third MB of its 3MB ROM to be mapped to $300000-$3FFFFF ($200000-$20FFFF should be SRAM)

***

### Tyrants: Fight Through Time / Mega Lo Mania
### Ex-Mutants

Depends on the 68000 being able to read the VINT flag in the VDP status register as 1 slightly before the 68000 handles the interupt

***

### Ex-Mutants

Audio driver depends on undocumented Z80 behavior regarding how the BIT instruction sets the S and P/V flags