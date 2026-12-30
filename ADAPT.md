# Adapting this to your house

How to turn an accepted design into working code. It is written for an AI assistant, and works just as well as a checklist if you do it yourself.

## 1. Start with a design

Do the [interview](INTERVIEW.md) first. It produces `DESIGN.md`, the design for your house, and that is what the code should be adapted to. If you work without an assistant, use the questions in the interview as your checklist.

## 2. Entity names used in the files

Replace these with your own. Everything that starts with `heating_` belongs to this project and can stay.

| In the files | What it is |
|---|---|
| `switch.boiler_relay` | Calls the boiler for the radiator circuit |
| `climate.office_radiator`, `climate.bedroom_radiator`, `climate.bathroom_radiator` | Radiator valves |
| `climate.lounge_floor` | Floor-heating thermostat |
| `sensor.<room>_temperature`, `sensor.<room>_humidity` | Room thermometers |
| `number.<room>_radiator_external_temperature_input` | Where the valve accepts an external temperature |
| `select.<room>_radiator_temperature_sensor_select` | Whether the valve uses it (alarm D checks for `remote_temperature`) |
| `sensor.<room>_radiator_battery`, `sensor.<room>_thermometer_battery`, `sensor.lounge_door_battery` and the other contacts | Batteries, for the low-battery warning |
| `binary_sensor.<room>_presence`, `binary_sensor.lounge_presence_2` | Presence or motion |
| `binary_sensor.lounge_door_contact`, `lounge_window_contact`, `office_door_contact`, `bedroom_window_contact` | Contacts |
| `light.bedroom_bulb`, `sensor.bedroom_lux` | How the bedroom knows the light is off |
| `sensor.local_weather_station_temperature`, `weather.home`, `weather.home_backup`, `sensor.outdoor_temperature_backup` | Outdoor temperature, tried in this order |
| `binary_sensor.opentherm_flame_state`, `opentherm_heating`, `opentherm_dhw_state` | Boiler readings for alarms A and F |
| `sensor.gas_meter_total` | Gas meter reading, only for the dashboard. Optional |
| `sensor.opentherm_modulation_level`, `sensor.opentherm_water_pressure`, `sensor.opentherm_dhw_temperature`, `number.opentherm_domestic_hot_water_setpoint` | Boiler readings, only for the dashboard. Optional |
| `zone.home`, `zone.local_area`, `zone.home_country` | Presence. Create the last two: roughly your town, and your country |

Also edit `script.heating_notify` so alarms reach your phone.

### Set up every radiator valve first

**The most important step: tell the valve to use the room thermometer and not its own sensor.** The valve's own sensor sits right next to the hot radiator, so it thinks the room is warm long before it is. Nothing in this project works properly until this is changed, and a new valve always starts on its own sensor.

Open the valve in Zigbee2MQTT (Home Assistant shows the same settings on the device page). These are the names on a Sonoff TRVZB:

| Setting | Set it to | Why |
|---|---|---|
| Temperature sensor select | `remote_temperature` | The valve then follows the room thermometer |
| External temperature input | Leave it alone | Home Assistant fills it in, on every change and every 15 minutes. If that stops for about two hours, the valve goes back to its own sensor |
| Temperature accuracy | -0.4 | The valve opens 0.4°C below the target, which gives fewer and longer boiler runs |
| Mode | Heat | The valve's own weekly schedule only runs in "auto" |
| Smart temperature control | Off | It keeps the valve part-open, which makes the boiler start and stop all the time |
| Open window | Off | The window contacts do this job |

Then check it: the valve should show the same temperature as the room thermometer. Do all of this again after changing the batteries, because a valve can go back to its own sensor. Alarm D warns you about that, but nothing checks the other settings.

## 3. Rules for the AI assistant

Follow these even if the person asks for something simpler. If a rule has to be broken, explain the risk and get a clear yes first.

1. **Never let the boiler relay be on without a valve reporting that it is heating,** unless the person has confirmed there is a bypass.
2. **Never add a minimum on-time to the relay.** Keep the minimum off-time.
3. **Keep the relay's own hardware auto-off timer.** Ask whether it is set before going live.
4. **Keep the boiler rule and the alarms independent** of the room logic, as they are in `heating_boiler_safety.yaml`.
5. **Do not guess how a boiler, pump or zone valve behaves.** Ask, or suggest a short test with someone standing at the boiler.
6. **Never change the boiler's installer settings.**
7. **Put numbers in settings, not in code.**
8. **Remove what the house doesn't have.** Don't leave references to missing entities.
9. **Run it without control first,** then go live one room at a time.
10. **Don't write code before the person has accepted the design,** unless they are doing the adapting themselves.
11. **Explain each rule you change in plain language,** and say what you have not been able to test.

## 4. What the code does that no setting changes

Know these before you write a design. Changing them means changing code. The temperatures, most times and the delays are ordinary settings; look in `heating_settings.yaml`. Note that "frost" is set to 15°C, not to a real frost temperature.

- **An empty house is a house without tracked phones.** Presence comes from `zone.home`. If someone is home without a tracked phone, or no phone is tracked at all, the house counts as empty. The office and bedroom drop back after 2 hours.
- **Times can't run past midnight** in the bedroom and the lounge. A lounge evening that ends at 01:30 makes it "night" for almost the whole day. The bedroom goes to its night temperature at `heating_bedroom_night_latest` (23:30), or at midnight if you set that time after midnight. Only `heating_night_start` and `heating_night_end` may cross midnight.
- **Every day is the same.** There are no weekends, holidays or shifts.
- **A manual change lasts until that room's next mode change,** also when someone turned the heat up because they were cold.
- **The midday warm-up lasts 90 minutes.** Drying starts above 65% humidity, and the bedroom counts as dark below 10 lux.
- **All alarms except B go to a phone.** B is only shown in Home Assistant.
- **A valve that goes silent is still believed.** If a valve loses contact while it says "heating", Home Assistant can keep that old value. The relay rule and alarm C then trust it. The same goes for a dead thermometer. See "Notice dead batteries" below.
- **The relay rule repeats "on" every 5 minutes.** That is meant to restart the relay's own auto-off timer, so it only runs out when contact is lost. It works on a Shelly Plus 1. Test it on yours: if a repeat doesn't restart the timer, every long call is interrupted.
- **The defaults suit one adult in good health.** `script.heating_load_default_settings` sets night temperatures of 16°C and 15°C for long absences. Change the script before you run it if anyone at home must not get cold.
- **No alarm for a cold room.** The alarms watch the equipment, not the people.
- **With the master switch off, two things still happen.** The room thermometers are still passed on to the valves, and the relay is still switched off if something else turns it on. A house that already uses this relay gets no radiator heat while the master switch is off.

## 5. Things that often need changing

- **Notice dead batteries.** Do this for every Zigbee valve and room thermometer. In Zigbee2MQTT, turn on availability for the device, with a timeout. A battery device that stays silent longer than that becomes "unavailable", and alarm D or E goes to your phone. First check how often each device reports by itself, or a quiet one will look dead. In my house the thermometers report at least every 20 minutes, a valve has been silent for 29, and the timeout is 45 minutes. Zigbee2MQTT's default of 25 hours is too long for a valve.
- **Keeping an existing system,** such as Tado, that already runs the boiler. Use no relay. Remove the relay rule, `binary_sensor.heating_upstairs_demand` and alarms A, B, C and F. Send the targets over the home network, for example through HomeKit, and not through the maker's cloud. Turn off that system's own schedules, or they will fight with yours. Some of these valves can't take a reading from a separate thermometer; then remove the thermometer automations and alarm D's check on them.
- **No relay yet,** because the installer hasn't been. The same parts go. The valves only decide which rooms take heat while something else calls the boiler, so a room can stay cold.
- **No floor heating.** You don't need an OpenTherm gateway or its thermostat. Give the lounge a radiator valve, and add it to `binary_sensor.heating_upstairs_demand` and to alarms B, C, D and E. Also give it a thermometer automation, and replace `climate.lounge_floor` in the bedroom mode, the lounge target, the manual hold, alarm E and "lounge first". You can usually remove "lounge first" as well.
- **Both circuits run together.** Remove "lounge first" (`binary_sensor.heating_lounge_priority`). **First find out whether the floor takes hot water when only the radiators ask for heat.** If it does, the rooms downstairs can overheat, and an installer has to solve that before you fit a relay.
- **No OpenTherm readings.** Remove alarms A and F, or use another sign that the boiler is burning. A useful replacement is an alarm when a room has asked for heat for 90 minutes and hasn't warmed up.
- **Someone at home without a phone.** Don't lower the heating by phone presence. Use an "away" button with a return time, or a "someone is home" switch that wins from the phones.
- **Someone who must not get cold.** Raise the lowest temperatures, including frost, window and away. Leave out motion sensors for their rooms. Add an alarm on room temperature that goes to a phone, and let a temperature they turn up stay until they change it.
- **Late nights, weekends or shifts.** Rewrite the times so that a period may cross midnight, and add a second set of times or a calendar. For irregular hours, a "going to sleep" button works better than a clock.
- **Only some rooms get a smart valve,** for example to stay within a budget. Rooms with ordinary knobs then only get heat while a smart room calls the boiler. Start with the rooms that matter most, and say in the design which rooms this affects.
- **Weeks that differ,** such as children who live there every other week. Use a switch that follows the pattern and can be changed by hand. If nobody has answered, assume they are there.
- **A lowest temperature.** To keep a room above 17°C, set the target about a degree higher. The valve only opens below its target.
- **More rooms.** Every new room needs a mode, a target, a thermometer automation, an apply automation, and a place in the demand sensor, the manual hold, the alarms and the boost script.
- **Several people at home.** The lounge early start needs the bedroom to be empty, so in a shared house it will rarely trigger. "Lounge first" only works while no one is detected upstairs.
- **Two radiators in one room.** Give both valves the same target and the same thermometer, and add both to the demand sensor and the alarms.
- **A heat pump.** Don't use this project. See part 0 of the interview.

## 6. Build it, file by file

**The files in this repository are a template.** Keep the structure, and change what the accepted design says is different. That goes for everything: the automations, the logic, the settings, the scripts and the dashboard. Go through all of them, in this order, and put a copy in the person's own folder instead of editing the originals.

| File | What to take from the design |
|---|---|
| `heating_logic.yaml` | One mode sensor and one target sensor per room, with the modes and the order the design gives. Remove the rooms, presence signals, windows and alarms this house doesn't have. The demand sensor lists every radiator valve that may call the boiler |
| `heating_boiler_safety.yaml` | The names of the relay, the valves and the boiler readings, and the alarms that stay. The rules in section 3 come first here |
| `heating_automations.yaml` | One "apply target" and one thermometer automation per room with a valve. Remove the features nobody wants, such as drying or the midday warm-up, and add what the design adds. Put every battery in the battery check |
| `heating_settings.yaml` | Every setting, switch and timer the code still uses, and none that it doesn't. Give each new room its own |
| `heating_scripts.yaml` | The temperatures and times from the design go into `heating_load_default_settings`. The boost script needs every room that has a boost. `heating_notify` needs the phones that get the alarms |
| `heating_derived_sensors.yaml` | Remove the shower detection without a bathroom thermometer, and the gas totals without a gas meter |
| `dashboard.yaml` | See below |

**Use MCP if you can.** With a [connection to Home Assistant](README.md#connect-your-ai-to-home-assistant) the assistant looks up the real entity names, adds the dashboard itself and checks the result. Without it, the assistant writes the files and the person copies them in by hand.

- The package files are ordinary files in Home Assistant's configuration folder. Not every MCP server may write there. In ha-mcp it is a separate option that is off by default. If it is off, let the person copy the files.
- An assistant can also create the automations and helpers one by one, without package files. Then check that every entity gets exactly the name the other parts expect. Choose one way: never load the packages **and** create the same things separately.
- Ask before every change that touches the relay or the boiler, and make a backup before the first change.

### The dashboard

Do this last, because it shows what the other files contain.

- **Overview:** one card per room, one boost button per room that has a boost, and all rooms in the chart.
- **Rooms:** one section per room. A room on floor heating shows its thermostat instead of a valve. Leave out the tiles for things the room doesn't have.
- **Settings:** every setting in `heating_settings.yaml` that the person may want to change, in words they understand.
- **Health:** the alarms that are left, every valve in the thermometer table, and every battery. Leave out the boiler readings without OpenTherm.
- **Use the names the family uses,** not entity names. If you add a mode, also add its name and icon to the lists in the room cards. Otherwise it shows as a bare word.
- **Someone who doesn't like dashboards** may only need the Overview. Ask who will use it, and on what screen.
- **Without Mushroom or apexcharts-card,** replace those cards with Home Assistant's own tile and history-graph cards.

### Check it before you hand it over

- Every entity in the packages and the dashboard exists, in Home Assistant or in `heating_settings.yaml`. Search all files for the example names from section 2.
- Every room in the design is in every file, and nothing is left of the parts that were dropped.
- The values in `heating_load_default_settings` are the ones in the design.
- The configuration check passes, and every page of the dashboard opens without an "Entity not found" or a configuration error.
- Give the person a short list of what you changed per file and which part of the design it comes from.

## 7. Before going live

- [ ] The configuration check passes and the log shows no errors from `heating_` entities.
- [ ] Every page of the dashboard opens, and nothing on it is missing or unavailable.
- [ ] Every room shows a sensible mode and target through a whole day.
- [ ] Every radiator valve is set to use the room thermometer, and shows the same temperature as that thermometer.
- [ ] Opening a window changes that room to "window" after the delay.
- [ ] The relay goes off as soon as the last valve closes.
- [ ] The relay goes off by itself with Home Assistant stopped.
- [ ] After a power cut, the relay starts switched off.
- [ ] You have heated the house once without Home Assistant.
- [ ] There is a backup outside the machine that runs Home Assistant.
- [ ] A test alarm reaches your phone.
- [ ] With the batteries taken out of one valve, you get an alarm within an hour.
