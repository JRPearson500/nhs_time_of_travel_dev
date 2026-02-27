# MedicalMap — Requirements & Improvement Suggestions

> Document version: 2026-02-27
> Branch: `claude/nhs-travel-requirements-QYEQo`

---

## Part 1 — Current Requirements (What the System Does)

### 1.1 Purpose

MedicalMap is a geospatial decision-support tool for NHS organisations in England and Wales. It enables users — without a GIS or data-science background — to perform route optimisation, coverage analysis, and service-placement scoring using open data and open-source tooling. All processing runs locally; no patient or organisational data is transmitted to a third party.

---

### 1.2 Functional Requirements

#### FR-01 Route Optimiser (Travelling Salesman Problem)

| ID | Requirement |
|----|-------------|
| FR-01-1 | The system shall accept a set of addresses (or latitude/longitude pairs) as input for a single-vehicle route. |
| FR-01-2 | The system shall geocode plain-text addresses to coordinates using OpenStreetMap Nominatim. |
| FR-01-3 | The system shall download the relevant street-network graph from OpenStreetMap via OSMnx and cache it locally to reduce repeat API calls. |
| FR-01-4 | The system shall calculate the shortest road-network path (not Euclidean distance) between every pair of input locations using NetworkX. |
| FR-01-5 | The system shall solve the TSP using a brute-force permutation algorithm for ≤ 12 stops, producing the optimal ordering. |
| FR-01-6 | The system shall also solve the TSP using a greedy nearest-neighbour heuristic, then return whichever result is shorter. |
| FR-01-7 | The system shall allow the user to designate a fixed start location (e.g. a depot or staff home address). |
| FR-01-8 | The system shall display the optimised route on an interactive map with numbered markers and a coloured polyline trace. |
| FR-01-9 | The system shall support walking, cycling, and driving network types selectable by the user. |

#### FR-02 Multiple Shortest Routes (Staff Commuting)

| ID | Requirement |
|----|-------------|
| FR-02-1 | The system shall accept multiple source addresses and a single target address (e.g. a hospital or GP surgery). |
| FR-02-2 | The system shall calculate an independent shortest road-network path from each source to the target. |
| FR-02-3 | The system shall display all routes simultaneously on a shared interactive map, colour-coded by source. |
| FR-02-4 | The system shall present a tabular summary of road distance and estimated travel time for each source–target pair. |
| FR-02-5 | The system shall support multiple travel modes (walk, cycle, drive) with configurable speed presets (walking: 3 mph; cycling: 16 mph; urban peak: 10 mph; urban off-peak: 20 mph; rural: 34 mph). |

#### FR-03 Max Coverage Location (Service Placement Scoring)

| ID | Requirement |
|----|-------------|
| FR-03-1 | The system shall accept a target address and a catchment radius (1–5 miles) as inputs. |
| FR-03-2 | The system shall identify all Lower Layer Super Output Areas (LSOAs) whose centroids fall within the specified radius. |
| FR-03-3 | The system shall load LSOA boundary shapefiles (ONS 2021) and 2021 Census population estimates from local data files. |
| FR-03-4 | The system shall calculate the shortest road-network travel time from each in-scope LSOA centroid to the target location. |
| FR-03-5 | The system shall compute a population-weighted average travel time across all in-scope LSOAs. |
| FR-03-6 | The system shall report total population covered within the catchment radius. |
| FR-03-7 | The system shall colour-code LSOAs on a map to distinguish those inside vs. outside the catchment (and sub-categories by travel time). |

#### FR-04 GP Practice Catchment Analysis (Core Library)

| ID | Requirement |
|----|-------------|
| FR-04-1 | The core `nhstravel` library shall load GP practice data from the NHS EPPRACUR dataset (CSV format). |
| FR-04-2 | The library shall support filtering practices by geographic region or area code. |
| FR-04-3 | The library shall construct Delaunay triangulation-based catchment polygons for each practice. |
| FR-04-4 | The library shall generate walking-distance isochrones (in configurable time buckets) using Voronoi-based methods. |
| FR-04-5 | The library shall load LSOA definitions, population estimates, and postcode-to-LSOA lookup tables. |

#### FR-05 Data Ingestion

| ID | Requirement |
|----|-------------|
| FR-05-1 | The system shall provide built-in datasets for NHS hospitals and GP practices in England and Wales. |
| FR-05-2 | The system shall allow users to upload custom address datasets via a templated Excel (.xlsx) file. |
| FR-05-3 | The system shall parse uploaded files and extract latitude/longitude, postcode, or address columns for geocoding. |
| FR-05-4 | The system shall never cache or persist user-uploaded data between sessions. |

#### FR-06 User Interface

| ID | Requirement |
|----|-------------|
| FR-06-1 | The system shall be delivered as a multi-page Streamlit web application. |
| FR-06-2 | The system shall expose a persistent sidebar for dataset selection and parameter configuration. |
| FR-06-3 | The system shall render all maps as interactive Folium/Leaflet maps embedded in the Streamlit page. |
| FR-06-4 | The system shall display result dataframes (distances, travel times, coverage metrics) alongside each map. |

---

### 1.3 Non-Functional Requirements

| ID | Category | Requirement |
|----|----------|-------------|
| NFR-01 | Privacy | No user-supplied data shall be transmitted to any external service beyond OpenStreetMap tile/graph APIs. |
| NFR-02 | Cost | The system shall rely exclusively on open-source libraries and freely available public datasets. |
| NFR-03 | Performance | Street-network graphs shall be cached locally after first download to avoid repeated API requests. |
| NFR-04 | Performance | The permutation TSP shall be bounded at ≤ 12 stops to remain computationally tractable. |
| NFR-05 | Accuracy | All routing shall use actual road networks, not straight-line (Euclidean) distances. |
| NFR-06 | Portability | The system shall run on any machine with Python 3.10+ and the declared Pipenv dependencies. |
| NFR-07 | Testability | All core algorithm modules shall have corresponding unit tests runnable via `unittest`. |
| NFR-08 | Maintainability | A `presubmit.sh` script shall validate dependencies and run all tests before commits. |

---

### 1.4 Technical Stack (As-Built)

| Layer | Technology |
|-------|-----------|
| UI framework | Streamlit |
| Map rendering | Folium / Leaflet.js (via streamlit-folium) |
| Street networks | OSMnx + OpenStreetMap |
| Graph algorithms | NetworkX |
| Geospatial data | GeoPandas, Shapely |
| Geocoding | GeoPy (Nominatim) |
| Data processing | Pandas, NumPy |
| Distance maths | Haversine |
| Dependency management | Pipenv |
| Testing | Python `unittest` |
| Language | Python 3.10+ |

---

## Part 2 — Suggested Improvements

The following are proposed extensions to the requirements. They are grouped by theme and ordered roughly by implementation priority (highest first within each group).

---

### 2.1 Performance & Scalability

#### SUG-PERF-01 — Replace factorial TSP with a metaheuristic for larger inputs
**Current gap:** The brute-force permutation algorithm is limited to ~12 stops. Above this the UI provides no guidance.
**Suggestion:** Integrate OR-Tools (Google) or `python-tsp` to provide a simulated-annealing or 2-opt solver. The system should automatically select the appropriate algorithm based on stop count (≤ 12 → exact; > 12 → heuristic) and display a quality warning.

#### SUG-PERF-02 — Parallelise shortest-path calculations
**Current gap:** MCLP and MSR calculate paths sequentially per LSOA/source.
**Suggestion:** Use `concurrent.futures.ProcessPoolExecutor` to parallelise the per-LSOA/per-source path calculations. For areas with hundreds of LSOAs this can reduce wall-clock time by an order of magnitude.

#### SUG-PERF-03 — Improve graph caching
**Current gap:** The cached OSM graph is stored as a JSON file keyed on area name. There is no invalidation, expiry, or integrity check.
**Suggestion:** Cache using `osmnx.save_graphml` / `load_graphml` (smaller, faster), add a cache-age check (default 30 days), and display a "Map data last updated" timestamp to the user.

#### SUG-PERF-04 — Pre-load LSOA shapefiles at application start
**Current gap:** Shapefiles are loaded on every MCLP request.
**Suggestion:** Load and cache the LSOA GeoDataFrame using `@st.cache_data` at startup so the I/O cost is paid once per session rather than per query.

---

### 2.2 Accuracy & Clinical Relevance

#### SUG-ACC-01 — Time-of-day routing
**Current gap:** Travel speeds are fixed presets with no temporal variation.
**Suggestion:** Integrate a time-of-day model (e.g. OSM speed profiles or a local lookup table of urban peak/off-peak hours) so that a user can specify a departure time and obtain more realistic estimated arrival times.

#### SUG-ACC-02 — Multi-modal routing (public transport)
**Current gap:** Only walk, cycle, and drive are supported.
**Suggestion:** Add support for public transport routing via the OpenTripPlanner API or GTFS feeds (many NHS staff rely on buses/trains). This is particularly relevant for the MSR (staff commuting) use case.

#### SUG-ACC-03 — Return journey / round-trip option for TSP
**Current gap:** TSP can be one-way or round-trip, but the round-trip closure is not explicitly controllable.
**Suggestion:** Expose a "Return to start" checkbox and compute the closed-loop route length separately so users can compare open vs. closed itineraries.

#### SUG-ACC-04 — Configurable travel speed input
**Current gap:** Speed presets are hardcoded; users cannot enter a custom speed.
**Suggestion:** Add a numeric input for custom speed alongside the preset dropdown, with validation (e.g. 1–80 mph) and a note on clinical guidance for appropriate values.

#### SUG-ACC-05 — Accessibility mode
**Current gap:** No routing option for patients or staff with mobility impairments.
**Suggestion:** Add a "wheelchair-accessible" network type using OSM `wheelchair` tags via OSMnx, providing travel times on accessible paths only.

---

### 2.3 User Experience

#### SUG-UX-01 — Interactive map input for addresses
**Current gap:** Addresses are entered as free-text requiring geocoding; errors are only surfaced after submission.
**Suggestion:** Embed a Leaflet map with click-to-place pin functionality so users can add/move stops visually. Display resolved address labels on pin placement.

#### SUG-UX-02 — Progress indicators for long-running operations
**Current gap:** Graph download and path calculations can take 10–60 seconds with no feedback.
**Suggestion:** Use Streamlit's `st.progress` and `st.status` components to show step-level progress (e.g. "Downloading street network… Calculating paths 12/47…").

#### SUG-UX-03 — Export results
**Current gap:** No mechanism to export the route or coverage results.
**Suggestion:** Add download buttons for: (a) route as GPX file for satnav import, (b) results table as CSV/Excel, (c) map as a static PNG or HTML file.

#### SUG-UX-04 — Address validation and geocoding feedback
**Current gap:** Geocoding failures surface as Python exceptions rather than user-friendly messages.
**Suggestion:** Wrap geocoding calls in structured error handling; display a list of unresolved addresses with suggestions (e.g. "Did you mean…?") before allowing the user to proceed.

#### SUG-UX-05 — Saved sessions / scenario comparison
**Current gap:** Each page reload loses all inputs and results.
**Suggestion:** Add lightweight session persistence (JSON export/import of input parameters) so users can reload a previous scenario and compare multiple configurations side-by-side.

---

### 2.4 Data Quality & Coverage

#### SUG-DATA-01 — Automated dataset refresh
**Current gap:** NHS hospital and GP practice datasets are static CSV files committed to the repository. These go out of date as practices open/close.
**Suggestion:** Add an optional data-refresh script that pulls the latest EPPRACUR and NHS Organisational Data Service (ODS) files from their official URLs and updates the local data directory, with a version/date stamp.

#### SUG-DATA-02 — Scotland, Wales, and Northern Ireland coverage
**Current gap:** LSOA boundaries and population data cover England and Wales (ONS). Scotland uses Data Zones; Northern Ireland uses SOAs.
**Suggestion:** Extend the LSOA loader to support Scottish Data Zones (National Records of Scotland) and Northern Ireland SOAs (NISRA), enabling UK-wide coverage analysis.

#### SUG-DATA-03 — Postcode lookup validation
**Current gap:** The postcode-to-LSOA mapping file is 40 MB and loaded in full.
**Suggestion:** Index the mapping file at load time (or convert to a SQLite database) to allow O(1) lookups instead of full-file scans, reducing both memory use and query time.

#### SUG-DATA-04 — Deprivation data overlay
**Current gap:** Coverage analysis uses only population counts.
**Suggestion:** Incorporate the English Indices of Multiple Deprivation (IMD) 2019 by LSOA, allowing users to weight analysis by deprivation score to better reflect NHS health-equity priorities.

---

### 2.5 Software Quality & Maintainability

#### SUG-DEV-01 — Continuous integration (CI) pipeline
**Current gap:** Tests run only via a manual `presubmit.sh` script; no automated checks on pull requests.
**Suggestion:** Add a GitHub Actions workflow (`.github/workflows/ci.yml`) that installs dependencies and runs the full test suite on every push and pull request.

#### SUG-DEV-02 — Increase test coverage
**Current gap:** Tests exist for TSP functions and loaders but MCLP, MSR, and sidebar/uploader modules are untested.
**Suggestion:** Target ≥ 80% line coverage (measured with `coverage.py`). Add integration tests that run the full Streamlit data pipeline with sample data, without requiring a live OSM connection (mock OSMnx calls).

#### SUG-DEV-03 — Type annotations and docstrings
**Current gap:** Most functions lack type hints and documentation strings.
**Suggestion:** Add PEP 484 type annotations and NumPy-style docstrings to all public functions in `nhstravel/` and `streamlit/scripts/`. Enforce with `mypy` in CI.

#### SUG-DEV-04 — Configuration file
**Current gap:** Travel speeds, path constants, radius limits, and algorithm thresholds are scattered as magic numbers across multiple files.
**Suggestion:** Consolidate all configurable constants into a single `config.py` (or `config.toml`) file that is imported across the application, making tuning straightforward without grep-based searches.

#### SUG-DEV-05 — Structured logging
**Current gap:** Debugging relies on print statements and Streamlit `st.write` calls.
**Suggestion:** Replace with Python's `logging` module at appropriate levels (DEBUG, INFO, WARNING, ERROR), configurable via an environment variable, so production deployments produce clean logs.

#### SUG-DEV-06 — Containerisation
**Current gap:** Setup requires manual Pipenv install with complex geospatial C-library dependencies (GDAL, libspatialindex).
**Suggestion:** Provide a `Dockerfile` (and optionally a `docker-compose.yml`) so the application can be run with a single `docker run` command, eliminating environment setup friction.

---

### 2.6 Security & Governance

#### SUG-SEC-01 — Input sanitisation
**Current gap:** User-supplied addresses and uploaded file contents are passed directly to downstream functions without validation.
**Suggestion:** Validate and sanitise all user inputs: limit address string length, enforce allowed file MIME types and maximum file sizes for uploads, and reject files with unexpected column structures before processing.

#### SUG-SEC-02 — Dependency vulnerability scanning
**Current gap:** No automated check for known CVEs in the dependency tree.
**Suggestion:** Add `pip-audit` or `safety check` to the CI pipeline and `presubmit.sh` to flag vulnerable packages before they reach production.

#### SUG-SEC-03 — Data retention policy documentation
**Current gap:** The privacy posture (no data leaves the machine) is implicit in the architecture but not documented.
**Suggestion:** Add a brief `PRIVACY.md` and a banner in the Streamlit UI stating that no user data is stored or transmitted, supporting NHS DSP Toolkit and information governance requirements.

---

### 2.7 Deployment & Operability

#### SUG-OPS-01 — One-click NHS deployment
**Current gap:** Deployment requires developer-level Python/Pipenv knowledge.
**Suggestion:** Provide a pre-built executable (via PyInstaller or similar) or a documented NHS-approved cloud deployment path (e.g. NHS Azure landing zone) with network access to OSM APIs appropriately whitelisted.

#### SUG-OPS-02 — Offline / air-gapped mode
**Current gap:** The tool depends on live OSM API calls to download street networks.
**Suggestion:** Support loading a pre-downloaded PBF extract (e.g. from Geofabrik) using OSMnx's `graph_from_xml` so the tool can operate in NHS environments without internet access to OSM.

#### SUG-OPS-03 — Multi-user / team mode
**Current gap:** Streamlit runs as a single-session tool; there is no concept of users, projects, or shared results.
**Suggestion:** Evaluate a lightweight backend (e.g. FastAPI + SQLite) to persist named "projects" so a team can share scenario inputs and results without re-entering data.

---

*End of document*
