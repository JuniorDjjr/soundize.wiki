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
int Ext_DoesVehicleSupportTurbo(CVehicle * vehicle)
```
Defines whether there is any turbo support defined on this vehicle.

```
int Ext_GetVehicleTurbo(CVehicle * vehicle)
```
Gets the value that tells if this vehicle is set to use turbo.

```
float Ext_GetVehicleTurboBoost(CVehicle * vehicle)
```
Gets the turbo pressure value, from 0.0 to 1.0, useful for dashboard gauge mods.

```
void Ext_SetVehicleSubDefinitionName(CVehicle * vehicle, char* pSubDefinitionName)
```
Sets a subdefinition name for the vehicle to use, as explained in the [.soundize files documentation](https://github.com/JuniorDjjr/soundize/wiki/How-to-adapt-vehicles).

# Examples

## gta3script with CLEO+

```scala
SCRIPT_START
{
    LVAR_INT pSoundize pExt_GetCurrentRPM pExt_GetCurrentGear pExt_DoesVehicleSupportBackfire pExt_GetVehicleBackfireMode pExt_SetVehicleBackfireMode pExt_GetVehicleDoingBackfire
    LVAR_INT scplayer hVeh pVeh iGear bSupportBackfire iBackfireMode iDoingBackfire
    LVAR_FLOAT fRPM

    WAIT 1000

    IF GET_LOADED_LIBRARY "Soundize (Junior_Djjr).asi" (pSoundize)
        IF NOT GET_DYNAMIC_LIBRARY_PROCEDURE "Ext_GetCurrentRPM" pSoundize pExt_GetCurrentRPM
            PRINT_STRING_NOW "~r~Failed to get Ext_GetCurrentRPM from Soundize, update your mod." 5000
            TERMINATE_THIS_CUSTOM_SCRIPT
        ENDIF
        IF NOT GET_DYNAMIC_LIBRARY_PROCEDURE "Ext_GetCurrentGear" pSoundize pExt_GetCurrentGear
            PRINT_STRING_NOW "~r~Failed to get Ext_GetCurrentGear from Soundize, update your mod." 5000
            TERMINATE_THIS_CUSTOM_SCRIPT
        ENDIF
        IF NOT GET_DYNAMIC_LIBRARY_PROCEDURE "Ext_DoesVehicleSupportBackfire" pSoundize pExt_DoesVehicleSupportBackfire
            PRINT_STRING_NOW "~r~Failed to get Ext_DoesVehicleSupportBackfire from Soundize, update your mod." 5000
            TERMINATE_THIS_CUSTOM_SCRIPT
        ENDIF
        IF NOT GET_DYNAMIC_LIBRARY_PROCEDURE "Ext_GetVehicleBackfireMode" pSoundize pExt_GetVehicleBackfireMode
            PRINT_STRING_NOW "~r~Failed to get Ext_GetVehicleBackfireMode from Soundize, update your mod." 5000
            TERMINATE_THIS_CUSTOM_SCRIPT
        ENDIF
        IF NOT GET_DYNAMIC_LIBRARY_PROCEDURE "Ext_SetVehicleBackfireMode" pSoundize pExt_SetVehicleBackfireMode
            PRINT_STRING_NOW "~r~Failed to get Ext_SetVehicleBackfireMode from Soundize, update your mod." 5000
            TERMINATE_THIS_CUSTOM_SCRIPT
        ENDIF
        IF NOT GET_DYNAMIC_LIBRARY_PROCEDURE "Ext_GetVehicleDoingBackfire" pSoundize pExt_GetVehicleDoingBackfire
            PRINT_STRING_NOW "~r~Failed to get pExt_GetVehicleDoingBackfire from Soundize, update your mod." 5000
            TERMINATE_THIS_CUSTOM_SCRIPT
        ENDIF
    ELSE
        PRINT_STRING_NOW "~r~Soundize isn't installed." 5000
        TERMINATE_THIS_CUSTOM_SCRIPT
    ENDIF

    GET_PLAYER_CHAR 0 (scplayer)

    WHILE TRUE
        WAIT 0

        IF IS_CHAR_SITTING_IN_ANY_CAR scplayer
            STORE_CAR_CHAR_IS_IN_NO_SAVE scplayer (hVeh)
            GET_VEHICLE_POINTER hVeh (pVeh)

            CALL_FUNCTION_RETURN pExt_GetCurrentRPM 0 0 ()(fRPM)
            CALL_FUNCTION_RETURN pExt_GetCurrentGear 0 0 ()(iGear)

            CALL_FUNCTION_RETURN pExt_DoesVehicleSupportBackfire 1 1 (pVeh)(bSupportBackfire)
            CALL_FUNCTION_RETURN pExt_GetVehicleBackfireMode 1 1 (pVeh)(iBackfireMode)
            CALL_FUNCTION_RETURN pExt_GetVehicleDoingBackfire 1 1 (pVeh)(iDoingBackfire)

            IF IS_KEY_JUST_PRESSED VK_KEY_B
                iBackfireMode += 1
                IF iBackfireMode > 2
                    iBackfireMode = 0
                ENDIF
                CALL_FUNCTION_RETURN pExt_SetVehicleBackfireMode 2 2 (iBackfireMode pVeh)()
            ENDIF

            PRINT_FORMATTED_NOW "RPM: %.1f Gear %i SupportBF %i BFmode %i DoingBF %i" 1000 fRPM iGear bSupportBackfire iBackfireMode iDoingBackfire
        ENDIF
    ENDWHILE

}
SCRIPT_END
```