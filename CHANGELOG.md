# Changelog

## 1.0.1 (2026-12-12)

- Fixed: a captured starbase switched to its new owner's look straight away instead of waiting for its system's refit. It now keeps the old look until the refit date, in peace deals and in total wars alike (fanatic purifiers and other empires that annex as they conquer).
- New: upgrading a captured starbase to a higher tier refits the whole system on the spot. Adding modules or buildings doesn't.
- Checked against Stellaris 4.6.2.

## 1.0.0 (2026-12-05)

First release.

- Systems gained by legal transfer refit their starbase and mining and research stations to the new owner's shipset on their own random date, 2 to 10 years after the transfer.
- An occupation during the wait cancels the refit; a fresh 2 to 10 years starts when it ends.
- Stations follow when an empire changes its own shipset.
- `event sbconform.3` in the console schedules systems taken before the mod was installed.
