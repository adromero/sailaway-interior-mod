# Sailaway III – Walkable Interior Mod

A fan-made mod for **Sailaway III** that lets you go below decks and live aboard: walk a
furnished interior, cook what you catch, sleep, keep the log, read the instruments on a
tablet, sail among ships on the AIS, let a wind-vane gear steer, and share the boat with a
companion.

> Not affiliated with or endorsed by the makers of Sailaway. Use at your own risk.

**[Download the latest release →](../../releases/latest)**

![The Hallberg-Rassy 69's saloon](images/hr69-saloon.jpg)

## Two boats

- **The Sailaway Cruiser 38** gets a walkable, furnished cabin: saloon, galley, nav desk,
  heads and V-berth, and a dressed cockpit.
- **The Hallberg-Rassy 69** gets a whole interior of her own: saloon and galley, the nav
  station with a working VHF and DC switch panel, the owner's cabin aft, two heads, a
  utility room, two forward cabins and the V-berth. Her doors, drawers, lockers and hatches
  open, the cabins and heads have their own light switches, and the taps, toilets and shower
  run. On deck she has laid teak, a hard top with a bimini and a storm enclosure, solar
  panels, a hydro generator and jacklines. The HR 69 is an optional part of the install;
  leave it out if you don't sail her.

On any other boat the rest of the mod (the tablet, living aboard, fishing, quests, ships)
still works, but there is no interior to walk into. The tablet greys out what the boat
you're on doesn't have and says which boat does.

| | |
|---|---|
| ![HR 69 galley](images/hr69-galley.jpg) | ![HR 69 saloon looking aft](images/hr69-saloon-aft.jpg) |
| ![The HR 69 alongside](images/hr69-alongside.jpg) | ![Cruiser 38: below decks](images/help-companionway.png) |

## What it adds

- **Living aboard:** hunger and thirst, sleep, baking bread, stores and restocking
  ashore, power and water, the ship's log and passage stats. On the HR 69 also a hot
  shower, the kettle, a herb pot, oilskins, rain into the tank, the bilge hand
  pump, and securing things for sea.
- **Long crossings:** an evening radio net on the SSB, courtesy flags, milestones such as the
  equator, a glowing wake on dark nights, an account of the time the game was closed, knots,
  a sketchbook, and (if you switch it on) gear that wears and needs mending.
- **Books:** ten old books of the sea and three new novels, to read in your hands or on the
  tablet. Add your own EPUB or text files.
- **A companion** (Ada, or Ben) to talk to on any boat, through a language model that
  runs on your own PC ([Ollama](https://ollama.com)). On the HR 69 they come aboard in
  person: they walk the boat, sit, cook, bring you a coffee and keep the watch while you
  sleep.
- **Ships and AIS:** traffic as busy as the real sea about you, day and night lights,
  and a CPA alarm.
- **A tablet** you carry round the boat: chart and instruments, the VHF, the forecast,
  music and internet radio, harbour jobs, fishing, settings, and a Help app that
  explains everything.
- **Fishing with a real rod** on the stern: troll a lure, crank a fish in with the
  scroll wheel, land it flapping in the cockpit.
- **A working galley:** pan on the gimballed stove, gas flames, each side browning on
  its own, flip it, plate it, eat it. The icebox keeps the catch.
- **A Hydrovane wind-vane self-steering gear** on the transom that steers by the wind
  (never better than the game's autopilot).
- **Cargo, fishing and VHF-radio quests,** with optional spoken radio calls generated
  on your PC.
- **Your own pictures** in the cabin's frames, from your Pictures folder.
- **Sit** on the cushions and settees, look through the binoculars, launch the drone.
- **VR** (experimental, off unless you switch it on).

| | |
|---|---|
| ![Galley](images/help-galley.png) | ![Fishing rod](images/help-fishing.png) |
| ![Hydrovane](images/help-hydrovane.png) | ![The tablet](images/help-tablet.png) |

*The Cruiser 38 pictures are partly renders of the mod's models; the HR 69 pictures are
in-game screenshots from 0.89, before her interior was rebuilt in 0.90.0.*

## Install

Download one of the installers from the [releases page](../../releases/latest):

| File | Size | What's in it |
|---|---|---|
| `…-Full-Setup.exe` | ~1.1 GB | Everything: the mod, the HR 69 interior, spoken radio voices, the in-cabin web browser and the screen mirror. You choose which parts to install. |
| `…-Lite-Setup.exe` | ~430 MB | The mod and the HR 69 interior (optional), without the voices and addons. |
| `…-Lite-noHR69-Setup.exe` | ~130 MB | The mod only, for the Cruiser 38 and other boats. |

Each installer is also on the release page as a `.zip`, for installing by hand: unzip and
run `Install.cmd`.

> **For Sailaway 1.39 or newer, and not for Steam betas.** Versions 0.90.0 and later need the
> 1.39 update of 29 December 2026, and 0.89.1 and older stop working on it.
> If you have joined a beta (Steam → Properties → Betas), switch back to *None* before
> installing.

1. Close the game.
2. Run the installer. It finds Sailaway III (the Steam version, or the standalone download
   from sailaway.world), installs
   [MelonLoader](https://github.com/LavaGang/MelonLoader) 0.7.3 if you don't have it,
   copies the mod, and asks you to start the game once so MelonLoader can finish
   setting up.
3. In the game, middle-click with nothing in front of you to bring up the tablet,
   and open **Help**.

Windows may warn that the installer is from an unknown publisher (it isn't
code-signed). Check the file against `SHA256SUMS.txt` on the release page if you
want to be sure it is the file published here.

**Updating:** install the new version over the old one. Your cabin layout,
bookmarks, TV channels, pictures, progress and settings are kept; anything new in
the update appears in its default place.

**Uninstalling:** find *Sailaway III Walkable Interior Mod* in Windows' **Settings >
Apps** and uninstall it, or double-click **Uninstall Sailaway Interior Mod.cmd** in
the game folder. To open that folder, right-click Sailaway III in Steam and choose
**Manage > Browse local files** (on a standard install it is
`C:\Program Files (x86)\Steam\steamapps\common\Sailaway III`). Either way your own
files are kept for a later reinstall. To remove those too (your cabin layout,
progress, logbook, music folder, the companion's memory of your talks, and the mod's
settings), double-click **Uninstall Sailaway Interior Mod (remove everything).cmd**
beside it. Both ask first. MelonLoader stays (Steam's *Verify integrity of game
files* removes it). Installs from before 0.89.1 have only the first file and no
Settings entry; installing 0.89.1 over them adds both.

## What goes online

The mod runs on your PC. The exceptions:

- **Extra building footprints** (optional) downloads map tiles from Microsoft while you sail.
- **The in-cabin web browser** (optional) loads the pages you open.
- **The Forecast app** fetches a forecast from Open-Meteo for the boat's position,
  rounded to about 6 nm. Its "online" switch turns it off.
- **Internet radio** in the Music app plays the streams you choose.
- **The companion** talks through Ollama on your own PC by default. If you point it at
  another machine, what you say goes there.
- **The Hydrovane in races:** the first time you engage it in a race, the mod posts
  one line in that race's chat saying you are sailing with it. Other racers see it.

Your pictures, your music files, the radio voices, the ships and everything else stay on
your PC.

## Requirements

- Sailaway III for Windows, **version 1.39 or newer, not a beta branch**, from Steam. The
  standalone version should work too, but nobody has tried it yet. Betas change
  the game's code, and on one the mod can't find what it needs and switches itself off. To
  check: Steam → right-click Sailaway III → Properties → Betas should say *None*.
- For the HR 69 interior: the Hallberg-Rassy 69 in the game.
- For the companion's talk: [Ollama](https://ollama.com) with a model (qwen3:8b by
  default). The tablet's Companion app checks and says what is missing. Without it the
  companion is quiet; everything else works.
- For VR: a headset through SteamVR / Steam Link or Virtual Desktop, and the game
  started with `-force-d3d11`. Experimental.

## Third-party components

Bundled, each under its own licence (texts are installed with them):

- [MelonLoader](https://github.com/LavaGang/MelonLoader) — Apache-2.0
- [Microsoft Rocketbox avatar library](https://github.com/microsoft/Microsoft-Rocketbox)
  (the companions' bodies) — MIT
- [Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html)
  by Quaternius (the companions' movement) — CC0
- [ambientCG](https://ambientcg.com) textures (the HR 69's wood, cloth and deck) — CC0
- [NLayer](https://github.com/naudio/NLayer) and [NVorbis](https://github.com/NVorbis/NVorbis)
  (music decoding) — MIT
- [Natural Earth](https://www.naturalearthdata.com) coastlines (the nav station's
  chartplotter) — public domain
- World Bank [Global Shipping Traffic Density](https://datacatalog.worldbank.org/search/dataset/0037580)
  (how busy the sea is) — CC BY 4.0; data from the IMF's World Seaborne Trade Monitoring
  System (Cerdeiro, Komaromi, Liu and Saeed, 2020), summed into cells and scaled by us
- DejaVu Sans fonts (the switch panel) — Bitstream Vera licence
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) v1.13.8 — Apache-2.0
- [ONNX Runtime](https://github.com/microsoft/onnxruntime) — MIT
- [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) v1.0 voices — Apache-2.0
- [Piper](https://github.com/rhasspy/piper) voices (the radio's other languages) — CC0 and
  CC BY 4.0
- [espeak-ng](https://github.com/espeak-ng/espeak-ng) data — GPL-3.0-or-later;
  the corresponding source is at https://github.com/espeak-ng/espeak-ng
- [Chromium Embedded Framework](https://bitbucket.org/chromiumembedded/cef) — BSD-style
- [OpenXR loader](https://github.com/KhronosGroup/OpenXR-SDK-Source) 1.1.63 — Apache-2.0

Used at play time, not bundled:

- [Open-Meteo](https://open-meteo.com) forecasts — CC BY 4.0
- [Microsoft Global ML Building Footprints](https://github.com/microsoft/GlobalMLBuildingFootprints)
  — CDLA-Permissive-2.0

## Feedback

Found a bug or have an idea? Open an [issue](../../issues). If something
misbehaves, attach `MelonLoader\Latest.log` from the game folder.

© A. Romero. Free to download and use.
