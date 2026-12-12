# How it works

## When a refit is scheduled

- **A transfer.** When an ordinary empire gains a system's starbase from a previous owner, the system gets one refit date, drawn uniformly from 730 to 3,650 days (2 to 10 years) after that day. That covers peace deals, ceded or gifted systems, and total-war conquest, where taking the starbase annexes the system on the spot. An ordinary war's occupation is not a transfer.
- **Your own shipset change.** Once a year each empire checks its starbases and mining and research stations. Any whose look no longer matches the empire's current shipset gets its system scheduled the same way.
- **On request.** `event sbconform.3` in the console schedules every owned system of every ordinary empire that isn't already waiting.

A system needs nothing when the empire it comes from already used the new owner's shipset and its stations already show it. When an empire takes back a system from someone with a different shipset, the system is still scheduled, because anything the other empire built or upgraded there shows that empire's style; stations that already look right just get an invisible same-style refit.

## While it waits

When a starbase changes hands, the mod stores the style the system's stations show on the starbase itself, so it keeps that look until the refit, including after saving and loading. The starbase and its mining and research stations keep matching the whole time. Adding modules or buildings in the meantime keeps that look too.

## When the date arrives

All of the owner's eligible stations in the system are refitted together, to the owner's shipset on that day. If the owner changed shipset during the wait, the refit uses the new one.

**Upgrading brings it forward.** When the owner upgrades the starbase to a higher tier while a refit is pending, the whole system is refitted that day instead.

## What resets the wait

- **Occupation.** Taking a starbase in a war means shooting it down, so a pending refit is lost when the system is occupied, and nothing is refitted while it stays occupied. A fresh 2 to 10 years starts on the day the occupation ends.
- **A new owner.** If the system changes hands again, the new owner gets a fresh date of its own.
- **Losing the starbase.** A system that ends up with no starbase or no owner is forgotten.

## What is refitted

| refitted in place | never touched |
|---|---|
| outposts, starports, starholds, star fortresses and citadels | defence platforms, observation posts and orbital rings |
| mining stations | megastructures, habitats and special or modded starbase types |
| research stations | ships, fleets, leviathans and other empires' assets |

A refit changes the model only. Size, modules, buildings, hull, armour, shields and upkeep are the same before and after, and there's no cost, notification or modifier.

## Under the hood

Each pending system keeps a few hidden flags and variables. A hidden timer checks the system about once a month until its refit date, so there is no galaxy-wide scan, and steps left over from an earlier owner or occupation do nothing. All of it lives in the save and survives saving and loading.
