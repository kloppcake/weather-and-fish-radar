# Storm Ranger

**Live site: https://kloppcake.github.io/weather-and-fish-radar/**

That URL is the app. It needs no install, and on a phone you can add it to
the home screen from the browser menu — it carries a web app manifest and a
service worker, so it opens full-screen and still loads with no signal. The
page itself is always fetched fresh, so you never open it to a stale sky;
only the shell and icons are cached.

The same `index.html` also runs as a Windows desktop app through Electron.
Those instructions are below.

> **One repo, one site.** Everything lives in this folder. There used to be a
> second git repo in the parent directory pointing at the same GitHub remote
> with an unrelated history; it has been disabled (its `.git` was renamed to
> `.git-disabled-20261022`) so a push from there can no longer overwrite this
> one. The loose copies still sitting in the parent folder are not used by
> anything.

---

## Desktop App (Windows)

A Tampa Bay storm and water station in a single window: live radar with a
forecast loop, the local forecast, National Weather Service warnings, and a tide
and fishing analyzer built on the NOAA gauge at St. Petersburg.

---

## What is on screen

**Live radar.** A dark map of the Greater Tampa Bay area with two hours of past
radar scans and a projected loop that runs an hour ahead. Drag to pan, use the
+ / − buttons or **Ctrl + scroll** to zoom, and the crosshair button snaps back
to your location. On a phone or tablet the map takes gestures directly: one
finger pans in any direction, two fingers pinch to zoom and pan together, and a
double tap zooms in. Because the map owns those gestures, scroll the page from
anywhere outside it. The timeline under the map plays the loop; blue ticks are real
scans, amber ticks are the forecast, and the white **NOW** line divides them. The
loop spends most of its length in the past, so the **NOW** button jumps straight
to the latest scan and holds there; it lights up while that is the frame on
screen.
Dashed rings mark 10, 25 and 50 miles from where you are standing.

**Tap the map for the tide there.** Anywhere — a bridge, a flat, a pass. The
nearest NOAA gauge to that exact point opens a small callout beside it with the
tide curve, how long until the next high or low and what height it reaches, the
level right now, and the turn after that. There are **73 gauges around the bay**,
so a tap usually lands within a mile or two of one; across eighteen real fishing
spots the nearest averages 1.8 miles. The callout always says how far away the
gauge actually is. Close it with the ✕ or the Escape key.

**Why the distance matters, and why a far gauge is refused.** The tide runs up
the bay rather than across the land beside it. Today's morning high reaches
Egmont Key at the mouth at 00:11 and Safety Harbor at the head of Old Tampa Bay
at 03:43 — three and a half hours later, and half a foot higher. That is roughly
ten minutes of lag per mile along the bay axis, so a gauge far from the tap is
not a slightly worse answer, it is the wrong one. Two rules follow. A gauge more
than **15 miles** off is never used, which is why a tap near Tampa is no longer
answered by Cedar Key a hundred miles away. And a gauge is only a candidate if
the straight line to it crosses no land: Clearwater Beach is eight miles from
Safety Harbor but four and a half hours apart, because one faces the Gulf and
the other sits at the head of a different arm. When nothing qualifies, the
callout says so and names the nearest gauge and its distance rather than
charting a number that does not belong to the spot.

There is no way to do better than this. NOAA publishes tide predictions only at
stations — there is no endpoint for an arbitrary latitude and longitude, and the
hydrodynamic model that would give one (TBOFS) had its public query service
retired in 2023. The 73 stations *are* NOAA's answer to the spatial problem: a
subordinate station is defined as the tide at that spot, expressed as an offset
from a reference gauge.

Only **seven of those gauges measure anything** — St. Petersburg, Clearwater
Beach, Old Port Tampa, Port Manatee, East Bay, Fort Myers and Cedar Key. They
are drawn and named at any zoom, and their callout adds the live water level in
green over the prediction, plus water temperature and wind where the sensors
exist. The other 66 are prediction-only: they appear as small marks once you
zoom in, and their callout says *predicted, not measured* and points at the
nearest gauge that does measure.

Tapping the map never changes the fishing panel on the right — that keeps
reading whichever gauge you chose in Settings. If you want it to follow, the
callout for a gauge with sensors offers a button to hand it over.

Under the map sit the three numbers worth a glance before you go out: **water
temperature, wind and gusts**. Wind is in knots because that is what the gauge
reports and what a marine forecast speaks, with your chosen units on the line
below. Each one says where it came from — the NOAA gauge has the sensor at
St. Petersburg and Clearwater Beach, and the forecast model fills in for wind at
the stations that do not.

**How the forecast loop works.** RainViewer publishes a nowcast feed, and the app
uses it whenever it has frames. It is frequently empty on the keyless feed, so
the app also measures the motion of the rain itself: it compares the last two
scans, finds the displacement that best lines them up, and slides the latest scan
along that track. The legend under the map says which one you are looking at and
which way the storms are moving. If the sky is too empty to correlate, it falls
back to the 700 hPa steering wind from the forecast.

**Forecast.** Current conditions, then a row of tiles covering the day's high and
low, heat index with its NWS danger wording, feels-like, rain chance and amount,
humidity, wind and gusts, UV index, and sunrise/sunset. Below that an hourly
chart with Temperature, Precipitation and Wind tabs — the temperature tab draws a
dashed line for what it actually feels like — and an eight-day strip. Click any
day to move the chart to it.

**Warnings.** Active National Weather Service alerts for your coordinates appear
at the top of the page, colour-coded by severity. Tap one for the full text.

**Changing location.** The radar header is a button. Click it for a search box
covering Florida, Georgia, South Carolina and North Carolina, plus your saved
spots. Your choice is remembered. Searched spots get radar and forecast; they
have no water station behind them, and the panel says so rather than guessing.

**The right-hand rail is the fishing and water analyzer.** It shows:

- A **bite score** out of 100 with the verdict and every input listed, so you can
  disagree with it. It blends tide flow rate, solunar timing, moon phase, wind and
  the six-hour barometer trend. It is a rule of thumb, not a prediction.
- **Next tide** with a live countdown, the predicted height, and where the water
  is right now.
- A **tide chart** covering the next 22 hours: the predicted curve, the highs and
  lows marked with their times, and the live gauge reading drawn in green over the
  last three hours so you can see surge against prediction.
- The **next four tides** as a compact strip, with the one coming up highlighted.

Two further cards are switched **off by default** and can be turned on under
*Fishing panel* in Settings:

- **Station observations** — air temperature, wind and gusts, barometer with its
  trend, moon phase, and the surge figure.
- **Solunar periods** — the major windows when the moon is overhead and underfoot,
  and the minor ones at moonrise and moonset, computed from the moon's actual
  position for your coordinates rather than a lookup table.

Hiding them changes nothing about the score. Wind, barometer and the solunar
times still feed it; the switches only decide whether you also read the detail.

Smaller bay stations carry tide predictions but no sensors; those tiles say so
rather than showing a stale number.

**And something else.** There is a lure hanging in the empty space under the
tide card. It is not a button and it is not labelled. Clicking it is worth
doing.

**Settings** (top right) holds your location, tide station, units, radar
appearance, and the detector tuning sliders that used to sit on the main page.
Everything there is remembered between runs.

---

## Adding a saved location

Open `index.html`, find `const LOCATIONS = [` near the top of the script, and add
an object. Nothing else needs touching — the radar, forecast and water panel all
key off it.

```js
{
  id: 'my-spot',                       // anything unique
  name: 'Full name shown in the list',
  short: 'Short name for the header',
  lat: 35.1234, lon: -77.1234,
  zoom: 9.2,                           // starting radar zoom
  waterType: 'brackish',               // 'salt' | 'brackish' | 'fresh'
  noaaTideStation: null,               // CO-OPS id for tides, or null
  usgsSites: [                         // river gauges, or []
    { id: '02084472', label: 'Pamlico River at Washington', role: 'local' },
    { id: '02083500', label: 'Tar River at Tarboro',        role: 'upstream' }
  ],
  nwpsGauge: null                      // NWS river-forecast LID, or null
}
```

Find a USGS site id at [waterdata.usgs.gov](https://waterdata.usgs.gov/) and a
tide station at [tidesandcurrents.noaa.gov](https://tidesandcurrents.noaa.gov/).
Check the gauge actually reports what you expect before adding it; plenty publish
a parameter that returns nothing but the no-data sentinel.

## What the water types mean

A **Salt | Brackish | Fresh** control sits at the top of the rail, but only
where there is a choice to make. A location is offered Salt if it has a NOAA
tide station, and Brackish and Fresh if it has river gauges. Tampa Bay has
tides and no river gauges, so it gets no control at all; Washington has gauges
and no usable tide station, so it gets Brackish and Fresh. When a location does
offer a choice, your override is remembered for that spot.

- **Salt** reads NOAA CO-OPS: tide predictions, the live gauge, water
  temperature, wind and barometer. The bite score leans on tide flow.
- **Brackish** reads USGS river gauges and adds a reminder that the water level
  is driven mostly by wind here, with only a small tide.
- **Fresh** reads the same USGS gauges without the tide note.

In fresh and brackish the bite score ignores tide phase entirely and works from
barometer trend, the dawn and dusk window, water temperature trend and river
stage trend. Steady or slowly falling water scores better than a fast rise,
which usually means dirty water. Each factor shows its share of the score, and
any factor with no data is dropped and the rest re-weighted, with the card
naming what was dropped.

## Where the river data comes from

USGS instantaneous values, which report every parameter the gauge carries. Only
parameters that actually return readings get a row, so you never see a blank
one. Two quirks worth knowing:

- A missing reading comes back as **-999999**, not as an absent value. It is
  filtered out by value.
- A tidal gauge can legitimately report **negative discharge** when the river
  runs backwards on a flood tide. That is shown as "flowing upstream", not
  treated as an error.

Each panel links the public page for every station it read.

---

## One-time setup

### 1. Install Node.js
Download the **LTS** version from https://nodejs.org and run the installer (click
Next through the defaults). This gives you the `npm` command the next steps need.
You only do this once, ever.

To confirm it worked, open **Command Prompt** (press the Windows key, type `cmd`,
hit Enter) and run:

```bash
node --version
```

If it prints a version number (like `v20.x.x`), you're set.

### 2. Open this folder in Command Prompt
In File Explorer, open the `storm-ranger` folder. Click the address bar at the
top, type `cmd`, and press Enter — a Command Prompt opens already pointed at this
folder.

### 3. Install the app's pieces

```bash
npm install
```

This downloads Electron (the thing that turns the HTML into a real app). It takes
a few minutes and prints a lot of text — that's normal. Only needed once.

---

## Run it

```bash
npm start
```

The Storm Ranger window opens.

- **F11** = fullscreen storm-station mode. **Esc** leaves fullscreen.
- **Esc** also closes the settings panel.

To close it, close the window like any program.

---

## Make a real installer (optional)

When you want a double-click app you can install and pin to the taskbar:

```bash
npm run build
```

This creates a `dist` folder containing **Storm Ranger Setup 1.0.0.exe**. The
build is large (a few hundred MB) because it bundles its own browser engine —
that's what makes it standalone.

---

## Where the data comes from

Everything is keyless and free, and the app talks to these directly:

| Layer | Source |
| --- | --- |
| Radar tiles | RainViewer |
| Basemap and labels | Esri Dark Gray Canvas |
| Forecast | Open-Meteo |
| Warnings | US National Weather Service |
| Tides and station observations | NOAA CO-OPS |
| River gauges | USGS Instantaneous Values |
| Location search | Open-Meteo Geocoding |

Hosting is GitHub Pages, served from `main` at the repository root. A
`.nojekyll` file keeps Pages from running the site through Jekyll.

Radar tiles exist up to zoom 7 on the keyless feed, so zooming past that scales
the last available level over a sharper basemap — expect the precipitation to
soften while the coastline stays crisp.

Warnings and tides are US-only. Radar and forecast work anywhere; put any
coordinates into Settings.

---

## Troubleshooting

- **`npm` is not recognized** — Node didn't install, or the Command Prompt was
  already open before you installed it. Close it, open a fresh one, try again.
- **Radar says "radar offline"** — no internet, or RainViewer is having a moment.
  Press **Refresh**. Everything else keeps working without it.
- **No amber forecast frames** — there is nothing moving to project. The legend
  says so directly.
- **Tide tiles, or the strip under the radar, show em-dashes** — that station has
  tide predictions but no physical sensors. Settings now only offers the seven
  gauges that measure, so this should no longer happen; a saved preference for a
  prediction-only gauge is moved to the location's default on the next load.
- **A map callout says "No gauge here"** — also working as intended. Every NOAA
  gauge is either past the 15-mile limit or on the far side of land from the spot
  you tapped, which at ten minutes of tide lag per mile makes it the wrong answer
  rather than a rough one. The note names the nearest gauge and its distance so
  you can judge for yourself. Expect this out in the Gulf, well inland, and
  anywhere outside Tampa Bay — the Tar River location has no tide gauges at all.
- **A map callout says "predicted, not measured"** — working as intended. NOAA
  publishes only a high/low table for that gauge, with no continuous series, so
  the curve between the highs and lows is drawn rather than fetched. The extremes
  and their times are NOAA's own figures.
- **The map looks stretched, or part of it is blank** — this was a real bug and is
  fixed. The canvas now re-checks its own size before every frame, so it recovers
  on its own within a fraction of a second even when nothing reports the change.
- **The map is fine but there is no colour on it** — the map says so itself. When
  nothing is falling inside the view, a note appears in the bottom-left reading
  "No rain in view" along with the distance and bearing of the nearest rain, so an
  empty radar can never be mistaken for a broken one. Tampa is dry for most of the
  winter and this is the normal state of things.
- **Nothing happens on `npm start` the very first time** — make sure `npm install`
  finished without a red `ERR!` at the end. If it errored, run `npm install` again.

---

## A note on privacy

The app has no camera or microphone access at all. The only thing written to disk
is your settings. Your coordinates are sent to the forecast, warnings and tide
services, because that is how they know what to answer with.

`index.original.backup.html` is the original lightning-rangefinder version of the
app, kept for reference. It is not part of the build, and the rangefinder has been
removed from the current app entirely.
