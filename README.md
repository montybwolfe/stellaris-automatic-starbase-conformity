# Automatic Starbase Conformity

Take a system off a fungoid empire and that starbase stays fungoid for the rest of the game. Vanilla never refits anything you conquer.

This mod does, slowly. Every system you gain gets its own refit date 2 to 10 years out. On that day its starbase and its mining and research stations switch to your shipset, right where they are. Big conquests fill in system by system over the next decade instead of all at once.

Looks only. Nothing gets rebuilt, and modules, buildings, hull, armour, and upkeep stay exactly as they were.

| before | after |
|---|---|
| ![A plantoid outpost in a system the empire now owns](docs/images/refit-before.jpg) | ![The same outpost on its refit date, now in the owner's shipset](docs/images/refit-after.jpg) |

The same outpost just before and just after its refit date. Its modules, hull and armour didn't change.

## Rules

- Peace deals, cessions, and total-war conquest (purifiers, swarms, and the like) all count. Just occupying a starbase in a war doesn't.
- Until its date, a conquered starbase keeps its old look, saves and reloads included.
- Occupied while it's waiting? The refit is off, and a fresh 2 to 10 years starts when the occupation ends.
- Upgrade a conquered starbase to a bigger tier and the whole system refits on the spot. Modules and buildings don't count.
- Lose it before the date and the new owner gets their own timer. Take it back and anything the other lot built there gets refitted to your style.
- Change your empire's shipset and your stations follow over 2 to 10 years.
- The AI plays by the same rules. No menu, no pop-ups, no cost.

**Refitted:** starbases from outpost to citadel, mining stations, and research stations.

**Left alone:** defence platforms, observation posts, orbital rings, megastructures, habitats, special or modded starbases, and ships.

## Existing saves

Fine to add mid-game. Stations that don't match their owner's shipset get picked up within a year. To queue everything conquered before you installed it, run `event sbconform.3` in the console once.

## Compatibility

Built for 4.6 and checked on 4.6.2. It only adds its own events and overrides no game files, so load order doesn't matter and UI and shipset mods are fine. It changes the checksum, so no Ironman achievements. Safe to remove mid-game; pending refits just never happen.

## Install

Subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3850699006), then turn the mod on in your playset in the Paradox Launcher. Its place in the load order doesn't matter.

To install it by hand instead, download a release from [Releases](https://github.com/montybwolfe/stellaris-automatic-starbase-conformity/releases) and unzip it to `Documents\Paradox Interactive\Stellaris\mod\automatic-starbase-conformity`. Copy its `descriptor.mod` up one level as `automatic-starbase-conformity.mod` and add the line `path="mod/automatic-starbase-conformity"` to that copy. The launcher then lists it.

## Bugs and source

Found a bug? [Open an issue](https://github.com/montybwolfe/stellaris-automatic-starbase-conformity/issues). Common questions are in [Help](SUPPORT.md), the exact rules are in [how it works](docs/BEHAVIOR.md), and what's new is in the [changelog](CHANGELOG.md). Free and open source ([MIT](LICENSE)).
