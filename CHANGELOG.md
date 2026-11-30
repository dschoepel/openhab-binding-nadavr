# Changelog

## 5.3.0 - unreleased (branch `build-openhab-5.3`)

- Builds against openHAB 5.3.0-SNAPSHOT (Java 21, Karaf 4.5, Jetty 12, Jakarta EE 10).
- No Jetty, Jakarta or JAXB changes were needed: the binding uses a plain TCP socket and
  JmDNS, and none of the APIs changed by the openHAB 5.3 migration.
- Thing status updates use `updateStatus(ThingStatusDetail, String)`, replacing the
  three-argument form that openHAB 5.3 deprecates for removal in 6.0. Statuses are unchanged.
- Tested on openHAB 5.3.0-SNAPSHOT (29 Nov 2026 build) with a T-778 and a C-427 tuner:
  discovery, control, tuner presets, and going offline and back online.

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
