# Accuracy and Scope

Fox3 Academy is a tactics trainer for DCS gameplay. It is not a flight simulator and not a weapons simulation.

## What it models

What a DCS player sees and uses: cockpit displays, key bindings, the in-game launch-zone numbers, RWR cues,
and which defensive moves work in the game. Radar, RWR and missiles are gameplay abstractions tuned to
reproduce DCS outcomes.

## What it simplifies

- **Flight**: you fly a tactical autopilot (heading, altitude, speed, G, afterburner), not stick and rudder.
- **Missiles**: tuned to DCS launch-zone numbers and speed-over-time behaviour, not modelled from real weapon data.
- **Undocumented behaviour**: a few DCS behaviours are not documented anywhere. The app labels them
  "simplified" or "not verified" instead of guessing.

Each lab has an **Accuracy notes** section, other pages a "Simplified here" note. The full list lives in
[docs/dcs-accuracy.md](https://github.com/HDElectronics/Fox3-Academy/blob/main/docs/dcs-accuracy.md).

## Where facts come from

Every DCS fact lives in `src/data` with a source in
[docs/research](https://github.com/HDElectronics/Fox3-Academy/tree/main/docs/research): module manuals,
official documentation and reproducible in-game observations. Uncertain values are listed openly.

## Found something wrong?

That is the most valuable report you can make. Open a
["Differs from DCS" issue](https://github.com/HDElectronics/Fox3-Academy/issues/new/choose) with the jet,
the page, what DCS does, and evidence (manual page, track file, Tacview capture, DCS version).
