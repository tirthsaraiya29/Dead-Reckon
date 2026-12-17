# Earthbound --- Complete Technical Blueprint for an Offline, Photorealistic Earth-Scale Android Game

> **Document type:** End-to-end product, engineering, data, rendering,
> build, release, and operations blueprint\
> **Target:** Android phones across a wide range of hardware\
> **World:** Entire Earth, including oceans and islands\
> **Visual direction:** Photorealistic geographical reconstruction with
> procedural game assets\
> **Camera:** First-person only\
> **Connectivity:** Fully playable offline after required packages are
> installed\
> **Distribution:** Small base APK + optional/on-demand regional data,
> shader, and asset packages\
> **Persistence:** Multiple save slots, autosave, manual save, and quick
> save/load\
> **Business model:** Free; no subscription or paid geographical
> regions\
> **Engine recommendation:** Unity LTS + URP, with a data-processing
> pipeline outside the Android app

------------------------------------------------------------------------

## 0. Executive summary

Build the game as a **geospatial simulator and streaming open-world
game**, not as one giant Unity scene and not as a downloaded copy of
Google Maps or Google Earth.

The game has two related but separate products:

1.  **The Android client** --- renders and simulates the nearby world,
    manages the player, vehicles, interaction, saves, package
    installation, and offline operation.
2.  **The world-production pipeline** --- acquires appropriately
    licensed source data, validates it, converts it into compact
    geographic packages, generates meshes and textures, creates LODs,
    builds manifests, and publishes versioned packages.

The Android client must not need the production pipeline at runtime. It
consumes a stable, versioned package format.

### 0.1 Non-negotiable product requirements

-   Entire Earth has a navigable global representation.
-   Oceans, coastlines, islands, bathymetry, and major marine geography
    are represented with high accuracy within the limits of openly
    redistributable data.
-   Real roads, building footprints, terrain, water, and land cover are
    used where source data exists.
-   The visual environment is photorealistic in the active play area,
    but distant and sparsely mapped areas use cheaper representations.
-   First-person camera only. No third-person gameplay camera.
-   The player can move continuously between geographic regions.
-   No network is required for installed gameplay, navigation, saving,
    loading, or returning to a previously visited area.
-   Packages can be installed on demand, pinned, evicted, and downloaded
    or imported again later.
-   Evicting a cached package never deletes the player's save data or
    the global geographic index.
-   The base APK is small and contains the game, global low-detail data,
    package manager, renderer, and enough content to start.
-   The game targets the highest stable frame rate the device can
    sustain, not an unrealistic universal FPS promise.
-   The game remains usable on low-end phones through scalable quality
    tiers and graceful feature reduction.
-   The game is free, with no paid region unlocks, subscription, or
    mandatory account.
-   The game has multiple save slots, autosaves, manual saves, and a
    quick-save/quick-load feature.

### 0.2 Important reality checks

**"Maximum available FPS on every phone" is a device-dependent target,
not a fixed guarantee.** A low-end phone, a midrange phone, and a
flagship have different GPUs, thermal limits, memory budgets, display
refresh rates, and driver behavior. The engine must adapt to each device
and sustain the highest *stable* frame rate within its thermal and
battery envelope.

**"Photorealistic entire Earth" does not mean every square meter can
have photogrammetry-quality assets.** Global imagery, building
footprints, building heights, road surfaces, and street-level scans have
uneven coverage and different redistribution rights. The architecture
must show the best legally usable detail available, mark inferred
content internally, and never pretend missing data is measured truth.

**A complete offline world cannot be tiny.** The solution is a small
base APK plus a compact global dataset and separately stored regional
packages. "Complete offline" means all required packages can be
downloaded/imported once and then used offline; it does not mean every
high-resolution asset is shipped in the initial APK.

**Do not scrape Google Maps, Google Earth, Street View, or proprietary
game assets.** Use independently licensed datasets and retain provenance
and attribution for every source.

------------------------------------------------------------------------

# Part I --- Product definition and scope

## 1. Define the game before building it

### 1.1 Core gameplay loop

The initial game should be a first-person driving and exploration
experience:

1.  Launch into a global Earth view or resume the last saved location.
2.  Select a destination or continue from the current location.
3.  Load the required local world package if it is not already
    installed.
4.  Enter the first-person vehicle or on-foot mode, depending on the
    selected game design.
5.  Explore geographically accurate roads and environments.
6.  Interact with vehicles, objects, landmarks, and mission locations.
7.  Save manually, quick-save, or allow autosave.
8.  Leave the game safely and resume from the saved state.

The first-person camera requirement applies to gameplay. A map/globe
overview may still be used for selecting a destination, unless the
product decision explicitly forbids all non-first-person presentation.
Do not silently introduce a third-person gameplay camera.

### 1.2 Define the first playable release

The first release should prove the architecture before attempting global
high-detail coverage.

**Vertical slice:** - Global globe and world index. - One real city
region. - Real road network and building footprints. - Terrain and
water. - First-person vehicle cockpit and driving controls. - Nearby
chunk streaming. - Offline package installation and eviction. - Save
slot, autosave, quick-save, and quick-load. - Low/mid/high device
quality profiles. - A test that disables networking and completes the
full play loop.

The vertical slice is not a disposable demo. It must use the same
package schema, coordinate system, streaming manager, save system, and
renderer intended for the full game.

### 1.3 Explicitly out of scope for the first release

Do not attempt all of these before the vertical slice is stable: - Fully
simulated pedestrians across the planet. - Every building interior. -
Photorealistic interiors of every vehicle. - Unique handcrafted assets
for every building. - Real-time global weather. - Real-time traffic
sourced from live services. - Full ocean fluid simulation. -
Multiplayer. - User-generated global asset uploads. - Full street-level
photogrammetry everywhere.

These can be added later without changing the geographic foundation.

------------------------------------------------------------------------

# Part II --- System architecture

## 2. High-level architecture

``` mermaid
flowchart TB
    subgraph Sources["Licensed source data"]
      OSM["OpenStreetMap extracts"]
      DEM["Copernicus / other DEM"]
      BATHY["Licensed bathymetry"]
      LAND["Land cover and coastlines"]
      IMAGERY["Redistributable imagery, if licensed"]
      BUILD["Building height / footprint sources"]
    end

    subgraph Pipeline["Offline world-production pipeline"]
      ACQ["Acquisition and provenance"]
      VALID["Validation and license gate"]
      NORMAL["Coordinate normalization"]
      INDEX["Spatial partitioning and indexes"]
      GEN["Terrain, road, building and ocean generation"]
      LOD["LOD, simplification and compression"]
      PACK["Package builder and manifest signer"]
    end

    subgraph Distribution["Optional distribution infrastructure"]
      CATALOG["Versioned package catalog"]
      CDN["Static package hosting / mirrors"]
    end

    subgraph Device["Android device"]
      APK["Base APK"]
      MAN["Package manager"]
      STORE["Local package store"]
      CACHE["RAM / GPU / disk caches"]
      WORLD["World streaming and renderer"]
      SIM["Gameplay and physics"]
      SAVE["Save slots / autosave / quick save"]
    end

    OSM --> ACQ
    DEM --> ACQ
    BATHY --> ACQ
    LAND --> ACQ
    IMAGERY --> ACQ
    BUILD --> ACQ
    ACQ --> VALID --> NORMAL --> INDEX --> GEN --> LOD --> PACK
    PACK --> CATALOG
    CATALOG --> CDN
    APK --> MAN
    CDN --> MAN
    MAN --> STORE
    STORE --> CACHE
    CACHE --> WORLD
    WORLD --> SIM
    SIM --> SAVE
    SAVE --> SIM
```

### 2.1 Runtime modules

Create explicit modules with narrow responsibilities.

  -------------------------------------------------------------------------
  Module                    Responsibility          Must not own
  ------------------------- ----------------------- -----------------------
  `AppBootstrap`            Startup, dependency     World generation
                            composition, recovery   

  `DeviceProfiler`          Hardware/thermal        Permanent save data
                            capability profile      

  `WorldCatalog`            Installed and available Rendering
                            package metadata        

  `PackageManager`          Download/import,        Gameplay state
                            verify, install, pin,   
                            evict                   

  `GeoCoordinateService`    WGS84, ECEF, local ENU  Camera control
                            conversion              

  `SpatialIndex`            Locate cells, tiles,    Physics
                            features                

  `WorldStreamer`           Predict, schedule, load Package downloads
                            and unload chunks       

  `TerrainRenderer`         Terrain meshes and      Road routing
                            materials               

  `OceanRenderer`           Bathymetry, water       Vehicle physics
                            surface, coastline      

  `RoadWorldBuilder`        Road meshes, markings,  Save slots
                            junctions               

  `BuildingRenderer`        Building LODs and       Source-data licensing
                            instances               

  `VegetationRenderer`      Biome-aware foliage     Geographic truth

  `FirstPersonController`   Camera, movement, input Package lifecycle

  `VehicleController`       Vehicle dynamics and    World catalog
                            cockpit                 

  `TrafficSimulation`       Nearby traffic agents   Global simulation

  `SaveService`             Versioned save          Package downloads
                            snapshots               

  `QualityController`       Dynamic resolution and  Game progression
                            quality                 

  `TelemetryLocal`          Local performance       Personal data upload
                            diagnostics             
  -------------------------------------------------------------------------

### 2.2 Threading model

Use a controlled job system. Avoid creating arbitrary threads per chunk.

-   **Main thread:** Unity scene object creation, most Unity API calls,
    gameplay state transitions.
-   **Worker jobs:** file reads, decompression, decoding, geometry
    preparation, spatial queries, package hashing.
-   **Unity Jobs/Burst:** suitable CPU-heavy data transforms and
    procedural calculations over native containers.
-   **GPU:** rendering, texture sampling, compute work only where
    supported and beneficial.
-   **Download workers:** limited concurrency; must be cancellable and
    resumable.
-   **Save worker:** serializes immutable snapshots off the main thread
    where possible, then commits atomically.

All asynchronous operations need cancellation tokens or equivalent
lifecycle cancellation. A chunk load that finishes after the player has
moved away must not be attached to the scene.

------------------------------------------------------------------------

# Part III --- Geospatial foundations

## 3. Coordinate systems and precision

This is foundational. Do not use latitude/longitude values directly as
Unity world coordinates.

### 3.1 Canonical coordinate systems

Use: - **WGS84 geodetic coordinates** for source data and persistent
geographic locations. - **ECEF (Earth-Centered, Earth-Fixed)** for
global spatial calculations. - **Local ENU (East-North-Up)** coordinates
for nearby rendering and gameplay. - **A local floating origin** for
Unity physics and transforms.

Store persistent positions as latitude, longitude, and height plus a
coordinate-reference identifier. Never store long-lived player positions
only as Unity `Vector3` coordinates.

### 3.2 Floating origin

Unity's ordinary floating-point transform precision degrades at large
distances from the origin.

Implement: 1. Keep the player near local origin. 2. Maintain a
high-precision global anchor. 3. When the player crosses a threshold,
shift active scene roots by the inverse offset. 4. Update physics bodies
consistently. 5. Preserve global coordinates independently. 6. Do not
shift while a physics step is in progress. 7. Test vehicles, joints,
particles, audio sources, navigation agents, and save snapshots during
origin shifts.

Use double precision in the geospatial layer. Convert to floats only for
nearby rendering and physics.

### 3.3 Coordinate conversion tests

Create tests for: - Equator and prime meridian. - Both poles. -
International Date Line. - High latitudes. - Antimeridian-crossing
roads. - Negative elevations. - High elevations. - Long-distance route
segments. - Round-trip WGS84 → ECEF → ENU → WGS84.

Set explicit error tolerances and test them in CI.

## 4. Spatial subdivision

Use different structures for different jobs rather than forcing one
indexing scheme to solve everything.

Recommended combination: - **S2 cells or H3 cells:** global geographic
lookup, region identity, and coarse package catalog. - **Quadtree:**
terrain and raster LOD subdivision. - **Vector tiles (MVT):** roads,
building footprints, boundaries, and points of interest. - **Custom
local chunk grid:** active gameplay meshes and physics. - **R-tree /
packed spatial index:** feature intersection and nearest-feature
queries. - **Road graph:** routing and traffic.

A cell identifier must be stable across builds. Include a schema version
and dataset version in package metadata.

### 4.1 Chunk sizing

Do not select one fixed chunk size for all Earth regions.

Start by testing local chunks in the approximate range of 250--1,000
metres across in dense urban areas, and larger chunks in sparse areas.
The final size should be based on: - Feature density. - Mesh count. -
Streaming latency. - Memory. - Road continuity. - Terrain seam
behavior. - Visibility distance. - Device class.

A chunk should be small enough to load quickly and large enough not to
create excessive draw calls and metadata overhead.

### 4.2 Neighbor dependencies

Each chunk manifest should list: - Its own cell ID. - Neighbor cells. -
Terrain edge samples. - Road connections crossing boundaries. - Shared
building/feature identifiers. - LOD parent and child relationships. -
Required common assets. - Package dependencies.

This avoids visible gaps and disconnected roads at chunk boundaries.

------------------------------------------------------------------------

# Part IV --- Data sources, acquisition, and licensing

## 5. Data-source strategy

Use public and redistributable datasets. Verify current terms before
every release; licenses can differ by product, region, resolution, and
derived format.

### 5.1 Primary sources

  -----------------------------------------------------------------------
  Dataset/source          Use                     Notes
  ----------------------- ----------------------- -----------------------
  OpenStreetMap           Roads, paths, building  ODbL; attribution and
                          footprints, waterways,  share-alike analysis
                          POIs                    required

  Copernicus DEM GLO-30 / Global land elevation   Verify exact product
  GLO-90                                          terms and attribution

  Natural Earth           Global boundaries,      Useful low-detail
                          coastlines,             global fallback
                          cartographic features   

  GEBCO                   Global bathymetry       Verify product-specific
                                                  terms, resolution, and
                                                  redistribution
                                                  conditions

  NOAA bathymetry         Marine depth and        Product-specific
  products                coastal data            license and coverage

  Open land-cover         Biomes, forests, land   Check resolution and
  datasets                cover                   redistribution

  Open building datasets  Building heights and    Coverage varies
                          attributes              significantly

  National mapping        Higher-quality regional Each source needs a
  agencies                data                    license record

  Public-domain or        Surface appearance      Never assume satellite
  permissively licensed                           imagery is reusable
  imagery                                         
  -----------------------------------------------------------------------

### 5.2 Street-level and photogrammetry data

Photorealistic street-level appearance is the hardest part.

Use a tiered policy: - Real building footprints and heights where
licensed. - Real terrain elevation. - Legally redistributable
aerial/satellite imagery where available. - Procedural facade and roof
materials where imagery is unavailable. - Hand-authored landmarks only
where necessary. - Optional regional photogrammetry packages only if the
source license permits redistribution and offline use.

Do not download Google Street View frames or extract Google Earth 3D
meshes. Do not scrape tile servers or bypass usage controls.

### 5.3 License/provenance registry

Every source asset must have provenance metadata.

Example:

``` json
{
  "source_id": "example-dataset-2026",
  "provider": "Dataset provider",
  "dataset_name": "Regional elevation",
  "version": "2026-01",
  "retrieved_at": "2026-01-01T00:00:00Z",
  "license_id": "license-reference",
  "license_url": "https://example.org/license",
  "attribution_text": "Required attribution text",
  "redistribution_allowed": true,
  "offline_use_allowed": true,
  "derivative_database_notes": "Review before distribution",
  "coverage": "defined by source metadata",
  "sha256": "..."
}
```

The example is a schema illustration, not an actual license grant.
Replace every placeholder with verified source information.

### 5.4 License gate

A package cannot be published unless: - Every input source is
identified. - Its license is recorded. - Redistribution is permitted. -
Offline use is permitted. - Attribution is generated. - Derivative
database obligations are reviewed. - Conflicting license requirements
are resolved. - The package can be traced back to source versions.

For OpenStreetMap-derived data, provide clear attribution in-game and in
documentation. Review ODbL obligations with qualified legal advice
before commercial distribution or combining data sources in ways that
could create a derivative database.

## 6. Acquisition workflow

Run acquisition on a workstation or dedicated storage machine, not on
Android.

Suggested steps: 1. Download official planet or regional extracts. 2.
Download DEM tiles and bathymetry. 3. Download land-cover and
building-height datasets. 4. Verify official checksums or signatures
where provided. 5. Record source version and retrieval timestamp. 6.
Store immutable raw inputs. 7. Run license checks. 8. Process only after
inputs pass validation. 9. Preserve processing logs and configuration.
10. Keep source data separate from generated output.

Do not repeatedly download the planet for every build. Maintain a local
source cache and update only when the upstream dataset changes.

------------------------------------------------------------------------

# Part V --- World data processing pipeline

## 7. Processing stack to install

### 7.1 Recommended development tools

Install current stable versions from official distribution channels and
pin exact versions in the project toolchain file.

**Core geospatial** - GDAL / `ogr2ogr` / `gdalwarp` / `gdal_translate` -
PROJ - GEOS - osmium-tool - PostgreSQL + PostGIS - SQLite - Python 3 -
`pyogrio`, `shapely`, `pyproj`, `rasterio` where needed

**Vector tiles and packaging** - Tippecanoe or another maintained MVT
generator - PMTiles tooling if using PMTiles archives - Protobuf
tooling - Zstandard - SQLite utilities

**3D and asset generation** - Blender - Unity Editor LTS - Unity Hub -
Android Build Support for the selected Unity version - Android SDK and
NDK versions supported by that Unity release - OpenJDK version supported
by Unity - Git and Git LFS only for appropriate large binary assets - A
CI runner with sufficient disk and RAM

**Quality and inspection** - QGIS - Blender - Android Studio / Android
SDK tools - RenderDoc where supported by the target device and graphics
API - Unity Profiler - Android GPU Inspector where supported - `adb` -
`sqlite3` - `zstd` - `sha256sum`

Avoid installing every tool globally without version control. Use
reproducible environments such as pinned containers for the data
pipeline if desired, but the Android game itself does not need Docker.

### 7.2 Data pipeline stages

``` mermaid
flowchart TD
  A["Raw immutable source files"] --> B["Checksum and provenance validation"]
  B --> C["CRS normalization"]
  C --> D["Geometry cleaning"]
  D --> E["Topology repair"]
  E --> F["Spatial partitioning"]
  F --> G["Terrain and bathymetry"]
  F --> H["Road graph"]
  F --> I["Building features"]
  F --> J["Water and land cover"]
  G --> K["LOD and mesh generation"]
  H --> K
  I --> K
  J --> K
  K --> L["Compression and quantization"]
  L --> M["Chunk validation"]
  M --> N["Package assembly"]
  N --> O["Manifest, hashes, signatures"]
  O --> P["Release catalog"]
```

### 7.3 OSM processing

Use regional extracts for development and incremental updates. Use a
planet-scale source only when the processing infrastructure is ready.

Processing tasks: - Filter relevant tags. - Preserve source object IDs
and version metadata. - Normalize geometries. - Repair invalid
polygons. - Split geometries at chunk boundaries while retaining shared
identity. - Build road graph nodes and edges. - Preserve directionality
and restrictions where available. - Extract road classifications and
surface attributes. - Extract building footprints, levels, heights, roof
tags, and building types. - Extract water, parks, forests, paths, and
points of interest. - Preserve attribution and source provenance.

Do not treat missing tags as known values. Use explicit unknown/default
states.

### 7.4 Road graph generation

Represent a road network as a graph: - Nodes: junctions, endpoints,
transitions. - Edges: directed road segments. - Attributes: road class,
direction, lane count, surface, width, speed limit, access restrictions,
bridge/tunnel flags, source IDs. - Turn restrictions: explicit graph
constraints. - Elevation: sampled from terrain or road-specific
elevation data.

Road geometry and road routing are separate products. A visually
rendered road must not automatically be assumed drivable.

Validate: - Disconnected endpoints. - Duplicate edges. - Invalid one-way
direction. - Impossible turns. - Bridge/underpass crossings. - Roads
crossing water without bridge/ferry metadata. - Chunk-boundary
continuity.

### 7.5 Building generation inputs

Preserve: - Footprint polygon. - Building identifier. - Height and
confidence. - Number of levels. - Building type/use. - Roof
type/material where known. - Source and license metadata.

When height is missing: - Infer from nearby building context and
land-use class. - Use a region-specific distribution. - Seed procedural
variation deterministically. - Mark the result as inferred in
metadata. - Avoid presenting inferred heights as measured facts.

### 7.6 Terrain processing

-   Normalize all elevation sources to a documented vertical datum.
-   Handle voids and no-data pixels.
-   Reproject carefully.
-   Create parent and child terrain tiles.
-   Generate normals and slope masks.
-   Preserve enough edge samples for seamless neighboring tiles.
-   Quantize heights using a documented scale and offset.
-   Validate maximum quantization error.
-   Use higher detail near roads and player areas where sources allow
    it.

### 7.7 Ocean and bathymetry strategy

Oceans cover most of Earth, so ocean storage must be designed carefully.

Use multiple representations:

**Global ocean** - Low-resolution bathymetry. - Coastline and island
boundaries. - Major ocean basins, trenches, ridges, and shelves. -
Compact global mesh or height field.

**Regional ocean** - Higher-resolution bathymetry near coasts and
islands. - More detail around ports, reefs, channels, and navigable
waters if gameplay needs it. - Tile-based depth data.

**Local ocean** - High-detail coastline geometry. - Near-shore depth and
underwater terrain. - Local water material and wave simulation.

Do not store a full photorealistic texture for every ocean tile. Most
open ocean can use a procedural water material driven by depth, wind,
sun, and weather. Store bathymetry as compact quantized elevation/depth
tiles.

For a driving-focused game, ocean rendering can be visually convincing
without simulating every water molecule. Use shader-based waves and
limited near-shore effects. If boats become gameplay-critical, add a
separate marine physics model.

### 7.8 Compression

Use different compression for different content: - Vector data: geometry
simplification, delta encoding, quantization, dictionary compression. -
Heightmaps: quantized integer samples plus Zstandard. - Meshes:
quantized positions, packed normals/tangents, index compression. -
Textures: ASTC on supported devices, ETC2 fallback; retain source assets
in the build pipeline. - Audio: appropriate compressed formats. -
Package archives: Zstandard for CPU-decompressed data. - Manifest:
compact JSON during development, binary format for release if profiling
warrants it.

Do not compress everything with one algorithm. GPU texture compression
and CPU archive compression solve different problems.

------------------------------------------------------------------------

# Part VI --- World package format and package manager

## 8. Package layout

Use a stable, versioned package format. One package should represent a
region or group of spatial cells.

Example:

``` text
world_package/
├── manifest.json
├── attribution.txt
├── provenance.json
├── hashes.bin
├── terrain/
│   ├── lod0/
│   ├── lod1/
│   └── lod2/
├── ocean/
├── roads/
├── buildings/
├── landcover/
├── points_of_interest/
├── navigation/
├── textures/
├── meshes/
└── dependencies/
```

The actual release package can be a single archive or a small set of
archives with an index. Avoid millions of tiny files.

### 8.1 Manifest schema

``` json
{
  "schema_version": 1,
  "package_id": "region.example.cellgroup",
  "package_version": "1.0.0",
  "world_dataset_version": "2026.12",
  "coverage": {
    "cell_ids": ["stable-cell-id-1"],
    "bbox_wgs84": [72.7, 18.8, 73.1, 19.3]
  },
  "lod_levels": [0, 1, 2, 3],
  "dependencies": ["common.assets.v1"],
  "estimated_installed_bytes": 0,
  "archive_bytes": 0,
  "files": [
    {
      "path": "terrain/lod0/tile.bin",
      "size": 0,
      "sha256": "..."
    }
  ],
  "sources": ["source-id-1"],
  "attribution_file": "attribution.txt",
  "created_at": "2026-12-17T00:00:00Z",
  "signature": {
    "algorithm": "Ed25519",
    "key_id": "release-key-1",
    "value": "..."
  }
}
```

This is illustrative. Define strict schemas and validate them before
accepting packages.

### 8.2 Package lifecycle

States: - `NotInstalled` - `Queued` - `Downloading` - `Paused` -
`Verifying` - `Installing` - `Installed` - `Pinned` - `Evicting` -
`Corrupt` - `UpdateAvailable`

All transitions must be explicit and recoverable after app termination.

### 8.3 Package installation

1.  Download to a temporary file.
2.  Support HTTP range/resume when the host supports it.
3.  Verify expected archive size.
4.  Verify package signature.
5.  Verify file hashes.
6.  Validate manifest schema and dependencies.
7.  Extract into a staging directory.
8.  Check free storage.
9.  Atomically move staging directory into installed storage.
10. Update local catalog in a database transaction.
11. Keep previous valid version until the new version is fully
    committed.
12. Clean temporary files.

For user-imported packages, apply the same validation. Treat all
imported files as untrusted.

### 8.4 Eviction and re-download

Implement a local storage policy: - Always preserve the global base
index. - Never evict packages currently in use. - Never evict pinned
packages. - Never evict package dependencies required by a pinned
package. - Prefer least-recently-used unpinned packages. - Preserve
package catalog metadata after eviction. - Keep saves independent of
installed visual assets. - Show the player which package will be removed
and how large it is. - Allow re-download or re-import later. - Never
silently delete user saves.

The package manager should support: - Auto-download over Wi-Fi only, as
an option. - User-controlled mobile data downloads. - Pause/resume. -
Download queue priority. - Storage target selection where Android
permits it. - Free-space checks. - "Keep this region offline" pinning. -
"Remove cached region" action. - "Reinstall region" action. - "Download
route corridor" action.

### 8.5 Storage budget

Do not publish an invented universal package size. Measure it from
generated data.

Maintain three measurements: - Compressed download size. - Installed
disk size. - Peak temporary space required during installation.

The UI must show all three where possible. Installation can temporarily
require space for both the old and new package plus the staging archive.

------------------------------------------------------------------------

# Part VII --- Runtime streaming

## 9. Predictive streaming

The player should not see loading screens during ordinary movement.

The streaming system predicts what will be needed using: - Current
geographic position. - Velocity and heading. - Road graph route, if
known. - Camera direction. - Visibility range. - Terrain LOD. - Device
memory and storage state.

### 9.1 Streaming rings

Use concentric priority zones:

  Zone        Purpose                                     Priority
  ----------- ------------------------------------------- ------------------
  Immediate   Player, road, collision, nearby buildings   Critical
  Near        Next driving area and visible structures    High
  Mid         Horizon, distant terrain, route corridor    Medium
  Far         Low-detail terrain and major landmarks      Low
  Global      Globe, boundaries, coarse bathymetry        Always available

The exact radius is device- and speed-dependent.

At high vehicle speed, prioritize the road corridor ahead rather than
loading a perfect circle around the player.

### 9.2 Chunk loading pipeline

``` mermaid
sequenceDiagram
    participant P as Player
    participant S as Streamer
    participant I as Spatial Index
    participant D as Disk Store
    participant W as Worker Jobs
    participant R as Renderer

    P->>S: Position, velocity, heading
    S->>I: Query required cells
    I-->>S: Prioritized chunk IDs
    S->>D: Read package data
    D-->>W: Compressed payload
    W->>W: Decompress and decode
    W->>W: Prepare mesh data
    W-->>R: Ready-to-attach data
    R->>R: Create/update scene objects
    R-->>S: Loaded state
    S->>S: Evict distant unpinned runtime data
```

### 9.3 Avoid runtime mesh spikes

-   Decode data off the main thread where safe.
-   Batch mesh creation.
-   Reuse buffers.
-   Pool objects.
-   Avoid per-feature GameObjects for every building.
-   Use GPU instancing and indirect rendering where supported.
-   Use combined meshes for static geometry where appropriate.
-   Use separate collision meshes with lower complexity.
-   Stagger activation over frames.
-   Keep a fallback LOD visible while the next LOD loads.
-   Never create thousands of colliders in one frame.

### 9.4 Stream from local storage first

The runtime order must be: 1. Check in-memory cache. 2. Check local
installed package. 3. If absent, display the best available lower-detail
representation. 4. If online and the user has enabled downloads, queue
the package. 5. If offline, continue using fallback geography and
explain that higher detail is not installed.

Never block the player because a high-detail package is absent.

------------------------------------------------------------------------

# Part VIII --- Photorealistic rendering on Android

## 10. Rendering strategy

Use Unity LTS with URP. Do not start with HDRP; it is not the right
baseline for broad Android compatibility.

Photorealism comes from a combination of: - Accurate geometry. - PBR
materials. - Good lighting. - Correct scale. - Terrain and vegetation
variation. - Road surface detail. - Atmospheric perspective. - Good LOD
transitions. - Carefully authored assets.

A high-resolution texture cannot compensate for incorrect geometry or
lighting.

### 10.1 Render pipeline

-   URP Forward or Forward+ after device testing.
-   Vulkan where stable and supported.
-   OpenGL ES fallback where required by the chosen Unity version and
    target devices.
-   Linear color space.
-   Physically based materials.
-   Baked lighting for static structures where practical.
-   Probe-based lighting and limited dynamic lights.
-   Reflection probes near important environments.
-   Distance fog and atmospheric scattering approximations.
-   Per-device render scale.
-   Dynamic resolution on supported hardware.

Validate each graphics API on real phones. Do not assume Vulkan is
always faster or more stable.

### 10.2 LOD policy

Every major asset type needs multiple levels: - Terrain: quadtree LOD. -
Buildings: full geometry → simplified shell → block mass → no individual
geometry. - Roads: detailed mesh → simplified surface → vector line →
absent outside relevant visibility. - Vegetation: full mesh →
impostor/billboard → density field → absent. - Vehicles: full model →
simplified model → distant impostor. - Props: full model →
merged/instanced representation → absent.

Use screen-space error and distance as primary LOD inputs, not a single
hard-coded distance.

### 10.3 Occlusion and culling

-   Frustum culling.
-   Distance culling.
-   Occlusion culling for dense urban scenes where the cost is
    justified.
-   HLOD for building clusters.
-   GPU instancing for repeated assets.
-   Baked occlusion data only for stable handcrafted regions.
-   Avoid expensive per-object CPU visibility checks at massive scale.

### 10.4 Materials

Use a compact material library: - Asphalt, concrete, dirt, gravel,
grass, sand, rock, water, glass, brick, plaster, metal, roof materials,
foliage. - Material variation via packed masks and shader parameters. -
Regional texture variation from land cover and climate. - Decals for
road wear, markings, dirt, puddles and signs. - Texture atlases where
appropriate.

Avoid a unique 4K texture per building. That would destroy storage and
memory budgets.

### 10.5 First-person camera

First-person-only design requires: - Cockpit/vehicle interior model. -
First-person head/camera positioning. - Stable camera motion. - Motion
sickness settings. - Field-of-view setting. - Head bob only if optional
and restrained. - Camera collision handling. - Rain and dirt effects on
windshield. - Mirror rendering with adaptive resolution/update
frequency. - Instrument cluster and readable UI. - Interior lighting and
reflections. - Optional on-foot first-person mode if exploration on foot
is part of the game.

Do not render mirrors at full resolution every frame on low-end phones.
Update them less frequently and at a reduced resolution.

### 10.6 Photorealism fallback

Where real imagery or measured building heights are unavailable: - Use
region-aware procedural architecture. - Use physically plausible
materials. - Use terrain and vegetation derived from data. - Use
deterministic procedural seeds. - Label confidence and source in
internal debug tools. - Avoid falsely claiming exact facade-level
accuracy.

------------------------------------------------------------------------

# Part IX --- Performance and device adaptation

## 11. Performance philosophy

The target is **maximum sustainable FPS on each device**, not the same
FPS on every device.

The game must adapt continuously to: - Display refresh rate. - GPU
capability. - CPU capability. - Memory. - Thermal state. - Battery/power
mode. - Graphics API support. - Current scene complexity.

### 11.1 Device capability profiling

At startup, collect non-sensitive technical properties: - Android API
level. - CPU core count and available performance information. - GPU
vendor/model where available. - Graphics API support. - RAM class and
memory availability. - Display refresh-rate modes. - Supported texture
compression formats. - Device thermal status where Android APIs expose
it. - Current battery/power saver state where appropriate.

Do not rely on a phone model name alone. Maintain a capability profile
and benchmark the actual device.

### 11.2 Quality tiers

Use capability-based tiers rather than arbitrary brand lists.

  --------------------------------------------------------------------------------
  Setting           Low            Balanced       High           Ultra
  ----------------- -------------- -------------- -------------- -----------------
  Render scale      Adaptive low   Adaptive       High           Native/adaptive

  Shadows           Short range,   Medium         High           High with longer
                    low res                                      range

  Foliage           Sparse         Medium         Dense          Dense

  Traffic           Very low       Low/medium     Medium         Higher

  Building LOD      Aggressive     Balanced       Detailed       Detailed

  Reflections       Minimal        Reduced        Selective      Selective high

  Mirrors           Very low       Reduced        Medium         Higher
                    update rate                                  

  Post-processing   Minimal        Selected       Selected       Full supported
                                                                 subset

  Draw distance     Short          Medium         Long           Long

  Physics agents    Limited        Moderate       Higher         Higher
  --------------------------------------------------------------------------------

The quality controller must be able to lower individual settings without
restarting the game.

### 11.3 Dynamic resolution and frame pacing

-   Detect supported display refresh modes.
-   Request a suitable refresh mode using supported Android APIs.
-   Use Unity's frame pacing support.
-   Use dynamic resolution where the graphics path supports it.
-   Avoid forcing a frame cap higher than the display or device can
    sustain.
-   Provide an optional battery-saving cap.
-   Prefer stable frame pacing over unstable peaks.
-   Avoid oscillating quality settings.

A device with a 120 Hz display may not sustain 120 FPS in a complex
city. The game should choose a stable target such as 60 or 90 rather
than repeatedly fluctuating.

### 11.4 Adaptive quality controller

Use a slow, stable controller: 1. Measure GPU and CPU frame times over a
rolling window. 2. Track thermal state. 3. Detect sustained budget
violations. 4. Lower the most expensive quality setting first. 5. Wait
before making another adjustment. 6. Raise quality only after sustained
headroom. 7. Avoid changing several settings every frame.

Do not use a single instantaneous frame-time sample to change quality.

### 11.5 Frame budget

  Target frame rate     Total frame budget
  ------------------- --------------------
  30 FPS                          33.33 ms
  45 FPS                          22.22 ms
  60 FPS                          16.67 ms
  90 FPS                          11.11 ms
  120 FPS                          8.33 ms

CPU and GPU work overlap, so profile both separately. The slower
pipeline stage determines the practical frame rate.

### 11.6 CPU optimization

-   Burst-compile suitable data processing.
-   Use Jobs for independent work.
-   Avoid LINQ and allocations in hot loops.
-   Avoid per-frame string formatting.
-   Pool transient objects.
-   Reduce Transform hierarchy overhead.
-   Batch static geometry.
-   Keep physics to nearby active entities.
-   Use simplified distant simulation.
-   Avoid running global traffic AI.
-   Use fixed-step physics with carefully selected settings.
-   Profile garbage collection and allocation spikes.

### 11.7 GPU optimization

-   Minimize overdraw.
-   Use texture compression.
-   Use instancing.
-   Use HLOD.
-   Limit transparent materials.
-   Reduce dynamic shadow casters.
-   Use lower-resolution reflection targets.
-   Avoid expensive full-screen effects.
-   Reduce shader variants.
-   Use GPU profiling on real devices.
-   Avoid unnecessary compute dependencies on unsupported GPUs.

### 11.8 Memory management

Use separate budgets for: - Managed heap. - Native allocations. -
Texture memory. - Mesh buffers. - Physics. - Audio. - Package
decompression. - Save serialization.

Implement memory-pressure responses: - Reduce cache size. - Evict
distant unpinned runtime chunks. - Lower texture mip residency. - Reduce
traffic and foliage. - Pause nonessential prefetch. - Avoid loading a
second large region during a save operation.

Never evict the only usable local copy of a package as a response to RAM
pressure. RAM cache eviction and disk package eviction are separate
operations.

### 11.9 Thermal management

-   Monitor Android thermal status where available.
-   Reduce GPU-heavy effects before the device reaches severe thermal
    state.
-   Reduce traffic simulation and mirror update frequency.
-   Reduce render scale gradually.
-   Avoid continuous background processing while paused.
-   Stop unnecessary package decompression when the app is backgrounded.
-   Persist save data before the OS terminates the process.

### 11.10 Battery optimization

-   Pause rendering when the game is backgrounded.
-   Reduce update rates for distant simulation.
-   Use event-driven package scans.
-   Avoid busy polling.
-   Limit network downloads to user-configured conditions.
-   Avoid continuous high-frequency GPS usage unless a specific feature
    needs it.
-   Provide a battery-saving mode.

------------------------------------------------------------------------

# Part X --- Ocean and global environment rendering

## 12. Earth-wide ocean system

Oceans need high geographical accuracy but minimal storage.

### 12.1 Separate the data from the visual water

Store: - Coastline geometry. - Island polygons. - Bathymetry. - Major
underwater features. - Sea-floor LOD hierarchy. - Marine region
metadata.

Generate water appearance procedurally.

### 12.2 Global ocean representation

At global scale: - Use a compact sphere/ellipsoid water surface. - Use
low-resolution bathymetry. - Render major coastlines and islands. - Use
broad ocean color variation. - Use atmospheric and sun-angle effects.

At regional scale: - Load bathymetry tiles. - Improve coastline shape. -
Render shelves, bays and channels. - Add regional water color and wave
variation.

At local scale: - Load detailed shoreline. - Add foam near suitable
coastlines. - Add shallow-water color based on depth. - Add local waves
and wakes. - Add underwater geometry only where needed.

### 12.3 Storage optimization

-   Quantize depth values.
-   Use quadtree tiles.
-   Use parent tiles as fallback.
-   Compress bathymetry with Zstandard.
-   Do not store redundant water textures.
-   Share common ocean shaders and materials.
-   Generate waves procedurally.
-   Keep high-resolution coastal tiles optional.

### 12.4 Accuracy limits

Bathymetry sources have different resolutions and confidence. Do not
interpolate a coarse global dataset and label the result as
high-resolution truth. Store source resolution and confidence metadata.

------------------------------------------------------------------------

# Part XI --- Gameplay systems

## 13. First-person player and vehicle

### 13.1 Vehicle architecture

Separate: - Vehicle physics. - Drivetrain. - Tire model. - Suspension. -
Steering. - Braking. - Damage. - Cockpit instruments. - Audio. -
Input. - Vehicle save state.

Start with one well-tuned vehicle. Add more only after the physics and
mobile performance are stable.

### 13.2 Mobile controls

Support: - Steering wheel UI. - Tilt steering as an option. - Left/right
buttons. - Accelerator and brake. - Handbrake. - Gear selection. -
Camera look. - Touch look sensitivity. - Optional controller support.

Make the control layout customizable and provide left-handed layouts.

### 13.3 Traffic

Use a hybrid simulation: - Nearby vehicles: full behavior and
collision. - Mid-distance vehicles: simplified lane following. - Far
traffic: low-cost density and motion representation. - Outside active
regions: no individual vehicle simulation.

Traffic must use the road graph and legal directionality. It should not
be simulated globally.

### 13.4 Pedestrians

If included: - Full navigation only near the player. - Simplified
animation and collision. - Spawn based on land use and time of day. -
Avoid placing pedestrians on roads, water, restricted areas, or building
interiors. - Use deterministic population rules where appropriate.

### 13.5 Missions and progression

Keep missions data-driven: - Mission ID. - Start and destination
coordinates. - Required package dependencies. - Objective state. -
Rewards. - Completion state. - Version. - Optional route constraints.

Mission state belongs in the save system, not in the world package.

------------------------------------------------------------------------

# Part XII --- Save games, autosave, and quick save

## 14. Persistence architecture

Save data must survive: - App force-stop. - OS process termination. -
Device restart. - Package eviction. - World package update. - Offline
operation.

Use a versioned save format and atomic writes.

### 14.1 Save categories

**Manual save** - Player chooses a save slot. - Save is named and
timestamped. - Existing saves are not silently overwritten.

**Autosave** - Trigger at safe checkpoints. - Trigger after mission
completion. - Trigger after significant progression. - Trigger before a
risky transition. - Use a configurable interval as a fallback, not the
only trigger.

**Quick save** - One-tap save to a dedicated quick-save slot. - Replace
the previous quick save atomically. - Show a short success/failure
indicator.

**Quick load** - Restore the last valid quick-save snapshot. - Warn
about unsaved progress after the quick-save point. - Never load a
partial or corrupt file.

### 14.2 Save schema

``` json
{
  "schema_version": 1,
  "game_version": "0.1.0",
  "save_id": "slot-01",
  "created_at": "2026-12-17T00:00:00Z",
  "updated_at": "2026-12-17T00:00:00Z",
  "world_dataset_version": "2026.12",
  "player": {
    "latitude": 19.076,
    "longitude": 72.8777,
    "altitude_m": 0.0,
    "heading_deg": 0.0,
    "vehicle_id": "starter-car",
    "vehicle_state_ref": "vehicle-state-01"
  },
  "progression": {},
  "missions": {},
  "inventory": {},
  "settings": {},
  "installed_package_refs": [],
  "visited_location_refs": [],
  "play_time_seconds": 0
}
```

This is a conceptual schema. Use a compact binary or structured
serialization format in production if profiling justifies it. Keep
migrations explicit.

### 14.3 Atomic save procedure

1.  Capture a consistent gameplay snapshot.
2.  Serialize to a temporary file.
3.  Flush data.
4.  Compute checksum.
5.  Write metadata.
6.  Flush again.
7.  Atomically rename into place where filesystem semantics allow.
8.  Retain the previous valid save until commit succeeds.
9.  Update the save catalog.
10. Verify on next load.

Use a journal or SQLite transaction for the save catalog. Do not
overwrite the only valid save before the new one has been verified.

### 14.4 Save package dependencies

A save should store geographic coordinates and stable object IDs, not
depend on a particular loaded Unity scene.

If the save references a region whose high-detail package has been
evicted: - Load the global fallback. - Ask the package manager to
reinstall/download the required package if the player wants high
detail. - Allow the player to continue in lower detail where possible. -
Never treat package eviction as save corruption.

### 14.5 Save migration

For each save schema version: - Define migration code. - Test migration
from every supported prior version. - Keep a backup before migration. -
Reject unknown future versions safely. - Do not silently discard fields.

### 14.6 Crash recovery

On startup: - Inspect temporary saves. - Verify checksums. - Restore the
last committed save. - Preserve recoverable snapshots. - Report
corruption clearly. - Never delete all save slots automatically.

### 14.7 Save UI

Provide: - Multiple named slots. - Save timestamp. - Playtime. - Current
location. - Current vehicle. - Mission/progression summary. - Quick-save
indicator. - Autosave indicator. - Delete confirmation. - Backup/export
option if desired.

------------------------------------------------------------------------

# Part XIII --- Android application architecture

## 15. Android packaging and lifecycle

### 15.1 Base APK contents

Include only: - Unity runtime and essential native libraries. - Main
gameplay code. - Core UI. - First-person controller. - Basic vehicle. -
Global Earth representation. - Global coarse geographic index. - Package
manager. - Minimal default shaders. - Save/load system. - Low-detail
fallback assets. - License/attribution information. - Crash recovery.

Do not include all high-detail regional meshes and textures in the base
APK.

### 15.2 Package storage

Use app-private storage for installed packages by default.

Possible structure:

``` text
app-private/
├── saves/
│   ├── slots/
│   ├── quicksave/
│   ├── autosave/
│   └── backups/
├── world/
│   ├── catalog.db
│   ├── global/
│   ├── packages/
│   ├── staging/
│   └── cache/
├── shaders/
│   ├── compiled/
│   └── metadata/
├── logs/
└── settings/
```

Use Android's supported storage APIs. Do not request broad storage
permissions without a genuine requirement.

### 15.3 Android lifecycle

Handle: - `onPause` - `onResume` - `onStop` - process death - low-memory
callbacks - orientation changes if supported - display refresh changes -
thermal state changes - interrupted downloads

Before backgrounding: - Trigger a lightweight safe snapshot if needed. -
Stop unnecessary simulation. - Pause rendering/audio as appropriate. -
Persist package manager state. - Release transient resources where
practical.

Do not assume `OnApplicationQuit` will always run on Android.

### 15.4 Build settings

-   ARM64 as the primary architecture.
-   Add other ABIs only if deliberately supported and tested.
-   IL2CPP for release builds where appropriate.
-   Managed stripping tested against reflection and serialization.
-   Release symbols retained separately for crash symbolication.
-   Development builds disabled for production.
-   Debug logs stripped or gated.
-   Signing keys secured outside the repository.
-   Target Android API level according to current Play requirements at
    release time.

### 15.5 Distribution

For direct distribution: - Signed APK. - Separate signed world package
catalog. - Offline package import. - SHA-256 verification and publisher
signature. - Version compatibility checks.

For Google Play: - Use Android App Bundle where appropriate. - Evaluate
Play Asset Delivery for assets that fit its delivery model. - Do not
assume Play Asset Delivery is a permanent offline archive. - Maintain
the game's own local package catalog and eviction/reinstallation
system. - Review current Play policies before release.

------------------------------------------------------------------------

# Part XIV --- Shader and asset package lifecycle

## 16. Downloadable shaders

Shaders are platform- and GPU-dependent. Do not download arbitrary
executable shader code from an untrusted server.

Recommended model: - Ship a safe baseline shader set in the APK. - Build
known shader variants for supported graphics APIs and feature tiers. -
Deliver optional signed shader/asset bundles. - Verify compatibility
against app version, Unity version, graphics API, GPU capability and
package schema. - Cache compiled shader data where supported. - Retain a
fallback shader. - Purge only rebuildable cache data, never the only
copy of required shader source/variant assets. - Rebuild or redownload a
compatible package when revisiting an area.

Unity shader variant stripping and warmup need careful testing. A
missing variant can cause a visible hitch or fallback material. Create a
representative shader-coverage test scene for every quality tier.

### 16.1 Shader package manifest

Include: - Shader package ID and version. - Supported app version
range. - Unity version. - Graphics API. - Required texture formats. -
Supported feature tier. - Content hashes. - Signature. - Fallback
package ID.

Never execute downloaded native code. Native libraries must be part of a
properly signed app update, not a casual downloadable region package.

------------------------------------------------------------------------

# Part XV --- User interface and experience

## 17. Main screens

1.  Startup and recovery.
2.  Global Earth / destination selection.
3.  Package manager.
4.  First-person gameplay HUD.
5.  Pause menu.
6.  Save/load menu.
7.  Settings.
8.  Graphics and performance diagnostics.
9.  Storage management.
10. Credits and data attribution.

### 17.1 Package manager UX

Show: - Installed regions. - Available regions. - Approximate download
size. - Estimated installed size. - Last used date. - Package version. -
Offline availability. - Pinned status. - Update status. - Delete/cache
action. - Reinstall action.

Do not show a region as "offline ready" until every required package
dependency is verified.

### 17.2 Performance settings

Expose: - Automatic quality. - FPS preference. - Render scale. - Texture
quality. - Shadow quality. - Traffic density. - Foliage density. - Draw
distance. - Mirror quality. - Motion blur. - Ambient occlusion. -
Anti-aliasing. - Battery-saving mode. - Thermal-aware automatic mode.

The default should be automatic, with a clear explanation that maximum
FPS may require reducing visual settings.

------------------------------------------------------------------------

# Part XVI --- Build automation and CI/CD

## 18. Repository structure

Use a monorepo initially so the client and package schema evolve
together.

``` text
earthbound/
├── game/
│   ├── Assets/
│   ├── Packages/
│   ├── ProjectSettings/
│   └── UserSettings/
├── world-pipeline/
│   ├── acquisition/
│   ├── processing/
│   ├── generation/
│   ├── packaging/
│   ├── validation/
│   └── tests/
├── package-schema/
│   ├── manifest/
│   ├── save/
│   └── migrations/
├── tools/
│   ├── dev-setup/
│   ├── build/
│   ├── profiling/
│   └── release/
├── infrastructure/
│   ├── catalog/
│   ├── storage/
│   └── deployment/
├── docs/
│   ├── architecture/
│   ├── data-licenses/
│   ├── operations/
│   └── testing/
├── .github/
│   └── workflows/
├── AGENTS.md
├── README.md
└── LICENSES.md
```

### 18.1 Reproducible toolchain

Pin: - Unity Editor exact version. - URP package version. - Android
SDK/NDK/JDK versions supported by Unity. - Python version. - GDAL/PROJ
versions. - Rust toolchain if used. - Blender version for generated
assets. - Package schema version. - Pipeline configuration version.

Store tool versions in documented files and CI images. Do not silently
build releases with a different Unity patch version.

### 18.2 CI stages

``` mermaid
flowchart TD
  A["Pull request"] --> B["Formatting and static analysis"]
  B --> C["Unit tests"]
  C --> D["Geospatial schema tests"]
  D --> E["Package validation tests"]
  E --> F["Unity batch-mode compile"]
  F --> G["Android development build"]
  G --> H["Install and smoke test"]
  H --> I["Performance regression tests"]
  I --> J["License and provenance gate"]
  J --> K["Signed release candidate"]
  K --> L["Manual approval"]
  L --> M["Publish APK and package catalog"]
```

### 18.3 Automated build types

-   **PR build:** compile, unit tests, schema tests, small fixture-world
    build.
-   **Nightly:** integration tests, larger geographical fixtures,
    Android build, package validation.
-   **Performance build:** fixed benchmark scenes on a controlled device
    set.
-   **Release candidate:** signed APK, manifest, attribution, package
    compatibility, save migration tests.
-   **World data release:** versioned regional package generation and
    validation.

### 18.4 Build scripts

Create scripts with explicit inputs and deterministic outputs:

``` text
tools/
├── setup-linux.sh
├── setup-windows.ps1
├── validate-toolchain.py
├── acquire-region.py
├── process-osm.py
├── process-elevation.py
├── process-bathymetry.py
├── generate-world.py
├── build-chunks.py
├── validate-chunks.py
├── package-world.py
├── sign-manifest.py
├── build-android.sh
├── test-android.sh
└── publish-release.py
```

Every script should: - Fail on missing required tools. - Print tool
versions. - Use explicit input/output paths. - Support dry-run where
useful. - Produce machine-readable logs. - Be restartable. - Avoid
overwriting raw source data. - Return nonzero on validation failure.

### 18.5 Build caching

Cache: - Unity Library directory in CI where safe and version-keyed. -
Python package wheels. - Rust build artifacts. - Downloaded source
datasets. - Intermediate processed tiles. - Generated common assets.

Do not reuse stale cache entries across incompatible toolchain versions
or schema versions.

### 18.6 Release signing

-   Keep Android signing keys out of Git.
-   Use protected CI secrets or a controlled release machine.
-   Restrict release signing to approved workflows.
-   Sign package manifests with a separate release key.
-   Keep key rotation and revocation procedures.
-   Verify signatures on-device.
-   Never place private signing keys in downloadable world packages.

------------------------------------------------------------------------

# Part XVII --- Testing and quality assurance

## 19. Test strategy

### 19.1 Unit tests

Test: - Coordinate conversion. - Spatial indexing. - Chunk selection. -
LOD selection. - Manifest parsing. - Package state transitions. - Hash
verification. - Save serialization. - Save migration. - Atomic save
behavior. - Road graph routing. - Terrain quantization. - Ocean tile
lookup.

### 19.2 Integration tests

-   Install a package.
-   Interrupt installation.
-   Resume installation.
-   Corrupt a package.
-   Reject invalid signature.
-   Evict an unpinned package.
-   Preserve a pinned package.
-   Reinstall an evicted package.
-   Load a save after package eviction.
-   Load a save after app restart.
-   Load a save after app update.
-   Disable all networking and play.
-   Cross a chunk boundary at speed.
-   Cross the International Date Line.
-   Drive through a floating-origin shift.

### 19.3 Visual tests

Create deterministic test locations: - Dense urban intersection. -
Highway. - Rural road. - Mountain road. - Coastal road. - Island. -
Desert. - Forest. - High-latitude region. - Bridge. - Tunnel. - River
crossing.

Capture screenshots and compare: - Geometry gaps. - Terrain seams. -
Material errors. - LOD popping. - Road alignment. - Building overlap. -
Texture streaming. - Shader fallback.

### 19.4 Performance tests

Measure on physical devices: - Average FPS. - 1% low FPS. - 0.1% low FPS
where reliable. - CPU frame time. - GPU frame time. - Memory peak. - GC
allocations. - Loading latency. - Package decompression time. - Thermal
state over long sessions. - Battery drain. - Storage reads. - Crash-free
sessions.

Use fixed test routes and fixed weather/time conditions.

### 19.5 Device matrix

Test at least: - Low-end supported device. - Older midrange device. -
Current midrange device. - High-end Android device. - High-refresh-rate
device. - Device with limited storage. - Device with a different GPU
vendor. - Device with Vulkan disabled or problematic. - Device under
thermal throttling.

Do not claim broad device compatibility based only on an emulator.

### 19.6 Offline acceptance test

1.  Install the APK.
2.  Install the global data package.
3.  Install one detailed region.
4.  Launch and play.
5.  Save.
6.  Force-stop.
7.  Enable airplane mode.
8.  Relaunch.
9.  Load the save.
10. Drive across multiple chunks.
11. Use quick save and quick load.
12. Evict a non-pinned region.
13. Revisit its location offline.
14. Confirm lower-detail fallback works.
15. Reinstall the region from a local package file.
16. Confirm the original save still works.

------------------------------------------------------------------------

# Part XVIII --- Security and integrity

## 20. Security model

This is a single-player offline game. Prioritize player data integrity,
package authenticity, and safe parsing over intrusive anti-cheat.

### 20.1 Package security

-   Signed manifests.
-   Cryptographic hashes.
-   Strict path validation.
-   Reject path traversal.
-   Reject symlink escapes.
-   Reject oversized decompressed content.
-   Limit archive entry count.
-   Validate file sizes.
-   Validate schema.
-   Validate dependencies.
-   Install atomically.
-   Keep package parser fuzz tests.

### 20.2 Save security

-   Checksums for corruption detection.
-   Optional encryption for privacy, not as an anti-cheat promise.
-   Atomic writes.
-   Backups.
-   Versioned migration.
-   Safe handling of malformed data.

### 20.3 Network security

-   HTTPS for package downloads.
-   Verify publisher signatures independently of transport.
-   Avoid hardcoded secrets.
-   Support mirrors without trusting their content.
-   Resume downloads only after validating byte ranges and final hashes.
-   No mandatory runtime network calls.

### 20.4 Privacy

-   No account required.
-   No precise location collection unless a feature explicitly needs it
    and the player consents.
-   No background GPS tracking for ordinary gameplay.
-   No analytics dependency.
-   If optional diagnostics are introduced, disclose them and make them
    opt-in.
-   Keep saves and player history local by default.

------------------------------------------------------------------------

# Part XIX --- Development plan, milestones, and exit criteria

## 21. Milestone plan

### M0 --- Product and technical foundation

Deliver: - Requirements specification. - Data license policy. -
Toolchain pinned. - Repository created. - Package schema drafted. -
Coordinate-system tests. - Device test plan.

Exit criteria: - Every required data source has a documented license
review. - Build can run on a clean development machine. - Coordinate
tests pass.

### M1 --- Global Earth

Deliver: - Globe renderer. - Global coastlines. - Countries and major
landforms. - Coarse bathymetry. - Geographic coordinate selection. -
Zoom and pan.

Exit criteria: - Correct globe positioning. - No antimeridian visual
break. - Low memory use. - Runs on low-end target hardware at its
assigned quality tier.

### M2 --- Geospatial pipeline

Deliver: - OSM fixture ingestion. - DEM ingestion. - Bathymetry
ingestion. - Spatial partitioning. - Stable chunk IDs. - Provenance
registry. - Package validation.

Exit criteria: - Same inputs and toolchain produce deterministic package
metadata and equivalent outputs. - Invalid data is rejected. - License
gate blocks unknown provenance.

### M3 --- First playable city

Deliver: - Terrain. - Roads. - Junctions. - Buildings. - Water. - Basic
vegetation. - First-person vehicle. - Collision. - One continuous
playable route.

Exit criteria: - No major geometry gaps. - Roads connect at chunk
boundaries. - Vehicle can traverse the route. - Performance is measured
on real phones.

### M4 --- Streaming and offline storage

Deliver: - Package catalog. - Local package store. - Chunk streamer. -
Runtime caches. - LOD transitions. - Package pinning and eviction. -
Offline fallback.

Exit criteria: - Airplane-mode play works. - No visible blocking load
during normal test route. - Memory stays within device profile. -
Evicted packages can be reinstalled.

### M5 --- Save system

Deliver: - Multiple save slots. - Manual save. - Autosave. - Quick
save/load. - Crash recovery. - Save migration. - Save UI.

Exit criteria: - Save survives force-stop and reboot. - Package eviction
does not corrupt save. - Corrupt quick-save falls back to last valid
snapshot.

### M6 --- First-person and gameplay polish

Deliver: - Cockpit. - Touch controls. - Audio. - Vehicle physics. -
Traffic. - Missions. - Day/night. - Weather.

Exit criteria: - Controls are usable on multiple screen sizes. - Camera
is first-person only during gameplay. - Simulation scales with hardware.

### M7 --- Global data expansion

Deliver: - Country and region pipeline. - Global road network. - Global
terrain. - Global bathymetry. - Region package catalog. - Incremental
update workflow.

Exit criteria: - Entire Earth has a valid low-detail representation. -
Detailed packages can be generated independently. - No single monolithic
runtime load is required.

### M8 --- Optimization and compatibility

Deliver: - Quality controller. - Dynamic resolution. - Thermal
adaptation. - Memory-pressure handling. - GPU and CPU profiling. -
Device compatibility matrix.

Exit criteria: - Each supported device reaches its target stable frame
rate on benchmark routes. - No critical thermal or memory failures in
soak tests.

### M9 --- Release engineering

Deliver: - Signed APK. - World catalog. - Regional packages. -
Attribution. - Privacy policy if needed. - Release notes. - Recovery
instructions. - Automated release pipeline.

Exit criteria: - Offline acceptance test passes. - Signing and package
verification pass. - Save migration passes. - License review is
complete.

------------------------------------------------------------------------

# Part XX --- What to download and install

## 22. Developer workstation checklist

### 22.1 Install first

1.  Git.
2.  Unity Hub.
3.  A supported Unity LTS Editor.
4.  URP package matching that Unity version.
5.  Android Build Support module for Unity.
6.  Android SDK/NDK/JDK versions supported by that Unity version.
7.  Android Studio and platform tools (`adb`).
8.  Python 3.
9.  GDAL.
10. PROJ.
11. GEOS.
12. osmium-tool.
13. PostgreSQL and PostGIS.
14. QGIS.
15. Blender.
16. Zstandard.
17. SQLite tools.
18. Rust stable toolchain, only for pipeline components written in Rust.
19. Git LFS if the repository needs large authored binary assets.

### 22.2 Download source datasets

Start with small test extracts, not the full planet: - A city OSM
extract. - A regional DEM sample. - A bathymetry sample. - A land-cover
sample. - A legally redistributable imagery sample if available.

Only scale to continental and global downloads after the full pipeline
passes the test region.

### 22.3 Official starting points

Verify versions and license terms when downloading:

-   Unity: https://unity.com/download
-   Unity manual: https://docs.unity3d.com/
-   Android Studio: https://developer.android.com/studio
-   Android developer documentation: https://developer.android.com/
-   OpenStreetMap: https://www.openstreetmap.org/
-   OSM planet: https://planet.openstreetmap.org/
-   OSM copyright and license: https://www.openstreetmap.org/copyright
-   Copernicus Data Space: https://dataspace.copernicus.eu/
-   Copernicus DEM: https://spacedata.copernicus.eu/
-   Natural Earth: https://www.naturalearthdata.com/
-   GEBCO: https://www.gebco.net/
-   GDAL: https://gdal.org/
-   PROJ: https://proj.org/
-   QGIS: https://qgis.org/
-   PostGIS: https://postgis.net/
-   osmium-tool: https://osmcode.org/osmium-tool/
-   Blender: https://www.blender.org/
-   PMTiles: https://pmtiles.io/
-   OpenMapTiles: https://openmaptiles.org/

These are starting points, not a claim that every linked dataset is
automatically suitable for redistribution inside this game. Record and
approve the actual product license before packaging.

------------------------------------------------------------------------

# Part XXI --- Operational policies

## 23. Versioning

Use separate version numbers for: - Android application. - Package
schema. - Global dataset. - Individual regional package. - Shader
bundle. - Common asset bundle. - Save schema.

Do not couple every data update to an APK update.

Example: - App: `0.1.0` - Package schema: `1` - Global dataset:
`2026.12` - Region package: `mumbai.2026.12.1` - Shader bundle:
`urp-mobile.1.2` - Save schema: `3`

### 23.1 Compatibility matrix

Every package declares compatible: - App version range. - Package
schema. - Shader requirements. - Graphics API. - Texture formats. -
Dependency versions.

Reject incompatible packages safely and retain the old working package.

### 23.2 Rollback

Keep: - Last known-good APK release. - Last known-good global index. -
Last known-good package catalog. - Previous regional package until
replacement is verified. - Save backups.

A failed data release must not make the entire world unavailable.

------------------------------------------------------------------------

# Part XXII --- Definition of done

## 24. Release acceptance checklist

### Product

-   [ ] First-person gameplay only.
-   [ ] Global Earth navigation.
-   [ ] Entire Earth represented.
-   [ ] Oceans and islands represented.
-   [ ] Real geographical features used where available.
-   [ ] Photorealistic local rendering.
-   [ ] Free distribution model.
-   [ ] No mandatory account or subscription.

### Offline

-   [ ] Base APK starts offline.
-   [ ] Global map works offline.
-   [ ] Installed packages work offline.
-   [ ] Save/load works offline.
-   [ ] Quick save/load works offline.
-   [ ] Autosave works offline.
-   [ ] Missing high-detail packages fall back gracefully.
-   [ ] Packages can be imported locally.
-   [ ] Evicted packages can be reinstalled.

### Performance

-   [ ] Low-end quality tier tested.
-   [ ] Midrange quality tier tested.
-   [ ] High-end quality tier tested.
-   [ ] Adaptive frame pacing tested.
-   [ ] Thermal adaptation tested.
-   [ ] Memory pressure tested.
-   [ ] No repeated GC spikes on benchmark route.
-   [ ] No critical shader compilation hitch after warm-up.
-   [ ] Long-session soak tests pass.

### World

-   [ ] Coordinate precision tests pass.
-   [ ] Antimeridian handling passes.
-   [ ] Terrain seams pass.
-   [ ] Road connectivity passes.
-   [ ] Building geometry validation passes.
-   [ ] Ocean/coastline alignment passes.
-   [ ] LOD transitions pass.
-   [ ] Chunk boundary transitions pass.

### Security and integrity

-   [ ] Package signatures verified.
-   [ ] Hashes verified.
-   [ ] Invalid archives rejected.
-   [ ] Path traversal rejected.
-   [ ] Save corruption recovery tested.
-   [ ] Signing keys not in repository.
-   [ ] Provenance and license gate passes.

### Release

-   [ ] Signed APK.
-   [ ] Package catalog.
-   [ ] Attribution.
-   [ ] Privacy documentation.
-   [ ] Release notes.
-   [ ] Reproducible build record.
-   [ ] Offline acceptance test completed.

------------------------------------------------------------------------

# Part XXIII --- Final implementation priorities

## 25. Build in this exact order

Do not attempt to generate the entire planet first. The order below
minimizes expensive rework.

1.  Create the Unity project and pin the toolchain.
2.  Implement WGS84/ECEF/ENU conversion and tests.
3.  Build the global globe with coarse land, coastline and bathymetry.
4.  Define the stable spatial cell and package schema.
5.  Process one small real-world region.
6.  Generate terrain and road geometry.
7.  Generate building footprints and procedural buildings.
8.  Build the first-person cockpit and vehicle.
9.  Make one continuous route playable.
10. Implement chunk streaming from local disk.
11. Implement package install, verify, pin, evict and reinstall.
12. Implement save slots, autosave, quick save and quick load.
13. Test the whole vertical slice in airplane mode.
14. Profile on low-, mid- and high-end physical Android devices.
15. Fix CPU, GPU, memory, thermal and storage bottlenecks.
16. Expand the world pipeline to regional and continental data.
17. Add ocean detail and global bathymetry LODs.
18. Add traffic, weather, missions and environmental polish.
19. Automate nightly builds and world package generation.
20. Publish the base APK and independently versioned world packages.

## 26. The architectural decisions to preserve

These decisions should be treated as project invariants unless a
measured test proves they need to change:

-   The game client never processes a planet-scale raw OSM file.
-   The Android runtime never requires the internet for installed
    gameplay.
-   High-detail assets are optional packages, not base APK dependencies.
-   Save files are independent of cache and package eviction.
-   Global geographic coordinates are authoritative; Unity transforms
    are temporary local representations.
-   All large world data is versioned and spatially partitioned.
-   All package installs are verified and atomic.
-   Every dataset has provenance and license metadata.
-   Distant simulation is simplified or omitted.
-   Performance is measured on physical devices.
-   Quality adapts to the device rather than forcing a universal
    setting.
-   No single high-resolution global texture or mesh is required.
-   Ocean appearance is largely procedural; bathymetry is stored as
    compact data.
-   No Google Maps/Earth scraping or unauthorized proprietary asset
    extraction.
-   No downloadable native executable code inside world packages.
-   The project remains buildable from a clean checkout using documented
    automation.

------------------------------------------------------------------------

# Final recommendation

The most important engineering achievement is not rendering a beautiful
city. It is proving that **a geographically correct location can be
represented at multiple levels of detail, loaded from local storage,
rendered smoothly, traversed in first person, saved, unloaded, and
restored without losing the player's world state**.

Once that works for one region, the same system can scale to the planet
through data processing and package production.

Build the geographic foundation first, the streaming and persistence
second, the gameplay third, and global content expansion fourth. That
order gives this ambitious project a realistic chance of becoming a
complete, free, offline Android game rather than an enormous collection
of unconnected technical experiments.
