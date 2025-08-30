# Introduction

## Base

Mainly used by ModLoader file system.

```
void ML_AddAddon(const char* addonPath)
void ML_RemoveAddon(const char* addonPath)
void ML_AddBank(const char* bankPath)
void ML_RemoveBank(const char* bankPath)
```

## Vehicles


```
float Ext_GetCurrentRPM()
float Ext_GetCurrentMinRPM()
float Ext_GetCurrentMaxRPM()
float Ext_GetVehicleRPM(CVehicle * vehicle)
float Ext_GetVehicleMinRPM(CVehicle * vehicle)
float Ext_GetVehicleMaxRPM(CVehicle * vehicle)
int Ext_GetCurrentGear()
int Ext_GetVehicleGear(CVehicle * vehicle)
```
Useful for speedometer mods.
`GetCurrent` means it will take the player's current vehicle, just a way to further simplify adapting speedometer mods.

```
int Ext_IsCurrentUsingAnyBank()
int Ext_IsVehicleUsingAnyBank(CVehicle * vehicle)
```
Important for checking whether a vehicle is using Soundize sounds or the game's native audio. Useful for determining whether a speedometer should use this mod's values ​​or the game's native ones.

```
int Ext_DoesVehicleSupportBackfire(CVehicle * vehicle)
```
Defines whether there is any backfire support defined on this vehicle.

```
int Ext_GetVehicleBackfireMode(CVehicle * vehicle)
```
Returns the backfire type, i.e. 0 is not using backfire, 1 is using sounds only, and 2 is including flames.

```
void Ext_SetVehicleBackfireMode(CVehicle * vehicle, int mode)
```
Set the value for `Ext_GetVehicleBackfireMode`.

```
int Ext_GetVehicleDoingBackfire(CVehicle * vehicle)
```
Returns the current state of the backfire, that is, whether it is emitting any sound and/or flames in this frame.

```
void Ext_SetVehicleSubDefinitionName(CVehicle * vehicle, char* pSubDefinitionName)
```
Sets a subdefinition name for the vehicle to use, as explained in the [.soundize files documentation](https://github.com/JuniorDjjr/soundize/wiki/How-to-adapt-vehicles).