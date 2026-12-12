# Changelog

## 1.0.2 (2026-12-12)

- Fixed: in 1.0.0 a conquered starbase could switch to its new owner's shipset straight after a war, or the next time the game was loaded, instead of waiting for its system's refit date. Conquered starbases now keep their old look through saves and loads until the refit, whether they came in a peace deal or were taken in a total war (purifiers and the like).
- New: upgrade a conquered starbase to a bigger tier and the whole system refits on the spot. Modules and buildings don't count.
- Docs: the description of what the mod is for is back to how it was in 1.0.0. In the base game a starbase keeps its builder's look; only this mod's refit changes it.
- Checked against Stellaris 4.6.2.

## 1.0.1 (2026-12-12)

## 1.0.0 (2026-12-05)

First release.

- Systems gained by legal transfer refit their starbase and mining and research stations to the new owner's shipset on their own random date, 2 to 10 years after the transfer.
- An occupation during the wait cancels the refit; a fresh 2 to 10 years starts when it ends.
- Stations follow when an empire changes its own shipset.
- `event sbconform.3` in the console schedules systems taken before the mod was installed.
