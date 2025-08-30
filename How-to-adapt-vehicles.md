# Introduction
Soundize allows the use of a new audio engine for GTA San Andreas sounds, FMOD. In the case of vehicles, this enables audio similar to triple-A games, where, for example, each RPM track is a loop with crossfading, realistically simulating the sound of a real car.

It is recommended that you look at the mod files, or download a sound pack, or an adapted car, to get a practical idea of ​​what the files are like, as it is very simple and self-explanatory, this page is intended to explain better in case something is not clear.

## Assetto Corsa

The good news is that the mod was created based on the open-source Assetto Corsa project, so you can use sounds from mods for Assetto Corsa, or learn how to create new sounds for GTA San Andreas cars using simply the same methods used to create sounds for Assetto Corsa, thus bringing both modding communities together.

## Creating sounds from scratch

If you are creating new sounds (banks), you need to use specifically [FMOD Studio 1.08.12](https://www.fmod.com/download) (other versions may not work) and create them based on the [official Assetto Corsa FMOD Studio project](https://drive.google.com/file/d/1Le1Nh_OTquiBk2hFRU5NLBEsu887-5Nt/view?usp=sharing).

## Using sounds from Assetto Corsa native game or mods

You may notice that the sounds of the vehicles in the game, and their mods, work based on a ".bank" and a "GUIDs.txt" files. Soundize is so user-friendly that you can literally just drag both files into any modloader folder, and that's it, you have a bank installed! But you still need a few more steps:

## Bank's .ini

This file is intended to contain specific settings and tweaks for a bank, not for a vehicle, as each bank can be reused across multiple vehicles.

The .ini file must have the same name as the .bank file in the same folder.

Normally, you won't need to configure anything.

```
[Event]
EngineExtEvent = event:/cars/<name>/engine_ext
BackfireExtEvent = event:/cars/<name>/backfire_ext
GearExtEvent = event:/cars/<name>/gear_ext

[Tweaks]
ForceFadeDistance =
MultMaxDistance =
```
You generally never need to change `Event` settings. Using `<name>` it will use the bank file name, since normally all banks use the event name exactly as the bank name.

`ForceFadeDistance` (changes volume in max distance in meters) and `MultMaxDistance` (multiplies the max distance defined on Soundize.ini, for example 2.0 for 2 times longer distance) controls the sound max distance differently, but basically does the same thing. In future updates the "ForceFadeDistance" may be removed.

Using a distance limit is useful for banks that come configured with an excessively high distance (usually mods for Assetto Corsa), also because vehicles are removed from the GTA SA map in a relatively short distance ([MixSets](https://www.mixmods.com.br/2022/03/sa-mixsets/) improves it), this avoids sounds stopping out of nowhere when vehicles are despawned.

## Soundize files

...