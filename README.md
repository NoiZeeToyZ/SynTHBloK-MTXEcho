# ECHO LOOP

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.4, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Echo.png" height="380" alt="ECHO LOOP in VCV Rack">

A stereo delay with 12 types, and a 60-second stereo looper that keeps time with your song. Versions before 2.4.3 list it in Rack's module browser as MTX-ECHO.

## First patch

1. Patch your sound into **IN L** and **IN R**, and the outputs to your mixer.
2. Check that **ON** is lit, then click a delay type.
3. Set the beat with **SUBDIV**, and the number of repeats with **REPEATS**.
4. Turn **ECHO** for the level of the delay.
5. To make a loop, click **1 BAR**, then **REC**. It stops after one bar and plays.

## Delay

| Control | What it does |
|---|---|
| **ON** | Delay on or bypassed |
| **FREEZE** | Holds the repeats |
| **WET ONLY** | Removes the clean sound, for use on a mixer's send |
| **LOOP > ECHO** | Sends the loop through the delay |
| **ECHO > LOOP** | Records the echoes into the loop too |
| **TEMPO** | 40 to 240 BPM. Fully left is FREE, with no beat. |
| **TIME** | Delay time in ms. Turn it to leave the beat. SLAP always uses it, from 20 to 300 ms. |
| **SUBDIV** | Delay time in beats. Turn it to go back to the beat. |
| **REPEATS** | How many repeats |
| **TONE** | Dark to bright |
| **MOD** | Wobble |
| **SPACE** | Reverb on the repeats |
| **ECHO** | Level of the delay. The clean sound stays at full level. |
| **LOOP** | Level of the loop |
| **MASTER** | Output level, up to +6 dB |

**Types:** CLASSIC, 2290, 2290 MOD, ANALOG, TAPE, LO-FI, DYNAMIC (ducks under your playing), REVERSE, PING-PONG, SLAP, CRYSTAL (octave shimmer) and SPACE.

## Presets

**U1** to **U8** are your own. Press **STORE**, then click a slot to save, or click a slot to load it.

Right-click, **Built-in presets**, for 48 more: DRUMS, SYNTH, CINEMATIC, DUB, LO-FI and RHYTHM, with 8 each.

## Looper

| Control | What it does |
|---|---|
| **REC** | Starts a recording, and stops it when pressed again. If there is already a loop, it records a new one in its place. |
| **PLAY** | Plays or stops |
| **ONCE** | Plays one time, then stops |
| **UNDO** | Brings back the loop you last recorded over, and swaps back if pressed again. While recording, it throws the recording away. |
| **CLEAR** | Empties the looper |
| **FREE**, **1 BT** to **8 BAR** | How long to record. FREE records until you press REC or PLAY. |
| **COUNT** | Waits 1 to 4 beats before recording |
| **MON**, **LVL** | MON plays your input and silences the loop. LVL plays the loop. |
| **RUN**, **RESET** | Stop and start the loop and the echo, and send the loop back to its start |

The loop is saved with your patch.

## The pads

Each pad is one eighth of the loop, and the bright pad shows where the loop is.

- **JUMP:** click a pad to play from that point
- **GATE:** click a pad to silence that part. Right-click to accent it.

**CHOP** makes the loop repeat a short piece from where it is playing, from 1/8 of the loop to all of it.

**VIEW** changes the picture: waveform, spectrum or scope. In the waveform view, scroll over the loop to zoom in, up to 32 times.

## Jacks

| Jack | What it does |
|---|---|
| **IN L**, **IN R** | Audio in. A mono cable in L feeds both sides. |
| **CLOCK** | Clock, 1/16 notes. Right-click, **Clock pulse length**, for 1/8 or 1/4. |
| **RUN** | A gate runs the loop and the echo while it is high. A short trigger stops or starts them. |
| **RESET** | A trigger sends the loop back to its start |
| **REC**, **PLAY**, **ONCE**, **UNDO**, **CLEAR** | A trigger presses that looper button |
| **L**, **R** | Audio out |

Right-click, **Trails on bypass**, to choose whether the repeats ring out when you turn the delay off.

## In this repo

Module: **ECHO LOOP**. Code as in SynTHBloK 2.4.4:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/EchoLoopUi.hpp`](src/EchoLoopUi.hpp)
- [`src/Echo_dsp.hpp`](src/Echo_dsp.hpp)
- [`src/FxEditScreen.hpp`](src/FxEditScreen.hpp)
- [`src/FxTypes.hpp`](src/FxTypes.hpp)
- [`src/JackLed.hpp`](src/JackLed.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/KnobTicks.hpp`](src/KnobTicks.hpp)
- [`src/Matrix8_ui.hpp`](src/Matrix8_ui.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztLook.hpp`](src/NztLook.hpp)
- [`src/NztSoftKey.hpp`](src/NztSoftKey.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/NztWordKey.hpp`](src/NztWordKey.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/PolishTheme.hpp`](src/PolishTheme.hpp)
- [`src/SharedSlot.hpp`](src/SharedSlot.hpp)
- [`src/SongLink.hpp`](src/SongLink.hpp)
- [`src/SynTHBloKEcho.cpp`](src/SynTHBloKEcho.cpp)
- [`src/UserHold.hpp`](src/UserHold.hpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-MTXEcho/commits): updates from SynTHBloK
- [Every change to `src/SynTHBloKEcho.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKEcho.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
