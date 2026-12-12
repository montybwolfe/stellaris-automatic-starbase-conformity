# Automatic Starbase Conformity

In vanilla Stellaris, a starbase you take in a war keeps its old owner's architecture forever. Win a war against a fungoid empire and your mammalian realm stays dotted with fungoid starbases for the rest of the game.

This mod refits them, slowly. Every system an empire gains gets its own refit date, 2 to 10 years out. Until then its starbase and stations keep the look they had, through saves and loads. On the day, they all change to the owner's shipset in place. Different systems come due on different dates, so after a war your new territory is a patchwork that fills in over the following decade. Nothing is rebuilt, and nothing changes except the look: modules, buildings, upgrades, hull and armour all stay exactly as they were.

| before | after |
|---|---|
| ![A plantoid outpost in a system the empire now owns](docs/images/refit-before.jpg) | ![The same outpost on its refit date, now in the owner's shipset](docs/images/refit-after.jpg) |

The same outpost just before and just after its refit date. Its modules, hull and armour didn't change.

A few things follow from treating it as real work being done on real stations:

- A refit starts when a system actually becomes yours: in a peace deal or other transfer, or the moment you take it in a total war (purifiers and other total-war empires annex as they go). Occupying a starbase in an ordinary war doesn't count.
- Upgrade a captured starbase and the whole system refits on the spot. Your own yards did the rebuild, after all. Adding modules or buildings doesn't count.
- If one of your systems is occupied while its refit is pending, the work is lost. Nothing changes while it's occupied, and a fresh 2 to 10 years starts once the occupation ends.
- If a system changes hands again before its refit, the new owner's own refit date replaces the old one. If its original owner takes it back, anything the other empire built there is refitted the same way.
- If your empire changes its own shipset, your existing stations follow over the next 2 to 10 years.

There is no menu, no notification and no cost. Every regular empire in the galaxy gets the same treatment, AI ones included.

Built for Stellaris 4.6 (tested on 4.6.2).

## Install

Subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3850699006), then turn the mod on in your playset in the Paradox Launcher. Its place in the load order doesn't matter.

To install it by hand instead, download a release from [Releases](https://github.com/montybwolfe/stellaris-automatic-starbase-conformity/releases) and unzip it to `Documents\Paradox Interactive\Stellaris\mod\automatic-starbase-conformity`. Copy its `descriptor.mod` up one level as `automatic-starbase-conformity.mod` and add the line `path="mod/automatic-starbase-conformity"` to that copy. The launcher then lists it.

## Using it

There's nothing to do. It works in new games and in saves you already have.

In an existing save, the mod can't tell which of your systems were taken before you installed it, because the game doesn't keep that record. Stations that differ from their owner's own shipset are picked up within a year. If you also want systems taken earlier refitted, open the console and run `event sbconform.3` once. That schedules every owned system of every empire for the same gradual refit; systems that already look right just get an invisible same-style refit.

Which stations change:

| changes | stays as it is |
|---|---|
| starbases from outpost to citadel | defence platforms, observation posts, orbital rings |
| mining stations | megastructures, habitats, special or modded starbase types |
| research stations | ships and fleets |

## Compatibility

The mod adds its own events and doesn't replace any game file, so it should work alongside most other mods, including shipset mods. A refitted mining or research station takes one of its owner's existing designs for that station type; in vanilla those are identical apart from looks, but an overhaul mod that adds several designs with different stats could hand out a different one. Like any mod that adds events, it changes the game's checksum, so Ironman games won't earn achievements while it's on.

Removing it from a save is safe. Refits that were still pending simply never happen, and anything already refitted keeps its new look.

## Help and development

Found a bug? [Open an issue](https://github.com/montybwolfe/stellaris-automatic-starbase-conformity/issues). Common questions are in [Help](SUPPORT.md), and the exact rules are in [how it works](docs/BEHAVIOR.md). See the [changelog](CHANGELOG.md) for what's new.

Automatic Starbase Conformity is free and open source ([MIT](LICENSE)).
