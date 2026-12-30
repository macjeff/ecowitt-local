# EcoWitt Local

NEW in 1.8: Now supports UD Mobile and Alexa direct alerts (requires the [Alexa Devices plugin](https://github.com/macjeff/alexa-devices-eisy)).

**Version 1.8.1**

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

## Phone alerts (UD Mobile)

Supports direct UD Mobile alerts, with no program to write: a low sensor battery and the gateway not answering. Off until you turn them on.

1. On your phone, install the UD Mobile app, sign in to this eisy and allow notifications.
2. In this plugin's Configuration, add a custom parameter named `phone_alerts` with the value `yes`, and Save.
3. Optional: to alert one UD Mobile group only, add `alert_group` with the group's name exactly as UD Mobile shows it.
4. Optional: add `alert_skip` with the alerts you do not want, separated by commas: battery, connection.
5. Reload the eisy page, open the EcoWitt Local Controller node and press **Send Test Alert**.

## Alexa alerts

Supports Alexa alerts (requires the Alexa Devices plugin): your Echo or speaker group says the same alerts. Off until you turn them on.

1. Install **Alexa Devices**, version 2.2 or newer (2.1 works with Echo numbers only), from the eisy plugin store, and sign it in to Amazon. Page: https://github.com/macjeff/alexa-devices-eisy Forum: https://forum.universal-devices.com/topic/47873-alexa-devices-21-speaks-for-other-plugins/
2. In this plugin's Configuration, add `alexa_alerts` with the value `yes`, and Save.
3. Choose the Echo (optional): see **Pick which Echo speaks** below. Leave `alexa_device` empty and every Echo speaks.
4. Optional: `alexa_message` for your own wording, with {what} where the alert goes. Start it with `[announce]` for a chime.
5. Press **Send Test Alert**. The Echo says it within a few seconds.

- **alexa_device**: which Echo or speaker group speaks. Leave it empty and every Echo speaks. To use one, type its **name** (for example `Kitchen`) or its **number** (for example `5`). Capitals, spaces and apostrophes do not matter: `Jeffs office` finds Jeff's office. Names need Alexa Devices 2.2 or newer. See "Pick which Echo speaks" below for how to find the name and the number.

### Pick which Echo speaks

By default every Echo speaks. To use just one:

1. In eisy-ui, open the **Alexa Devices** plugin and click its **Announcements** node.
2. Press **Set Target**. The list shows every Echo and speaker group with its number, like **Kitchen (5)** or **Jeffs office (11)**. Do not choose one; just read it and close the list.
3. Open this plugin's **Configuration** page, add the setting **alexa_device**, and type the name (`Kitchen`) or the number (`5`). Press **Save**.
4. Press **Send Test Alert** on this plugin's controller node and listen. The Echo you picked should speak.

Good to know:
- A name or a number both work. Names are easier to read; numbers are shorter.
- If two Echos have similar names, type the whole name. A name that fits two Echos is refused, and the log says so.
- If the name matches no Echo, nothing is spoken and the log says "no Echo called ...". Check the spelling against the Set Target list.
- Speaker groups work too, so one group can reach many Echos.
- If you ever delete and reinstall Alexa Devices, names keep working, but numbers might change. Check the Set Target list again.
- To pick the Echo for one message only, start `alexa_message` with `[device Kitchen]` or `[device 5]`. Start it with `[announce]` for the announcement chime. You can use both: `[device Kitchen] [announce] Heads up. {what}`.

`alert_skip` applies to both. Alerts are checked once a minute, starting a few minutes after the plugin starts. They are extra notice only.

## Plugin notices

The messages this plugin shows on its own page about a problem (a failed sign-in, a lost connection and the like) can also alert you. Each is a separate setting, off until you add it: add a custom parameter named `Alert on plugin problem to UD Mobile` with the value `yes`, and/or one named `Alert on plugin problem to Alexa` with the value `yes`, then Save. Optional: `notice_group` sends the UD Mobile ones to another group than `alert_group`. Each problem is sent once, when it first appears.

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

**FULLY COMPATIBLE WITH NEW EISY PLUGINS**
