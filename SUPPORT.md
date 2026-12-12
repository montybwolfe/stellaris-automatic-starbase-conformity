# Help

If you've found a bug, please [open an issue on GitHub](https://github.com/montybwolfe/stellaris-automatic-starbase-conformity/issues). Include the mod version, your Stellaris version and your playset, what you expected and what happened.

## Common questions

### I took a system and nothing changed

That's expected. Each system waits somewhere between 2 and 10 years before its refit, and its starbase keeps the old look until then. Occupying a system in an ordinary war doesn't count either. It has to become yours, in the peace deal or, in a total war, when you take it. Upgrading the starbase to the next tier refits the system straight away.

### A starbase I captured switched to my look straight away

That was a bug in 1.0.0: a captured starbase could switch the next time the game was loaded. Update to the latest version. Starbases captured after that keep the old look until their system's refit, through saves and loads. Ones that already switched stay as they are.

### A system is taking longer than 10 years

Its refit was probably reset. An occupation during the wait cancels the work, and a fresh 2 to 10 years starts once the occupation ends. A system that changes hands again also starts over with its new owner.

### My defence platforms still look like the old empire's

Only starbases and mining and research stations are refitted. The other stations either can't be changed in place or haven't been tested well enough yet.

### Systems I conquered before installing the mod haven't changed

The game doesn't record who built a station, so the mod can't find those systems by itself. Run `event sbconform.3` in the console once to schedule every owned system.

### Does it cost anything or change any stats?

No. The refit only changes the model. Modules, buildings, upgrades, hull, armour and upkeep stay the same.
