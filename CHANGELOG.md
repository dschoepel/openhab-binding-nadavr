# Changelog

## 5.2.2 - 2026-11-30

Bug fixes backported from the 5.3 rework. Thing types, channels and items are unchanged.

- Fixed: discovery hung, with high CPU, on NAD models without their own thing type.
- Fixed: 100% CPU and no reconnect after the receiver closed the connection.
- A receiver that is unplugged or stops replying goes OFFLINE after about 25 seconds,
  also behind a serial converter; the binding reconnects every 10 seconds instead of 60.
- Fixed: polling and reconnecting continued after a Thing was disabled or removed.
- Fixed: two receivers shared, and overwrote, each other's input names.
- The preset names file is read once, closed, and protected against XML external
  entities; a relative path is resolved against the openHAB configuration folder.
- Queries are sent as `Main.Power?` and volume steps as `Main.Volume+`; some were sent
  in forms the receiver ignores. Refresh queries are sent once each.
- Connection problems are logged at debug instead of error; the Thing status shows them.

## 5.2.1 - 2026-11-29

- Added the missing text for the two connection error statuses, which showed as
  `@text/offline.comm-error-...` keys in the UI.
- Built against the same openHAB parent as 5.2.0, so it runs on the same openHAB versions.

## 5.2.0 - 2026-10-11

- Builds against openHAB 5.2.0 (Java 21) and runs on openHAB 5.2.1.
- License headers and static code analysis rules updated for openHAB 5.2.
- Discovery lowercases the receiver serial number with `Locale.ROOT` (no change to Thing UIDs).

## 4.1.3 - 2026-10-11

- Moved out of the openhab-addons fork (branch `nadavr-4.1`) into this repository,
  keeping the binding's git history.
- Builds on its own against the released openHAB 4.1.3 parent (Java 17).
- Includes the last changes made in the fork: tuner monitor, text streams and input
  polling run on the handler scheduler; faster RDS polling with a stability filter;
  tuner refresh on power-on; Zone 4 and DAB fixes.
