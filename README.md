# EcoWitt Local

**FULLY COMPATIBLE WITH NEW EISY PLUGINS**

**Version 1.7.1**

A plugin for Universal Devices eisy. Your Ecowitt weather station, read directly over your home network. No cloud, no account, no password.

**Note for ST-EcoWitt users:** ST-EcoWitt is no longer being developed and will soon be removed from the store. EcoWitt Local creates its own new devices, so update any programs that used the old ones.

**Requires:** an Ecowitt GW1200 or newer gateway (GW1200, GW2000, GW3000) with current firmware. Only tested on the GW1200B. It MAY work on a GW1100, but the GW1100 is not supported.

**Older gateway?** Newer gateways are not expensive, and Ecowitt support can help you move your sensors over.

## What it does
EcoWitt Local reads your Ecowitt weather gateway directly over your own network and turns its sensors into eisy devices you can see in UD Mobile and use in programs. Nothing goes to the internet: no cloud, no account, no API key and no password. It keeps working when your internet is down. It only reads from the gateway and never changes a setting on it.

Use it to, for example:
- skip watering when the soil is already wet or it is raining
- close shades when the sun is strong
- send an alert when a room or the outdoors gets too cold or too hot
- warn you when a sensor battery is low

## What you get
- **Weather Station:** outside temperature, humidity, pressure, wind speed and direction, rain rate and solar radiation
- **Rain Totals:** rain today, this event, this week, this month and this year
- **Sun and Wind:** UV index, wind gust, feels like temperature and dew point
- **Indoor Console:** the temperature and humidity at the gateway's own sensor
- **Remote Indoor Sensors** (channels 1-8): temperature, humidity and battery
- **Soil Sensors** (channels 1-16): soil moisture and battery
- **Controller:** connection status and a Restart Plugin command

Readings update every 60 seconds.

Readings are shown in US units (°F, mph, inHg, inches per hour) even if your gateway is set to metric; the plugin converts them.

## Before you install
- An Ecowitt **GW1200 or newer** gateway on the same network as your eisy. Only tested on the **GW1200B**. It MAY work on a GW1100, but that is not supported.
- Lightning, leak, air quality, CO2 and probe temperature sensors are not supported.
- Your sensors already showing in the Ecowitt app.
- Rain, UV and wind values need the matching outdoor sensor; without it they stay at 0.

## Setup
1. **Find the gateway's IP address.** Either open your router's app or web page and look in the list of connected devices for a name starting with `GW1200` (or your model), or look in the Ecowitt app under your gateway's device information. It looks like `192.168.1.50`.
2. **Make that address permanent.** In your router, add a "DHCP reservation" (also called "address reservation" or "static lease") for the gateway, so the address never changes.
3. **Check it.** On a computer on your home network, open `http://YOUR-ADDRESS/get_livedata_info` in a web browser. A page of text with readings means the plugin will be able to read it.
4. **Install** the plugin, open its **Configuration** page and type the address into `gatewayIp`. Just the numbers, no `http://`.
5. **Optional: name your sensors.** In `remote_names` and `soil_names`, type names separated by commas, in channel order. Example: `Living Room, Bedroom, Garage, Basement`. The channel number for each sensor is shown in the Ecowitt app.
6. **Restart** the plugin. Your devices appear within about a minute.

## If something is wrong
- **"Connection lost" message:** check that the gateway has power, that the address in `gatewayIp` is still right (repeat step 3), then restart the plugin.
- **A sensor is missing:** make sure it shows in the Ecowitt app, then restart the plugin.
- **A name did not change:** check the order of your comma separated list, then restart.

## Please note
The local page this plugin reads is not officially documented by Ecowitt, so a gateway firmware update could change it. This plugin is not made or endorsed by Ecowitt.

## Changes
- **1.7.0:** first store release. Weather, rain totals, sun and wind, indoor and soil sensors.

## Support
Questions or problems: open an **Issue** on this GitHub page.

## License
See [LICENSE.md](LICENSE.md).

## Changelog

### 1.7.1 - 12/17/2026
- Fewer false alarms: one missed reading no longer shows a message.
- A message appears only after the gateway misses 3 readings in a row, and suggests a restart only if it stays.
- The message clears by itself when the gateway answers again.

### 1.7.0 - 12/14/2026
- First store release.
