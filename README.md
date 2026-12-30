# Follow-me heating for Home Assistant

Room-by-room heating that follows the people in the house instead of a fixed timetable. Each room works out one "mode" from presence, windows, the weather and the clock. The mode gives a target temperature, and the target goes to the radiator valve or floor thermostat. Every decision is logged with its reason, so you can always see why the house did what it did.

It runs a real house: four rooms, radiators upstairs, underfloor heating downstairs, one gas boiler.

**This is a pattern to adapt, not a one-click install.** No house is the same as mine, and your device names will be different. So start with the **[interview](INTERVIEW.md)**: give this repository to Claude or a similar AI assistant and let it ask you about your boiler, your rooms and your habits. It writes a design for your house. Read all of that design and accept it before anything gets built. If you are an expert and will change the code yourself, you can go straight to [ADAPT.md](ADAPT.md). The code is plain Home Assistant YAML.

**It is made for a gas boiler. Don't use it with a heat pump.** A heat pump is most efficient when it runs long and steady, and most of this works against that.

**How it was made.** I designed the behaviour, ran it in my own house and decided every rule. Claude wrote the code and most of these documents.

## Safety first

This code switches a boiler. Before you connect it to yours:

- **Know what happens to the water when every valve is shut.** In my house the radiators have no bypass, so the boiler may only run while at least one valve is open.
- **Set an auto-off timer in the relay itself,** for example 60 minutes. If the relay loses contact while it is on, Home Assistant cannot switch it off. This happened in my house: the relay stayed on for more than 11 hours.
- **Make sure a dead battery is noticed.** Zigbee2MQTT doesn't check this by default, and a dead valve can look as if it is still asking for heat. [ADAPT.md](ADAPT.md) explains how to turn the check on.
- **Do not add a minimum on-time** for the boiler relay. Use the minimum off-time that is already there.
- If you are not sure how your boiler or zone valves are wired, ask a heating engineer. You use this at your own risk.

## What it does

- **Heats rooms that are in use.** The office is warm only while someone is there, plus 30 minutes.
- **Puts the occupied living room first.** While someone is in a cold lounge, the rooms upstairs are held at 17°C.
- **Stops when a window or door is open,** after 2 minutes. The garden door gets 5, so a quick trip to the shed doesn't count.
- **Prepares the bedroom.** It warms before bedtime, a little less after a warm day, a little more on a cold night, and drops back when the light goes off.
- **Dries the bathroom after a shower,** detected from how fast the humidity rises.
- **Handles absence in two steps:** night temperatures for the first 24 hours, then frost protection.
- **Respects a manually set temperature** until the room's next mode change.
- **Has boost buttons,** a midday warm-up for cold days, and one master switch.
- **Watches itself** with six alarms, A to F, and a low-battery warning. Alarm C cuts the boiler relay if every valve is shut.

The **[architecture page](https://brynvp.github.io/follow-me-heating/architecture.html)** shows all of this in three diagrams, including the kit. Click a situation to follow it through the system. The page is also in this repository as `architecture.html`.

## What it looks like

These are pictures of the dashboard in my own house. The version you get is `dashboard.yaml`. It has the same pages, without my electric bedroom panel, and some names are a little different.

**The overview.** Every room with its temperature, target and reason, the boost buttons, the last 24 hours and the gas used. The shaded bands show when the boiler was burning.

![Overview page with all rooms, boosts, a 24-hour chart and gas use](images/dashboard-overview.png)

**One room over two days.** The dotted line is the target. In the office it goes up when I walk in and down when I leave. On the second day the doors were open for most of the afternoon, so the target dropped to 15°C until I shut them.

![Office page with a 48-hour chart of temperature, target and heating](images/dashboard-office.png)

**Health.** The six alarms, whether every valve follows its room thermometer, the boiler readings and the batteries.

![Health page with alarms, valve check, boiler readings and batteries](images/dashboard-health.png)

## The kit

This is what I use in my house. Other brands work too, as long as they do the same job.

![How the kit connects](kit.png)

| Part | What I use | How many | Do you need it? | What it does | How it connects |
|---|---|---|---|---|---|
| Boiler | Intergas HRE combi, gas, already in the house | 1 | Your starting point | Heats the water for the radiators, the floor and the taps | On/off call on X4 terminals 6 and 7 (24 V DC), OpenTherm on X4 terminals 11 and 12 |
| Zigbee coordinator | SMLIGHT SLZB-MR2U | 1 | Yes | The radio that talks to all the Zigbee devices | Zigbee to the devices, network cable to the router |
| Radiator valve | Sonoff TRVZB | 3, one per radiator | Yes | Opens and shuts the radiator, and reports when it wants heat | Zigbee. It has no wire to the boiler |
| Room thermometer | Sonoff SNZB-02D, and SNZB-02P in the bathroom | 3, one per room with a valve | Yes | Measures the room away from the hot radiator. Home Assistant passes the reading to the valve. Humidity starts the bathroom drying | Zigbee |
| Boiler relay | Shelly Plus 1 | 1 | Yes | Calls the boiler when a radiator valve wants heat | Wi-Fi to Home Assistant, two wires to the boiler’s on/off thermostat terminals, and its own mains supply |
| Home Assistant | A virtual machine on a home server | 1 | Yes | Makes the decisions. Also runs Zigbee2MQTT and the Mosquitto broker | Home network |
| Phone with the Home Assistant app | Android | 1 per person | Yes | Tells the house who is home, and receives the alarms | Internet |
| OpenTherm gateway | Plugwise Adam | 1 | For floor heating on OpenTherm | Sits between the wall thermostat and the boiler, and lets Home Assistant set the lounge temperature | Wi-Fi to Home Assistant, two wires to the thermostat, two wires to the boiler’s OpenTherm terminals |
| Wall thermostat | Honeywell Round Modulation, which came with the house. A Plugwise Anna does the same job | 1 | With the gateway | Measures the lounge | Two wires to the gateway |
| Presence sensor | Aqara FP2 in the lounge and bedroom, Sonoff SNZB-06P in the office | 3 | For rooms that follow people | Tells which room is in use. The bedroom one also measures light | FP2 over Wi-Fi, SNZB-06P over Zigbee. Both need USB power |
| Door and window contact | Sonoff SNZB-04PR2 | 4 | Recommended | Stops the heating in a room that is open to the outside | Zigbee |
| Bedroom lamp | Hue bulb and bridge | 1 | Optional | Light off means bedtime is over and the room can cool down | Bridge by network cable |
| Outdoor thermometer | Ecowitt WS69 station with GW1100 gateway | 1 | Optional | Decides cold nights and warm days. A weather service can do this too | Wi-Fi |

My house also has a motorised diverting valve at the boiler. It sends the hot water either to the radiators or to the floor, and the boiler controls it.

### The starting point: my boiler

Everything here is built around an **Intergas HRE**, a gas combi boiler that is common in the Netherlands. What matters is how it can be called for heat:

| Call | Terminals on the HRE | Used for |
|---|---|---|
| On/off, 24 V DC | Connector X4, 6 and 7 | The radiators, through the Shelly |
| OpenTherm | Connector X4, 11 and 12 | The floor heating, through the Adam |

- **The boiler supplies the 24 V itself.** The Shelly only joins the two terminals. Never put mains voltage on them.
- **Using both calls together is a special set-up.** The Intergas manual describes it as two zones: zone 1 must be on/off and zone 2 may be OpenTherm. It needs a zone valve and a changed installer setting, so leave that to an installer. In the normal set-up, terminals 6 and 7 must stay open when OpenTherm is used.
- **Look for a wire link between 6 and 7.** Some boilers are delivered with one. If it stays in, the boiler sees a permanent call for heat.

The HRE comes in several sizes, such as 24/18, 28/24 and 36/30. The size only changes how much heat and hot water it can deliver. The control side and the terminals are the same, so a bigger or smaller HRE should work the same way. Still check the wiring diagram in your own manual before you connect anything.

If you have another make, find out which of these two calls it accepts, and whether it accepts both together. That decides how much of this kit you can use.

### How the radiators call the boiler

The radiator valves are not connected to the boiler. The call goes through Home Assistant:

1. The bedroom thermometer reports that the room is too cold, and Home Assistant passes the reading to the radiator valve.
2. The valve opens and reports over Zigbee that it is heating.
3. The coordinator passes that to Home Assistant over the network.
4. Home Assistant waits 30 seconds, then tells the Shelly over Wi-Fi to close its contact.
5. The contact joins the boiler’s two on/off thermostat terminals, exactly as a simple wall thermostat would, and the boiler lights.

When the last valve shuts, the relay opens again and the boiler stops.

### How the floor heating calls the boiler

The wall thermostat is wired to the Adam, and the Adam is wired to the boiler. Both links are OpenTherm, over two wires. The thermostat measures the lounge, Home Assistant sends the Adam a target, and the Adam asks the boiler for heat by itself.

### Before you buy

- **Only buy kit that works fully with Home Assistant, over your own network.** Look the exact model up on the [Home Assistant](https://www.home-assistant.io/integrations/) or [Zigbee2MQTT](https://www.zigbee2mqtt.io/supported-devices/) site before you order.
- **Stay away from walled gardens.** Tado is the obvious example: its own app works, but Home Assistant goes through Tado's cloud, which allows only 100 requests a day without a subscription. This project would use that up quickly. There are local workarounds, but avoid anything that needs workarounds, hacks or a paid subscription to connect. This is complex enough without that headache.
- **Check your boiler first.** Many boilers accept only one kind of call, on/off or OpenTherm. Compare yours with the table above, and ask your installer if you are not sure.
- **The relay must have a volt-free contact.** The Shelly Plus 1 has one, and so does the newer Shelly 1 Gen4. The Shelly "PM" versions put mains voltage on the output and can damage the boiler.
- **"Modulating" doesn't always mean OpenTherm.** Some makers, such as Vaillant, use their own system between the thermostat and the boiler. Look up what yours uses.
- **Expect mains voltage until you know better.** My boiler has 24 V on the thermostat terminals. Others have mains there, and that is work for an installer.
- **You may be able to keep your thermostat.** A wired OpenTherm thermostat can work with the Adam, but it must allow the Adam to change its target. The Honeywell Round Modulation does, and Plugwise lists it as tested. An on/off thermostat cannot be used this way.
- **If you need a new thermostat, stay with an established heating brand.** The Plugwise Anna (the wired 24 V version) is the natural match for the Adam, and Honeywell works too. My advice is to stay away from the budget OpenTherm thermostats sold online, Moes in particular. This part controls your boiler, so it is not the place to save money.
- **The radiator valve must do two things:** report whether it is heating (`hvac_action`), and accept a reading from a separate thermometer.
- **Radiators only?** Leave out the Adam and the wall thermostat. [ADAPT.md](ADAPT.md) says what to change.
- **Zigbee needs repeaters in a larger house.** Most Zigbee smart plugs pass the signal on. Battery devices do not.

## What is in the box

| File in `packages/` | What it holds |
|---|---|
| `heating_boiler_safety.yaml` | The relay rule and the alarms. Read this one first. |
| `heating_logic.yaml` | One mode and one target per room, presence, windows, alarm sensors |
| `heating_automations.yaml` | Sending targets, feeding thermometers to valves, drying, boosts, holds |
| `heating_settings.yaml` | Every setting, switch and timer |
| `heating_scripts.yaml` | Boost, logging, notifications, first-time settings |
| `heating_derived_sensors.yaml` | Humidity rate and the 24-hour outdoor average |

`dashboard.yaml` is the dashboard, with an overview, a page with every room, all settings, and a health page with the alarms and batteries. It needs two free cards from [HACS](https://www.hacs.xyz/): [Mushroom](https://github.com/piitaya/lovelace-mushroom) and [apexcharts-card](https://github.com/RomRider/apexcharts-card).

The files are a template. Your assistant changes the code, the settings and the dashboard to match your design; [ADAPT.md](ADAPT.md) goes through them file by file. The electric bedroom panel and the attic extractor in the diagram are not included.

## Connect your AI to Home Assistant

You can copy every file in by hand, and that works. It is much easier if your AI assistant can work in Home Assistant itself: find your devices, fill in the names, build the automations and the dashboard, and check the result. That is what MCP is for. It is a standard way to connect an AI to another program, and Claude, ChatGPT, Gemini and others support it. This is how my own system was built.

**1. Install a server.** I use [ha-mcp](https://github.com/homeassistant-ai/ha-mcp). It is free and open source, and it can edit automations, helpers, scripts and dashboards. With Home Assistant OS:

   - Go to **Settings → Apps → Install app → ⋮ → Repositories** and add `https://github.com/homeassistant-ai/ha-mcp`.
   - Install **Home Assistant MCP Server** and start it.
   - Open its **Logs** tab and copy the address it shows.

   For any other kind of installation, follow the instructions on the ha-mcp page.

**2. Add it to your AI.**

   - **Claude Code:** `claude mcp add --transport http home-assistant <the address>`, then type `/mcp` to check the connection.
   - **Claude on the web or phone, ChatGPT, Gemini and others:** use the [setup wizard](https://homeassistant-ai.github.io/ha-mcp/setup/). It gives the exact steps for each one. An assistant that runs in the cloud can only connect if your Home Assistant can be reached from the internet.

**3. Test it.** Ask: "Can you see my Home Assistant? List my radiator valves."

Home Assistant also has its own [MCP server](https://www.home-assistant.io/integrations/mcp_server/). It is good for reading and controlling devices. Check whether it can edit automations and dashboards before you choose it for this project.

**Be careful with it:**

- **Make a full backup first,** and keep a copy outside the machine that runs Home Assistant.
- **Treat the address like a password.** Anyone who has it may be able to control your house. Never put it, or an access token, in a chat or a public file.
- **Start with reading only.** The interview needs no more than that. ha-mcp has a Read Only Mode; turn it off once you have accepted the design.
- **Let the assistant say what it will change before it does it.** This applies most of all to anything that touches the boiler.

## Installing

1. Do the [interview](INTERVIEW.md), then read and accept the design it produces.
2. Adapt the code to that design with [ADAPT.md](ADAPT.md), or let your assistant do it.
3. **Go into each radiator valve and set it to use the room thermometer instead of its own sensor.** Nothing works properly without this. [ADAPT.md](ADAPT.md) lists this and the other valve settings.
4. Put the adapted files in `config/packages/`. Do this yourself, or let your assistant do it if you gave it access to files. Then add this to `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
5. Check the configuration and restart. Everything starts switched off.
6. Run `script.heating_load_default_settings` once, then change the values to suit you.
7. Add the dashboard. Your assistant can do this over MCP. To do it by hand, follow the first lines of `dashboard.yaml`.
8. Watch the `sensor.heating_<room>_mode` and `sensor.heating_<room>_intended_target` entities for a few days. No targets are sent yet, but the room temperatures are already passed on to the valves.
9. Turn on `input_boolean.heating_automation_enabled`, then one room at a time with `input_boolean.heating_<room>_live`.

## Lessons learned

See [LESSONS.md](LESSONS.md). It may be more useful than the code.

## Testing

The packages and the dashboard load in a clean Home Assistant 2026.12.4 and were tested there against a simulated house. They have not been tested with your hardware.

## Licence

MIT.
