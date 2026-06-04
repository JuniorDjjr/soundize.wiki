# Introduction
Soundize allows the use of a new audio engine for GTA San Andreas sounds, FMOD. In the case of vehicles, this enables audio similar to triple-A games, where, for example, each RPM track is a loop with crossfading, realistically simulating the sound of a real car.

It is recommended that you look at the mod files, or download a sound pack, or an adapted car, to get a practical idea of ​​what the files are like, as it is very simple and self-explanatory, this page is intended to explain better in case something is not clear.

**Generally, you don't need any tool other than a text editor!**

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
EngineExtVolume = 1.0

BackfireExtEvent = event:/cars/<name>/backfire_ext
BackfireExtVolume = 1.0

GearExtEvent = event:/cars/<name>/gear_ext
GearExtVolume = 1.0

EngineIntEvent = event:/cars/<name>/engine_int
EngineIntVolume = 1.0

BackfireIntEvent = event:/cars/<name>/backfire_int
BackfireIntVolume = 1.0

GearIntEvent = event:/cars/<name>/gear_int
GearIntVolume = 1.0

TurboEvent = event:/cars/<name>/turbo
TurboExtVolume = 1.0
TurboIntVolume = 1.0

[Parameter]
RPMParameter = rpms
ThrottleParameter = throttle
GearStateParameter = state
TurboBoostParameter = boost
TurboBovParameter = bov

[Tweaks]
ForceFadeDistance =
MultMaxDistance =
```
You generally never need to change `Event` settings. Using `<name>` it will use the bank file name, since normally all banks use the event name exactly as the bank name.

`ForceFadeDistance` (changes volume in max distance in meters) and `MultMaxDistance` (multiplies the max distance defined on Soundize.ini, for example 2.0 for 2 times longer distance) controls the sound max distance differently, but basically does the same thing. In future updates the "ForceFadeDistance" may be removed.

Using a distance limit is useful for banks that come configured with an excessively high distance (usually mods for Assetto Corsa), also because vehicles are removed from the GTA SA map in a relatively short distance ([MixSets](https://www.mixmods.com.br/2022/03/sa-mixsets/) improves it), this avoids sounds stopping out of nowhere when vehicles are despawned.

## Soundize files

### ModLoader

.soundize files are simply renamed .txt files (that means, you can simply open with any text editor, but I recommend [Notepad++](https://notepad-plus-plus.org/downloads/), if you want colors, use Python language). You can create a .soundize file in Windows itself; save them with the .soundize extension in some way; or copy one .soundize file and open it for editing, etc.

Just like .bank files, .soundize files are also loaded into any folder inside `modloader`, using the entire ModLoader system of priority, profile, etc. (i.e., everything works the same way as .dff, .txd, etc. files). This also means that you can edit the .soundize files and ModLoader will reload them in-game, without even needing to pause the game, which greatly speeds up testing and tweaking values ​​during gameplay.

With .soundize files installed in ModLoader, if the player has the Soundize mod installed, ModLoader will communicate with Soundize, sending the files for loading. Therefore, if you create vehicle mods and want to add your own sounds to your vehicles, you don't need to worry about whether the player has Soundize installed or not.

Furthermore, the FMOD engine is smart enough to avoid duplicate sound loading, and ModLoader uses the file names to determine which one to load. In other words, you don't need to worry if the player installs multiple identical .bank files that use the same sounds; RAM usage won't increase (plus, the RAM is on a separate .exe server, not taking up game RAM).

The only downside would be the download size and disk space (each .bank can have dozens or even hundreds of MB). If the player want, they can delete identical .banks, or you can organize your mods so that all your banks are in a specific subfolder of the modloader separate from the car folder. You have the freedom to organize your files however you want.

### Section `vehicles`

The format of this file is similar to the standard .ide/.ipl/dat/cfg of GTA San Andreas. So, you open `vehicles` section and define one by line, with columns for settings.

```
version 1

vehicle
# Definition	# Bank name				Volume		RPM min		RPM max		RPM gear	RPM up		RPM down	Gear time (ms)	Backfire (ms)	Turbo BlowOff	Flags
<filename>      "example_bank_name"     1.0 		1500		6000		4500        40			45			10			    1000		1.5		0

# Example for planes, helicopters and boats:
# Definition	# Bank name				Volume		RPM min		RPM max		RPM mult	RPM up		RPM down	(unused)		(unused)	(unused)			Flags
<filename>      "example_bank_name"          1.5		1000		15000		0.5       	200			200			500			    0			0					0
end
```

#### Definition

This is what defines it.

Usually the name of the vehicle .dff model, or model number ID, but it's highly recommended to use `<filename>` and the vehicle's name in the file name (e.g., `elegy.soundize`), as this way, the player who downloaded your vehicle can simply change the file name without having to edit the content if they want to replace the vehicle with another.

Separated by `-` indicates a subdefinition, usually used for variations defined by scripts or [VehFuncs v2.5+](https://www.mixmods.com.br/2023/01/sa-vehfuncs/), for example `elegy-tuned` (or `<filename>-tuned`), and then scripts, like VehFuncs, can define `tuned` as a characteristic to use it instead. More information is available in the API page or in the [VehFuncs documentation](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Characteristics). With the same idea, it is also possible to use any name not related to any vehicle name, and scripts/VehFuncs can use it manually.

#### Bank name

Simply the .bank file name. Recommended to use `"` to fix issues with banks using spaces on the file name.

#### Volume

Volume audio multiplier. Can be above 1.0 if needed.

#### RPM min/max

Min (generally idle) and Max (generally the maximum value that the bank internally supports). You may want to test this in practice to tweak the values, remembering that .soundize files are automatically updated by ModLoader without the need to even pause the game. You can notice that this value is around 1000~2000 for minimum, and 5000~8000 for maximum, it varies a lot with each vehicle model, but generally Assetto Corsa follows realistic values.

#### RPM gear

When the vehicle reaches this RPM, it will shift gears, it is usually a value a little lower than the max RPM (for example, about 500 or 1000 a little lower, sometimes using the same max RPM makes sense too). It is recommended that you set this value by testing the mod with `RPMmode = 0` in Soundize.ini, to set it to Sport mode (i.e., simulate a sporty racing driveability), as `RPMmode = 1` multiplies this value to decrease it (to simulate a natural street driveability, so shifting gear earlier).

#### RPM up/down

The speed at which the RPM value can increase or decrease. This is a fine-tuning option to change how the car's acceleration and deceleration feel. The "up" value is typically around 50–70, and the "down" value is usually a little higher (e.g., 100).

#### Gear time (ms)

The time in milliseconds it takes for the gear to shift. In automatic transmission cars, you may want to set it to 0 or a very low value, like 10. This significantly influences the car's feel, such as suspension movement when shifting gears.

#### Backfire (ms)

The backfire time/anti lag system (ALS) especially when you release the throttle. Using 0 disables backfire support.

#### Turbo BlowOff

How fast is the BOV, that is, how fast the turbo pressure decays. Use high values if the vehicle bank is delaying to play the BOV sound.

#### Flags

Extra definitions. If you don't know how flags work: Simply add the numbers on a calculator. For example, if you want flag 1 but also flag 2, add them together to get 3. It's that simple.

**1: useBackfireAsDefault:** Sets backfire enabled by default (so there is no need for mods like [VehFuncs](https://www.mixmods.com.br/2023/01/sa-vehfuncs/) or [Tuning Mod](https://www.mixmods.com.br/2019/06/tuning-mod/) to enable backfire for you). This makes sense on cars that already have backfires by default, like tuned car mods or supercars.

**2 : useBackfireFlames:** When using backfire, include not only the sound, but also the flames (mods like VehFuncs add the flames with a `backfire`, `backfire_high`, or if none exists, `gunflash` effect).

**4 : useTurboAsDefault:** Sets turbo enabled by default. Just like `useBackfireAsDefault`.