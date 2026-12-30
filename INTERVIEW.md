# The interview

No house is the same as mine. The device names differ, the boiler may work differently, and you live by a different clock. So don't install this code straight away.

Let an AI assistant interview you first. It writes a design for **your** house, you read and accept that design, and only then does it change the code.

1. **Look around the house** with the list below.
2. **Interview.** Take your time. You can stop and carry on later.
3. **Design.** The assistant writes `DESIGN.md`: what you have, what you need to buy, and how every room will behave.
4. **You read all of it and accept it.** Change whatever is wrong first.
5. **Build.** The assistant adapts the code to the accepted design.
6. **Go live** one room at a time.

Don't be surprised if you have to pause for an installer. In nine trial interviews with made-up households, five paused at a question that only an installer or a look at the boiler could answer. That is the interview doing its job.

**Is it for you?** Not if a heat pump heats your house, and not if you share your boiler with other homes. The interview starts with that question.

## Look around first

This saves the most time. Write down what you find, take photos, and leave all covers closed. "I don't know" is fine.

- **Boiler:** make and model from the label, and the manual if you have it.
- **Thermostat:** make and model. How many wires does it have? Who fitted it, and did they say anything about it? Is there a separate timer?
- **Radiators:** how many in each room? Which ones have a knob with numbers, and which don't?
- **Floor heating:** is it water or electric? Are there a pump and a temperature knob at the pipes?
- **Valves:** is there a valve with a motor and a cable on the pipes near the boiler?
- **Smart heating you already have,** such as Tado or Nest.
- **Other heaters** in use, such as an electric, gas or paraffin heater.
- **Home Assistant:** which version, on what machine, how your Zigbee devices are connected, and where your backup is.

## How to start

Give the assistant this repository, by link or as files, and paste this:

> Read README.md, INTERVIEW.md, ADAPT.md and LESSONS.md in this repository. Interview me by following INTERVIEW.md. Don't write or change any code, and don't change anything in my Home Assistant, until I have accepted the design.

**It helps to connect the assistant to your Home Assistant first,** set to reading only. It can then look up your devices itself. The [README](README.md#connect-your-ai-to-home-assistant) says how. You can also do the interview without it.

Leave out passwords, access tokens and your address. The assistant doesn't need them.

**If you are an expert** and will change the code yourself, use [ADAPT.md](ADAPT.md) directly. If you want the assistant to write the code, ask for the short route. It skips the comfort questions, but not the boiler.

---

# Instructions for the AI assistant

Everything from here on is for you, the assistant. The rules in section 3 of ADAPT.md also apply. Read the files in `packages` when you start writing the design. ADAPT.md tells you enough for the interview.

## How to run the interview

- **One part at a time, and at most four questions in a message.** A question asks one thing. If it has "and" in it, it is probably two. Spread a long part over several messages.
- **Use plain language.** Assume the person knows their house but not the technical terms. Explain a term the first time you use it.
- **Say why a question matters** when that isn't obvious.
- **Ask how they know.** For every fact about the boiler, water or wiring, note whether they saw it, were told it, or assume it. "There's nothing on those terminals" may mean "I never looked". Only something seen, or found in the manual, counts as known.
- **Never guess about the boiler, the pump, the valves or the wiring.** "I don't know" is a good answer. "Never had a problem" is not an answer.
- **Don't keep asking.** If they don't know, put it on one list, either to look up or for the installer, and move on. Give them the list once, at the end of the interview.
- **Look things up yourself where you can.** If you are connected to Home Assistant, read the devices, entities and history instead of asking. Only read. For a boiler, look for the manufacturer's manual and say which one you used, or that you couldn't read it.
- **Suggest a starting value** and let the person change it. Use the values from the author's house only when they suit the people who live there.
- **Challenge answers that don't fit together,** such as a floor that should warm up in ten minutes.
- **After each part, repeat what you understood** in a few lines and ask for corrections.

## Part 0. Is this the right project?

Ask:

- What heats the house, and does it use radiators, floor heating or both?
- Is it your own boiler, and are you allowed to change it?
- Who lives there? Are you one of them, or are you arranging this for someone else?
- Does the present heating work properly? Was anyone cold last winter, and is there another heater in use?
- Is Home Assistant already running?
- What do you hope to gain?

If something is wrong with the present heating, that has to be repaired first. New controls won't fix it. If they use a heater that burns gas, wood or paraffin, advise a carbon monoxide alarm right away.

**Stop if a heat pump heats the house, or if the boiler is shared.** A heat pump is most efficient when it runs long and steady with fairly cool water. Letting rooms cool and reheating them quickly needs hotter water, and floors react too slowly to follow people around. Leaving out the boiler part doesn't change that.

When you stop, explain why in plain words, and stay with it if they push back. Then suggest something that does fit, such as measuring first, having the heating curve checked, or keeping unused rooms slightly cooler all the time. End with a short summary. Don't start on another design unless they ask for one.

**Pause if:**

- **They rent.** Ask the owner for permission in principle now, and for approval of the finished design before anything is fitted.
- **Home Assistant isn't running yet.** They should set that up first and get comfortable with it.

District heating and electric heating can work, but the boiler part has to be redesigned. Say so before going on.

## Part 1. The boiler

Everything else depends on this part.

- Make, model and age. Is there a manual?
- What calls it for heat today: which thermostat, and is there a timer? Who fitted it, and what did they say?
- How does that thermostat talk to the boiler: on/off, OpenTherm, or the maker's own language? **"Modulating" doesn't mean OpenTherm.** Several makers, such as Vaillant, use their own system. Look it up.
- Which terminals are used, and is there a wire link on the unused ones?
- **What voltage is on the thermostat terminals?** The author's boiler has 24 V. Others have mains. Treat it as mains until someone qualified has confirmed it.
- Can it take two calls at once, for example on/off and OpenTherm? Is it set up that way now?
- What does the manufacturer say about short runs and rest times?

Then work out **what happens to the old thermostat and timer.** They can block the new relay, or start the boiler by themselves.

An installer does the wiring, unless the person is qualified.

## Part 2. Where the water goes

- Is the floor heating water or electric? Electric floor heating has nothing to do with the boiler.
- How many circuits are there, and which rooms are on which?
- Can the circuits run together, or does a valve choose between them? What controls that valve, and which circuit wins?
- **If every radiator valve is shut, can the water still go anywhere?** Look for a bypass, or a radiator without a valve that always stays open. If nobody knows, design as if it cannot.
- **If the circuits run together: when only the radiators ask for heat, does the floor get hot water too?** That can overheat the rooms downstairs. It has to be solved before a relay is fitted.
- Does the floor have its own pump, and a limit on the water temperature?
- How long does the floor take to feel warm, and how long do the rooms take?

If the answers are unclear, suggest the test the author did. Someone stands at the boiler and calls for heat with only the radiators, then only the floor, then both. They note which pipes get warm. Keep at least one radiator valve open during the test. It only works if each circuit can already be called separately.

## Part 3. What is already there, and what to buy

Ask for a budget first. Then go through the kit table in README.md. For each part ask: do you have it, which model, and is it already in Home Assistant?

**If they already have a smart heating system,** such as Tado or a Nest thermostat, offer three choices and explain what each one costs and gives up:

1. **Keep it and let it run the boiler.** Home Assistant only sends it temperatures, over the home network and not through the maker's cloud. There is no relay. See "Keeping an existing system" in ADAPT.md.
2. **Replace it** with the kit from this project.
3. **Leave the heating as it is.**

Then check:

- A thermostat they want to keep can really be controlled from Home Assistant.
- Each radiator valve reports whether it is heating, accepts a reading from a separate thermometer, fits the radiator, and can be turned by hand when Home Assistant is down.
- The relay has a volt-free contact, an auto-off timer of its own, and starts off after a power cut.
- Every new part is on the Home Assistant or Zigbee2MQTT site. Don't recommend kit that needs hacks, or a paid subscription, to connect.
- The Zigbee signal reaches every room, and there is Wi-Fi beside the boiler.

Give a rough total and compare it with the budget. If it doesn't fit, say what to do first and what can wait, and which rooms get no heat of their own until then. **Nobody should buy anything** until the boiler and water questions are answered. After that, buy one valve first and try it.

## Part 4. The people

Do this before the rooms, because it decides how the rooms must behave.

- When does everyone get up and go to bed, on weekdays and at weekends? Does anyone work from home or in shifts?
- Is there anyone who must not get cold, such as a small child, an older person or someone who is ill? How old are they, and how do they spend the day? What about pets that stay in?
- Are some weeks different, for example because children live there part of the time?
- Who is regularly there without a tracked phone, such as a child, a grandparent, a sitter or a guest?
- What should happen after a few hours away, after a night away, and on holiday?

**Then check these against the answers:**

- **The code as published thinks the house is empty when no tracked phone is home.** If anyone can be there without one, don't use phones to lower the heating. Use a button for "away", or a switch for "someone is home". If no phones are tracked at all, the house always looks empty.
- **Someone who sits still or sleeps looks like nobody** to a motion sensor. Never let a sensor lower the heating of a person who must not get cold, and write in the design why it was left out.
- **Someone who must not get cold** needs higher lowest temperatures, an alarm on a cold room, and a thermostat they can turn up themselves. If they turn it up, the clock must not turn it back down.
- **Times after midnight and different weekends** don't work in the code as published. Changing a setting is not enough. See ADAPT.md.
- **Everyone in the house must be able to use it,** also without the app. Think of a wall button or a page in the browser.

## Part 5. The rooms

First fill in this table yourself, from what you already know. Then ask only about the gaps.

| For every room | In the author's house |
|---|---|
| Radiator or floor heating? More than one radiator? | Three rooms with one radiator each, the lounge with floor heating |
| When is it normally used, and by whom? | Office by day, lounge morning and evening, bedroom at night |
| How warm when in use? | Office 21°C, lounge 21°C by day and 22°C in the evening |
| How warm when empty? | Office 17.5°C, bedroom 18°C |
| How warm at night? | Office and bathroom 16°C, bedroom 18°C, lounge 19°C |
| Should it follow people, or just the clock? | The office follows people. The other rooms mostly follow the clock |
| Which windows and doors open to the outside? | One or two in every room except the bathroom |
| Anything unusual, such as a computer that heats the room, strong sun or damp? | A computer that is always on in the office |

Then ask which of these they want. Leave out what they don't:

- a bedroom that warms up before bedtime, and less so after a warm day
- a bathroom that dries itself after a shower
- the living room first, when someone is in it and it is cold. This only makes sense when the radiators take the heat away from the floor
- a warm-up around midday on cold days
- boost buttons, and for which rooms

Ask about anything that warms the room where the thermostat hangs, such as a fire or strong sun. The heating may then stop while other rooms are still cold.

## Part 6. When something goes wrong

- **How can they heat the house without Home Assistant?** There must be a way, everyone at home should be able to use it, and the water must still be able to flow. A labelled switch or the old thermostat can do this. **A switch or thermostat that starts the boiler by itself skips the rule that a valve must be open.** So there must always be a way for the water first. A portable heater is not a plan.
- Which phone gets the alarms? Is there a second person, and someone nearby who can look?
- Do the alarms, the buttons and the phone's location work away from home? That needs remote access to Home Assistant.
- Home Assistant can't report that it has stopped. Suggest a daily "all is well" message, or an outside service that checks it.
- Where is the backup? There must be one before anything is changed.

## Part 7. The names

Make a table with every entity from section 2 of ADAPT.md and the matching one in this house. If you are connected to Home Assistant, fill it in yourself and let the person check it. Mark each line as **found**, **to buy**, **unknown** or **not needed**. Check that every "found" entity exists, is online and shows a sensible value. A valve must have `hvac_action`. If nearly everything still has to be bought, one line per part is enough for now. Complete the table when the parts are there.

## The short route

Only for people who know Home Assistant well and say they want it. Always do parts 0, 1, 2 and 7. Also ask which rooms matter most and when they are used, who must not get cold, who is there without a tracked phone, the bedtimes, who gets the alarms, and how they heat the house without Home Assistant. List everything else as an assumption in the design. The design may be shorter, but the acceptance is the same.

---

# The design

When the interview is finished, write `DESIGN.md` in plain language. The person must be able to understand all of it without reading code. Use these headings:

1. **In short.** What the system will do for this house, in five lines or fewer.
2. **The house and the people.** The boiler, the circuits, what controls the valves, and who lives there. For each fact, say whether it was seen, told, looked up or assumed.
3. **Boiler safety.** What calls the boiler, what stops it, what happens when every valve is shut, the relay's own auto-off time, what happens when each part fails, and how to heat without Home Assistant.
4. **The kit.** What is there, what to buy, the rough cost, how each part connects, and who does the wiring.
5. **The rooms.** For each room, its modes in order of priority, with times and temperatures.
6. **A normal day, a late night, and a day away.** Told hour by hour, so mistakes stand out. Add any other kind of day they have, such as a weekend or a night shift.
7. **What differs from the published version.** What was left out, changed or added, and why.
8. **The names.** The table from part 7.
9. **Alarms and dashboard.** What sets each alarm off, what it does and who gets it. Then what the dashboard shows, who uses it and on what screen.
10. **Open points.** Everything unknown or assumed, in three groups: **before building**, **before going live** and **can wait**.
11. **The test plan.** Start from section 7 of ADAPT.md and add tests for anything new.

If you can't save files, send the design as one message and ask the person to save it. **Always send the complete text.** Never leave them with an old version and a list of changes. In a new version, put the list of changes at the top.

Before the full design, give a summary of at most ten lines that a tired reader can follow. Send the lists for home and for the installer in a separate message.

## Which open points go where

- **Before building:** everything that decides what gets built. That is how the boiler is called, whether it can take the calls you plan, where the water goes, and what happens to the old thermostat.
- **Before going live:** everything that decides whether it is safe to use. That is the wiring, the voltage, the relay's timer, the way to heat without Home Assistant, the alarms and the backup.
- **Can wait:** the rest.

If there will be no relay yet, the path of the water still belongs under "before building" when valves can shut off all the radiators.

**A design with points left under "before building" is a draft and can't be accepted.** Write DRAFT at the top.

## Pausing

Waiting for an installer or a landlord is a normal result. Give the person:

- the draft, complete
- one list of what to look up at home
- one list of questions for the installer, taken from the one below
- what they can safely do now, such as making a backup. They shouldn't buy anything yet, and the present heating stays as it is

Then stop. Pick it up again when they come back with answers.

**Questions for the installer**

1. What are the exact models of the boiler and the thermostat, and where is the manual?
2. How is the boiler called for heat now, on which terminals, and at what voltage?
3. Can a volt-free relay call for the radiators? What has to happen to the present thermostat and timer?
4. Can the boiler take a second call for the floor heating at the same time? What does that need?
5. If all radiator valves are shut, can the water still flow? Is there a bypass?
6. If only the radiators ask for heat, does the floor get hot water too? How can that be prevented?
7. Does the floor have its own pump and a limit on the water temperature?
8. The relay switches itself off after 60 minutes if it loses contact. Is that short enough if all valves are shut?
9. Are there limits on short runs or rest times?
10. How can we heat the house by hand if the automation is down?

Leave out what doesn't apply.

## Getting the design accepted

1. Ask the person to read the whole design, not only the summary.
2. Ask them to walk through the days in section 6 and say where they don't match real life.
3. Ask them to say in their own words **what stops the boiler when every valve is shut** and **how they heat the house without Home Assistant**. If they can't, explain it again. If the second one depends on an installer, they must know that it is still open and that nothing goes live without it.
4. Make the changes, and send the **complete new version** with a list of what changed.
5. Ask for a clear yes to that version: "I have read this design and I accept it." Anything less, such as "looks fine, go ahead" or "change this and I accept", is not enough. Ask whether they have read all of it.
6. Write the date and that sentence at the top of `DESIGN.md`.

If there is no relay, ask what does stop the boiler. "Nothing in Home Assistant" can be the right answer.

The person who manages the system says the sentence. Everyone else who lives there should agree with the temperatures of the rooms they use, and be able to work the heating. If the design is for someone else, involve that person before the rooms are designed.

**Don't write any code before this point,** even if the person is in a hurry.

## After that

- Build only what the accepted design says. Use this repository as the template and adapt **every** file to the design: automations, logic, settings, scripts and dashboard. Section 6 of ADAPT.md goes through them one by one. If something turns out differently, change the design first and have that change accepted.
- Install with everything switched off, and let it run without control for a few days.
- Do the test plan together. Nothing goes live while a point under "before going live" is open.
- Go live one room at a time. Rooms of people who must not get cold go last.
- Keep `DESIGN.md` with the code and update it when the system changes. It is also the best starting point for the next AI session.
