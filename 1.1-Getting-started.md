This Home Assistant component interfaces with the myVAILLANT API (and branded versions of it, such as the MiGo Link app from Saunier Duval & Bulex). It uses the [myVaillant Python library](https://github.com/rmalbrecht/myVaillant).
# Fork

This is a fork of the original [myPyllant Integration](https://github.com/signalkraft/mypyllant-component) from [Signalkraft](https://github.com/signalkraft). I changed the integrations and libraries names to avoid collisions.

# Installation

    1. Install the Home Assistant Community Store (HACS)
    2. Search for VaillantCloud Integrations in HACS and download it
    3. Restart Home Assistant
    4. Add the VaillantCloud integration
    5. Sign in with the email & password you used in the myVAILLANT app (or MiGo app for Saunier Duval)


![image](https://github.com/user-attachments/assets/5a21b73e-2ff6-4c1e-a06b-4bda6cb94100)

# Tested Setups
* Vaillant aroTHERM plus heatpump + sensoCOMFORT VRC 720 + sensoNET VR 921
* Vaillant ECOTEC PLUS boiler + VR940F + sensoCOMFORT
* Vaillant ECOTEC PLUS boiler + VRT380f + sensoNET
* Vaillant ECOTEC PLUS VCW20/1 boiler + sensoCOMFORT VRC 720 + sensoNET VR 921
* Vaillant ECOTEC PLUS 296/5-5 (R6) + sensoCOMFORT VRC 720/2 + VR 70 (2 circuits) + sensoNET VR 921
* Vaillant ecoVIT + VIH R/6 uniSTORE + VR920
* Saunier Duval DUOMAX F30 90 + MISET Radio + MiLink V3
* Bulex Thema Condens F30/35 + Red 5 + MiPro Sense + MiLink v3

# Options
After setting up the integration, you can configure it further in Settings &rarr; Devices & Services &rarr; myVAILLANT &rarr; Configure.

## Seconds between updates

:Wait interval between updating (most) sensors. The energy data and efficiency sensors are controlled by the next option. Setting this too low can cause "quota exceeded" errors.

You should restart Home Assistant after changing this setting.
    
:gear: Default is 60 seconds.

## Seconds between energy data updates

:Wait interval between updating sensors with hourly data. Default is off, because querying for energy data can get you blocked by Vaillant quite easily ("quota exceeded" errors).

Most users seem to be OK with 7200s (2 hours) or more.

You can also schedule your own updates with an automation, for example once a day just before midnight:
    
```yaml
description: "Update VaillantCloud energy data at midnight"
mode: single
triggers:
  - trigger: time
    at: "23:59:00"
conditions: []
actions:
    - action: homeassistant.update_entity
      metadata: {}
      data:
        entity_id:
          - sensor.home_heating_energy_efficiency
```

You only need to update one of the energy entities, all of the other ones will automatically update as well. To reduce API queries and avoid getting blocked, you should disable energy entities in HA that you are not interested in.

You should restart Home Assistant after changing this setting.
    
:gear: Default is off.

## Delay in seconds before refreshing data after updates

:How long to wait between making a request (i.e. setting target temperature) and refreshing data. The Vaillant API takes some time to return the updated values. Setting this too low will return the old values.
    
:gear: Default is 5 seconds.

## Default duration in hours for quick veto

:When setting the temperature with the climate controls, the integration uses the "quick veto" feature of the myVAILLANT app by default.
    
With this option you can set for how long the temperature should stay set, before returning to the default value.

:gear: Default is 3 hours.

## Default duration in days for away mode

:When the away mode preset is activated, this duration is used to for the end date.

:gear: Default is 365 days.

## Default temperature setpoint for away mode

:When away mode is activated without a temperature (for example with the away mode switch), this value is set for all zones.

:gear: Default is 10.0°C.

## Temperature controls overwrite time program instead of setting quick veto

:When raising or lowering the desired temperature in the myVAILLANT app, it sets a quick veto mode for a limited time with that new temperature, if the zone is in time controlled mode. If you want to permanently change the desired temperature, you need to update the time schedule.

By default, this integration has the same behavior. But when enabling this option, the Home Assistant climate controls instead overwrite the temperatures set in the time schedule with the new value.

:gear: Default is off.

### **!!! note**
    
**If quick veto is active, the climate controls will always set the quick veto temperature.**

## Fetch real-time statistics (not supported on every system)

:Fetches real-time statistics from the system. This includes on/off cycles and operation time. If you see 404 errors in your logs after enabling this, your system doesn't support this data. It's best to turn it off again.

:gear: Default is off.

## Fetch real-time power usage (not supported on every system)

:Fetches real-time power usage of the system. If you see 404 errors in your logs after enabling this, your system doesn't support this data. It's best to turn it off again.

:gear: Default is off.

## Country

:The country you registered your myVAILLANT account in. The list of options is limited to known supported countries.

## Brand

:Brand of your HVAC equipment and app, pick Saunier Duval if you use the MiGo Link app.

# Supported Brands & Countries

# Known Issues

## Lack of Test Data for Different Systems

Your HVAC system might differ from the ones in [Tested Setups](#tested-setups) above.
You can create a pull request to include your test-data into the library.

## Vaillant API is occasionally unavailable

The API this integration uses sometimes goes down. Before reporting an issue, check if the myVAILLANT app works normally.
If it doesn't, there's nothing we can do about it.

## The modes in Home Assistant and the myVAILLANT app don't match

Home Assistant has certain pre-defined modes, that can't be changed.

## Energy & Efficiency Sensors are delayed / incomplete / behave oddly around midnight

How Vaillant reports energy data, and how Home Assistant deals with sensor data is not a good match:

Vaillant's API provides energy data in hourly increments, some time after the full hour has passed (let's say at 10:30am for the energy data from 9-10am). This integration fetches energy data every hour, for the current day, up to the current time. Depending on when your HA schedules this hourly update, it may happen right after Vaillant provides the new hourly data, or almost an hour later.

Home Assistant doesn't support setting a past date for a sensor reading, the value is always displayed at the time when it was saved. Home Assistant also doesn't let you pick when to schedule the hourly update exactly, it depends on when the integration was initialized.

Data for the whole day is fetched, so that the total is correct even if the API is temporarily unavailable, or the integration misses an hour window for some other reason. Worst case, you end up with a 30min delay from Vaillant and a 59min delay from the integration: Your energy data from 9-10am will show up at 11:29am. Best case is probably around 10:30am.

After midnight, the integration will fetch data for the new day, which will be empty until the first full hour + delay has passed. If you have new energy data between 11pm and midnight, it won't show up in your total for the previous day

Home Assistant would need to allow setting a timestamp with each new energy value, to improve this situation.
The delay would still be there, but at least the values would be displayed at the correct time.

You can lower the update interval for fetching energy data, to minimize the delay between Vaillant's updates and HA.
But it's not recommended, since it's a lot of data to fetch and Vaillant may ban you temporarily with 'quota exceeded' errors.

To fix data loss around midnight, the integration could fetch a longer period of time (for example a whole month).
But then the sensor would no longer show a daily total, which would potentially mess with users' setups.
The change from daily to monthly would also show up as a strange spike of energy usage when the update is done.
