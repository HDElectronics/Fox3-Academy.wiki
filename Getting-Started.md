# Getting Started

## Run it locally

You need git and a current [Node.js](https://nodejs.org) LTS release (CI uses Node 24).

```
git clone https://github.com/HDElectronics/Fox3-Academy.git
cd Fox3-Academy
npm install
npm run dev          # open http://localhost:5173
```

To get a single offline file:

```
npm run build        # dist/index.html, open it in any modern browser
```

The build inlines everything except the web fonts, so you can keep it on a second monitor or a tablet next
to your DCS rig.

## First flight

1. **Pick your jet** in the Jet menu, top right. The app repaints itself in that jet's cockpit colour:
   turquoise for Flankers and Fulcrums, grey for Western jets.
2. **Set units** with the button next to it (km and m, or nm and ft). Russian jets start metric.
3. **Open Learn** and follow the lesson path: Radar, TWS, Missiles, Defense, RWR. Progress is saved per jet,
   in your browser only.
4. **Open Practice** for the free TWS lab and the Radar, Missile and Defense experiments.
5. **Open Fly** for a full sortie, or **Reference** for your kneeboard.

## On a phone

![TWS lesson on a 390 px phone, Su-27 skin](images/tws-phone.png)

The 3D world stays the main surface. **World**, **Displays** and **Controls** tabs show one workspace at a
time, and switching tabs keeps the simulation running.

## Keys

Wherever you operate the radar or weapons, the app uses your jet's DCS keys where DCS has a default and shows
them as key caps on the buttons. Everything is also clickable. When a full-fidelity module has no keyboard
default, the app offers a clearly marked stand-in key.

Next: [Module Tour](Module-Tour).
