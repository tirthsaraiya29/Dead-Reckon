# Dead-Reckon

**Drive and explore the entire real Earth in first person, completely offline on Android, and free forever.**

Dead-Reckon is an open-world driving and exploration game built around real-world geography. Every continent, city, mountain range, coastline, ocean, and island is part of one continuous planet. You start with a small app download, add the regions you want to explore, and play anywhere—even in airplane mode.

---

## 1. The Vision and Core Rules

Dead-Reckon is built around a strict set of promises:

* **The Entire Earth:** Every part of the planet has a playable representation, including oceans, coastlines, and islands.
* **Real Geography:** Real roads, building footprints, hills, mountains, and water are used wherever open, legally reusable data exists.
* **First-Person Only:** Gameplay is strictly first-person—behind the wheel in a cockpit or on foot. There is no third-person gameplay camera.
* **100% Offline Play:** Once a region is downloaded (or imported locally), no internet connection is needed to drive, explore, save, or load.
* **Small Base App:** The main Android app stays small. It includes the game, the global low-detail Earth, and the region manager. High-detail regions are downloaded separately only when you want them.
* **Smart Storage:** You can pin favorite regions to keep them offline, or delete cached regions to free up phone space. Deleting a region **never** deletes your save games.
* **Runs on Every Phone:** The game adapts to your device—from budget phones to flagships—to deliver the highest steady frame rate your phone can handle without overheating.
* **Free Forever:** No paid countries, no subscriptions, no paywalls, and no required accounts.
* **Safe Saving:** Multiple manual save slots, automatic checkpoints (autosave), and one-tap quick save/quick load.

---

## 2. How the Project is Split

Instead of trying to cram the entire planet into one giant game file, Dead-Reckon is built as **two separate systems**:

1. **The Android Game (`game/`):** Built with **Unity LTS + URP**. It runs on your phone, renders the nearby world, handles driving physics, manages your saves, and loads region packages from local storage.
2. **The World Builder (`world-pipeline/`):** Runs on a desktop computer or server—never on your phone. It takes raw, openly licensed map and elevation data, cleans it, builds 3D terrain, roads, and buildings, compresses everything, and packs it into versioned region files.

The Android app never needs to process raw planet maps. It only reads clean, pre-built region packages.

---

## 3. How the World Works

### Real-World Coordinates
Standard game engines lose accuracy when you travel far from the center of a map. To fix this:
* Every saved location and map feature uses real Earth coordinates (**latitude, longitude, and height**).
* As you drive, the game quietly shifts the nearby 3D world around you (a **floating origin**) so physics, steering, and graphics stay rock-solid anywhere on Earth—including across the poles and the International Date Line.

### Seamless Loading (No Loading Screens)
As you drive, the game looks ahead along your route and loads nearby map chunks from your phone's storage in the background.
* **Close to you:** Full-detail roads, collision, buildings, and terrain.
* **Mid-distance:** Simpler buildings and hills.
* **Far away:** Low-detail horizon and global terrain.
* **If a high-detail region is not installed:** The game never blocks you. It smoothly falls back to the built-in global Earth layer and lets you keep going.

### Oceans and Coastlines
Oceans cover most of Earth, so storing giant textures for them would waste gigabytes of space. Instead:
* We store compact underwater depth data (bathymetry) and real coastline shapes.
* Waves, water color, and reflections are generated live on the phone based on water depth, sunlight, and weather.

### Honest Detail
Not every place on Earth has perfect open map data. Where real building heights or street photos are missing, the game fills in the gaps using region-appropriate procedural buildings and materials—and internally marks what is real vs. estimated.

---

## 4. Offline Regions and Storage

World data is split into independent, versioned region packages.

* **Safe Downloads:** Every package is checked with file hashes and a digital signature before it is installed. Corrupted or tampered files are rejected automatically.
* **Local Import:** You can also import region packages from local files without needing a server.
* **Pin and Clean:** Pin regions you want to keep forever. When you need space, remove unpinned regions with one tap—and reinstall them anytime later.
* **Clear Sizes:** The region manager shows download size, installed size, and temporary space needed before you start.

---

## 5. Save System

Your progress is completely separate from downloaded map files.

* **Manual Saves:** Multiple named slots with timestamps, location, vehicle, and playtime.
* **Autosave:** Saves automatically at safe checkpoints and after completing goals.
* **Quick Save / Quick Load:** One tap to save or jump back to your last quick save.
* **Crash-Safe:** Saves are written to a temporary file first, verified, and then swapped into place. If your phone dies or the app is force-stopped mid-save, your previous save stays safe.
* **Survives Region Cleanup:** Because saves store real Earth coordinates, deleting a region package never breaks your save.

---

## 6. Performance on Every Android Phone

Instead of promising an unrealistic fixed frame rate on every device, Dead-Reckon targets the **highest steady frame rate** your specific phone can hold comfortably.

* **Four Quality Tiers:** Low, Balanced, High, and Ultra (with automatic detection at startup).
* **Live Adjustment:** The game watches frame times, memory, and phone temperature. If your phone starts getting hot or dropping frames, it gently lowers heavy effects (like mirror updates, shadows, or render scale) without restarting.
* **Battery Friendly:** Pauses rendering when in the background, avoids unnecessary background work, and includes a battery-saver mode.

---

## 7. Data Sources and Legal Rules

We **never** scrape Google Maps, Google Earth, Street View, or copyrighted game assets. Every piece of world data comes from openly licensed, redistributable sources:

* **OpenStreetMap:** Roads, paths, building footprints, waterways, and landmarks.
* **Copernicus DEM:** Global land elevation and mountains.
* **Natural Earth:** Global borders, coastlines, and low-detail Earth fallback.
* **GEBCO & NOAA:** Ocean depth (bathymetry) and coastal data.
* **Open Land-Cover & Building Datasets:** Forests, deserts, biomes, and building heights where available.

Every package includes a provenance record and attribution file showing exactly where its data came from. A package cannot be published unless its license allows offline redistribution.

---

## 8. Repository Structure

```text
Dead-Reckon/
├── docs/
│   └── GOAL.md              # Full technical blueprint and specification
├── index.html               # 3D interactive showcase landing page
├── game/                    # Unity LTS + URP Android client
│   ├── Assets/
│   ├── Packages/
│   └── ProjectSettings/
├── world-pipeline/          # Desktop tools to convert map data into region packages
│   ├── acquisition/         # Downloading and verifying raw map data
│   ├── processing/          # Cleaning roads, terrain, buildings, and oceans
│   ├── generation/          # Building 3D meshes and levels of detail
│   ├── packaging/           # Compressing, hashing, and signing packages
│   └── validation/          # Automated checks for gaps, broken roads, and licenses
├── package-schema/          # Shared file formats for manifests and save games
├── tools/                   # Setup, build, profiling, and release scripts
└── infrastructure/          # Optional static hosting and catalog files
```

---

## 9. Tools Needed for Development

To build both the Android game and the world data pipeline on a workstation (Linux or Windows):

* **Game Engine:** Unity Hub, Unity LTS Editor (with URP and Android Build Support), Android Studio (`adb`, SDK, NDK, OpenJDK).
* **Map & Data Processing:** Python 3, GDAL, PROJ, GEOS, `osmium-tool`, PostgreSQL + PostGIS, SQLite, Zstandard (`zstd`).
* **3D & Inspection:** Blender, QGIS, RenderDoc, Unity Profiler.

---

## 10. Build Plan (Step-by-Step)

We are **not** trying to generate the entire planet on day one. We prove the system on one real city first, then scale it to the whole Earth:

1. **M0 — Foundation:** Pin all tool versions, set up the repository, document data licenses, and write coordinate-conversion tests.
2. **M1 — Global Earth:** Build the 3D globe with coastlines, major landforms, and coarse ocean depth.
3. **M2 — Data Pipeline:** Process one small real-world city (roads, elevation, buildings, water) into a verified, signed package.
4. **M3 — First Playable City:** Drive a first-person vehicle continuously through that real city with working roads, terrain, buildings, and collision.
5. **M4 — Offline Streaming:** Load chunks smoothly from local storage, test pinning/deleting regions, and verify full gameplay in airplane mode.
6. **M5 — Save System:** Add manual slots, autosave, quick save/load, and crash recovery.
7. **M6 — Gameplay Polish:** Refine the cockpit, touch/controller controls, audio, vehicle physics, nearby traffic, day/night cycle, and weather.
8. **M7 — Global Expansion:** Scale the pipeline to countries, continents, and global ocean detail.
9. **M8 — Optimization:** Profile and tune on real low-end, midrange, and high-end Android phones.
10. **M9 — Release:** Publish the signed base APK, region catalog, and full data attributions.

---

## 11. Out of Scope for Version 1

To keep the first release focused and stable, these are intentionally left for later updates:
* Worldwide simulated pedestrians.
* Interiors for every building.
* Hand-crafted unique models for every building on Earth.
* Live real-world traffic or live weather feeds.
* Multiplayer.
* Full street-level photogrammetry everywhere.

---

## 12. Rules We Never Break

* The Android app never processes raw planet-sized map files.
* Installed gameplay never requires an internet connection.
* High-detail regions are always optional downloads, never forced into the base APK.
* Save files are never tied to temporary caches or deleted when a region is removed.
* Real Earth coordinates are always the source of truth—never Unity scene positions.
* Downloadable region packages never contain executable native code.
* Every performance decision is tested on real physical Android phones, not just emulators.

---

## License and Attribution

All map and elevation data used in Dead-Reckon retains its original open license and is credited both in-game and in `LICENSES.md`.