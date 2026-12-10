# Changelog

## 0.8.0 - 2026-12-10
- A key lights by itself under a finger. Before, the whole tile lit.
- The picture's, the power's and the Auto key, and a source chosen without a script, show their new state the way
  Tessera's own tiles do: at once, and back at once when Home Assistant refuses. The picture's and the power's key
  waited for Home Assistant's answer before.
- Needs Tessera 0.4.113 or later (plugin API 0.31, firmware 0.72.0).

## 0.7.0 - 2026-11-17
- The inspector is shorter: the monitor's keys (picture, power, head line, words, size) and the Auto switches stand
  in two sections, folded until one of them has a value.
- Needs Tessera 0.4.98 or later (plugin API 0.26).

## 0.6.0 - 2026-11-09
- New: an **Auto** key beside the monitor's keys, for the source chosen now. Choose a switch for each source
  under **Auto of the 1st key** and the next ones (the order of the keys); its key turns that source's automatic
  start of the monitor on and off.

## 0.5.0 - 2026-11-09
- New: **Monitor's keys** small, medium or large. A larger row takes the large icon and larger words.

## 0.4.0 - 2026-11-09
- The monitor's head line is off unless **Head line** is turned on, so the logos get the room.
- New: **Words on the monitor's keys**. Off shows only the icons.

## 0.3.0 - 2026-11-09
- On a tile two rows high, a monitor's row under the sources: its name and state on top, a key for the picture and
  one for the power. Choose a picture switch and a power switch in the inspector.

## 0.2.0 - 2026-11-09
- The logos are built in and take the screen's colours: no more dark square behind them, and nothing is fetched from
  the internet any more.
- Logos show on every screen, the ones without pictures too.

## 0.1.0 - 2026-11-09
- First version: a row of keys with logos for a select, the chosen one in the accent colour; a tap chooses another or
  runs a script with it.
