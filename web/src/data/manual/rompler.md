Rompler plays the sounds of the sample-based synths, sound boards and cards you own: the pianos, strings, pads, basses and drum sets of countless records from the late 1980s to the 2010s. You give it copies of your own instruments' ROMs, or the library files made for them, and each patch and drum set in them becomes a preset you can play, search and automate.

Rompler is one instrument for all of them, not an emulation of any single machine. It reads what a patch is made of, its waves, layers, envelopes, filters, LFOs and effects, and plays that with its own engine.

**Solmara comes with no ROMs and no sounds for Rompler.** They belong to the makers of the instruments. Import those of instruments and libraries that you own.

## In the device chain

{{chain}}

Until you import something, Rompler has nothing to play and its display asks for your ROMs. With a sound loaded, the display shows it as northern lights, a curtain for each of its layers, with the name of the sound and of the set it is from. The two arrows beside the name step to the sound before and the next one.

## Import your sounds

1. Click Rompler's display to open its sound browser.
2. Click **Import ROMs from a folder…** at the bottom, and choose the folder your files are in.

Solmara searches that folder and every folder in it, and imports everything it knows. It recognizes files by what is in them, so it does not matter what they are called; only SysEx and Triton files must keep their endings, `.syx` and `.PCG`. You can also drop files or a folder anywhere on Solmara.

- **Keep a synth's files together.** A synth often has its sounds in one file and its waves in several others. All of them are needed, in the same import. If some are missing, Solmara tells you which files it found only a part of.
- **You import once.** The files are copied into Solmara's own folder, so you can move or delete the originals afterwards.
- **Some sounds need another library's waves.** A bank of patches for a synth plays that synth's waves, so import both. Until then the layers that play them say **Not here** on the display and are silent.

## What you can import

### Roland

| Instrument | What you get |
| --- | --- |
| JD-800 | Its patches, drum sets and waves; more patches as SysEx (`.syx`) |
| JD-990 | Its patches, drum sets and waves; more banks as SysEx (`.syx`) |
| JV-880 | Its patches and drum sets |
| JV-1080, JV-2080 | Their patches and drum sets |
| XV-3080, XV-5080 | Their patches and drum sets |
| U-110, U-220 | Their tones |
| SR-JV80 expansion boards | The patches and drum sets of each board |
| SRX expansion boards | The patches and drum sets of each board |
| SO-PCM1 cards | The patches of each card |
| SO-JD80 cards | Their waves, and the patches and drum sets that came with them as SysEx (`.syx`); many of these also play the JD-990's waves |
| SN-U110 cards | The tones of each card |

### Korg

| Instrument | What you get |
| --- | --- |
| M1 | Its waves and drums; its programs as a SysEx dump of all its memory (`.syx`) |
| M1 Plus-1 board | Its waves and programs |
| Wavestation EX | The waves the EX added |
| Triton EXB-PCM boards | Their waves; programs that play them as Triton sound files (`.PCG`) |

### Yamaha

| Instrument or library | What you get |
| --- | --- |
| SY55, SY77 | Their waves, as wave card files |
| SY99 | Its waves |
| W77 and W85 wave cards | Their waves and drums |
| DD-55C | Its 128 instruments and two drum sets |
| AVS-10 | Its twelve voices |
| PSR-260 | The voices on its panel (without the echoes and harmonies it adds to some), its game sounds, drums and percussion |
| RY30 | Its drum voices, four drum sets made of them, and two with every voice and every wave |
| RSC30 wave cards | Their waves and drums |
| Montage libraries (`.X7L`, `.X7U`) | Their performances and drum sets, FM sounds included |
| Motif XF libraries (`.X3A`) | Their voices and drum sets |
| MOXF libraries (`.X6A`) | Their voices and drum sets |

### Ensoniq

| Instrument | What you get |
| --- | --- |
| VFX, VFX-SD, SD-1 | Their programs; more banks as SysEx (`.syx`) |

### Kawai

| Instrument | What you get |
| --- | --- |
| K1 | Its waves; its sounds as SysEx (`.syx`), one at a time or in banks |

## What is not read

- **The SY55's, SY77's and SY99's own voices.** Rompler plays the waves of these synths instead, a preset for each. Most of the SY77's and SY99's voices are made with FM.
- **Combinations and multis** of the M1, the Triton and the K1: several programs stacked or split over the keys.
- **The Triton's drum programs and effects.** Its other programs play dry.
- **The U-110's and U-220's patches.** Rompler plays the tones they are made of.
- **Sounds that play waves built into an instrument,** where all you have is a library for it. A sound with some such layers is imported, and its description in the library says how many are silent. One that would be mostly silent is left out.
- **Montage, Motif XF and MOXF libraries with packed recordings,** and libraries for the Montage M, MODX and Motif XS.
- **Copy-protected or encrypted libraries.** Solmara does not get around copy protection.

## Find a sound

The browser has a set for each synth, board, card and library you have imported, under the name printed on it. Pick a set, or **All sounds** to look through everything at once. Narrow the list by kind, such as **Bass**, **Strings** or **Drums**, or type in the search field: it searches the names of the sounds and of the waves they play. Click a sound to load it.

Every imported sound is also a preset in Solmara's library, where it is found together with those of all other instruments.

## Shape a sound

The knobs start from the sound as it was made and move all of its layers together.

- **Cutoff** and **Resonance** make its filters darker or brighter, and ring more or less. A layer without a filter is not changed.
- **Attack**, **Decay** and **Release** make it come in, fall and ring out faster or slower.
- **Transpose** moves it up to three octaves down or up.
- **Effects** sets how much of the sound's own effects you hear. At 0 % the sound is dry, ready for Solmara's effects after it, and its own effects then cost no computing power.
- **Volume** sets its level.

**Character** chooses how the sound is played:

- **Original** gives envelopes and filters the curves and steps of the machine the sound was made for.
- **Clean** uses Solmara's own smooth ones.

## How close is it?

Rompler plays the recordings from the ROM itself, with the tuning, layers and settings of each patch. The laws behind those settings are measured where there was something to measure against. For some instruments parts of them, most often how long envelopes take, are set by ear. Expect the sound you remember rather than an exact copy of the instrument's output.

## Share a project

A project keeps only the names of the library and the sound, never any of the ROM's contents. Open it on another computer and Rompler is silent until the same library is imported there. To send a song to someone who does not have it, export the track as audio.
