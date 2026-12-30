# Lessons learned

**A relay can get stuck on.** One evening the boiler relay lost its connection while it was on. The valves closed, Home Assistant could not switch it off, and the boiler kept lighting into a closed circuit until the next morning. The alarm did go off, but only on a screen nobody was looking at. Set an auto-off timer in the relay itself, and send boiler alarms to a phone. Then let Home Assistant repeat the "on" command every few minutes while heat is needed. The timer keeps starting again, and only runs out when contact is really lost.

**"No automation did this" does not mean a person did.** Home Assistant can tell when one automation triggers another, but an automation started by the clock looks the same as a manual change. In one month, 9 of 18 "manual changes" were false: some after restarts, some from the 15-minute repeat, and some from a thermostat repeating an old value a minute late. Now a change only counts if it differs from what the system asked for and the target has been stable for 90 seconds.

**After a restart, every motion sensor looks as if it has just changed.** The office once heated for half an hour with nobody there. Record the start time and ignore changes in the first two minutes.

**A quiet thermometer is not a dead one, but a dead one can look fine.** Many Zigbee thermometers mostly report when the temperature moves, so silence alone proves little. By default Zigbee2MQTT doesn't mark a dead device as unavailable either: it just keeps the last value. For two months nobody noticed that the "device offline" alarm could never go off for a single valve. Let every device report at a fixed interval, and turn on availability with a timeout to match.

**Pass the room temperature to the valve on every change.** Doing it every 15 minutes made the valve overshoot.

**Put the on/off margin in one place.** The valve has one. Adding a second one in Home Assistant made them fight.

**Motion sensors stay on all night above a sleeping person,** so motion in the bedroom does not mean someone is up.

**Smart bulbs on a wall switch give misleading states.** Use a light sensor as well.

**Windows bounce.** A contact can report closed and open again within a second. Treat it as closed only after 30 seconds.

**Decide once.** "Is it a cold night?" should be answered once an evening. A reading that wobbles around the limit will flip the target all evening.

**The weather at one moment is not the weather that day.** After a mild day a room holds its heat. A 24-hour average takes that into account; a single evening reading does not.

**Find out what your zone valve does.** Here it is a diverter: the floor gets nothing while the radiators are calling. That one fact shaped half of the design. A 25-minute test with someone at the boiler answered what months of guessing had not.

**The valve's own thermometer is in the wrong place.** It sits next to the hot radiator. Set every valve to use the room thermometer before you do anything else.

**A valve can forget its settings after a battery change.** Check that it still uses the room thermometer.

**Losing the internet is not the same as losing the network.** Home Assistant keeps heating without the internet, but not if the Zigbee coordinator or the relay goes down with it.

**The house can look empty with someone in it.** Phones and motion sensors only see people who carry a phone or move. One of the trial households was a made-up woman of 84, and the only tracked phone was her son's. Without a change, her heating would have dropped every time he went to work.
