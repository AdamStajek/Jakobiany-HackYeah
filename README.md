# Swoją Drogą

Swoją Drogą helps people with limited mobility find places and plan trips around
Kraków that meet their individual needs, such as step-free access or places to
rest. It combines OpenStreetMap, public transport, and accessible parking data
with user profiles and accessibility reports. Users can add photos, complete
missions, and earn points for accepted contributions. Results show missing data
and uncertainty in accessibility assessments.

The frontend uses React and TypeScript, the backend uses FastAPI, and SQLite
stores the data. AI helps interpret accessibility needs and analyze photos
submitted with reports.

The API runs on FastAPI and Python 3.13, uses Pydantic models, and is served
under `/api/v1`. OpenAPI describes the endpoints and their expected responses.
Models are in `src/hackyeah/models.py` and endpoints are in `src/hackyeah/api.py`.
See the [API contract](docs/kontrakt-frontend-backend.md).

## Installation and setup

Run the commands below from the root of the cloned repository unless indicated
otherwise.

### Requirements

- Python 3.13 and the `uv` package manager.
- Node.js >=22.12 and npm to run the frontend locally.
- Docker with Docker Compose v2 to run in containers. This setup runs Node.js
  inside the container.
- Internet access to download dependencies, city data, and model weights.

### Dependencies and configuration

```bash
uv python install 3.13
uv sync --locked --group data
```

`uv` creates the `.venv` environment and installs the backend and data importer
dependencies, including the CPU build of PyTorch.

To configure optional API keys, create a `.env` file in the repository root and
add your keys.

```dotenv
OPENAI_API_KEY=your_key
GOOGLE_MAPS_BROWSER_API_KEY=your_google_key
SESSION_COOKIE_SECURE=false
```

`OPENAI_API_KEY` is required for features that use OpenAI, such as interpreting
a description of accessibility needs. Users can set requirements manually
without a key. The local photo analysis models download their weights on first
use and run without an API key. If `.env` already exists, add the settings to
the existing file.

`GOOGLE_MAPS_BROWSER_API_KEY` is required to display Google place information
in Places UI Kit. You can also use `GOOGLE_API_KEY`. In your Google Cloud
project, enable Maps JavaScript API and Places UI Kit and grant the key access
to both services. Follow the [Google setup instructions](https://developers.google.com/maps/documentation/javascript/places-ui-kit/get-started).
The browser uses this key, so restrict it to allowed site URLs, including
`http://localhost:5173/*` for local development. The frontend reads the key
from the root `.env` file at startup or build time. After changing it, restart
Vite or rebuild the frontend with Compose.

### Preparing the data

Git excludes the databases and routing graph. Generate them after cloning the
repository, before the first run or before building Docker images.

```bash
PYTHONPATH=src uv run --group data python -m scripts.download_osm
PYTHONPATH=src uv run --group data python -m scripts.build_places_db
PYTHONPATH=src uv run --group data python -m scripts.build_route_graph
PYTHONPATH=src uv run python -m scripts.import_mobility_data
```

These commands create `data/krakow.sqlite3`, `data/routes/city.sqlite3`, and
the files in `data/mobility/`. Downloading OSM data and building the graph can
take a while. The backend sets up the accounts and reports database,
`data/application.sqlite3`, at startup. See the documentation for the
[OSM database](docs/osm-data.md), [routing graph](docs/city-routing.md), and
[public transport data](docs/krakow-mobility.md).

### Running locally

Start the backend in one terminal.

```bash
SESSION_COOKIE_SECURE=false uv run uvicorn hackyeah.main:app --app-dir src --reload
```

Start the frontend in a second terminal.

```bash
cd frontend
npm ci
npm run dev
```

The app is available at http://localhost:5173 and the API documentation at
http://localhost:8000/docs. The frontend proxies `/api/` requests to the
backend on port 8000, so keep both processes running.

### Running with Docker Compose

After preparing the data, run the following command.

```bash
docker compose up --build -d --wait
```

Use `docker compose down` to stop the app and `docker compose logs -f` to
follow the logs. User data persists in the `backend_data` volume.

## Backend and data storage

The frontend is available at http://localhost:5173. Compose builds both
applications, and the frontend proxies requests under `/api/` to the backend.
Swagger is available at http://localhost:8000/docs, ReDoc at
http://localhost:8000/redoc, and the OpenAPI schema at
http://localhost:8000/openapi.json.

`POST /api/v1/routes/plan` uses the OSM pedestrian network for all of Kraków
and takes needs from the user's profile into account. Build the graph before
starting the app. See [city routing](docs/city-routing.md).
The planner also supports public transport using current ZTP timetables,
delays, and vehicle positions, as well as driving with an option to route to
a municipal accessible parking space. See [Kraków transport and parking](docs/krakow-mobility.md)
for data sources, updates, and configuration.

SQLite stores accounts, profiles, photos, reports, missions, and owner
declarations. Place search and details use the local OSM database. Needs
interpretation uses OpenAI through PydanticAI. The backend decodes uploaded
photos, strips their metadata, and limits access to the author and moderators.
Invalid input returns `422 VALIDATION_ERROR`, and malformed JSON returns
`400 INVALID_REQUEST`. Errors use the format
`{ "error": { "code", "message", "details", "request_id" } }`.
The `/` path returns `404`. The container runs the app as a non-root user.

In the shared database setup, accounts, sessions, profiles, photos, reports,
owner assignments, and change histories are stored in the same SQLite database
as OSM data. The backend adds the `backend_records` table while preserving the
existing schema and data. Photos are stored as private BLOBs after metadata
removal. Mission progress and awarded points also persist. The backend saves a
report and its photo associations in one transaction. Place search and details
provide OSM data with attribution and assess places against user requirements.

Compose creates the `backend_data` volume and initially populates it with a
copy of `data/krakow.sqlite3` from the image. Restarts, rebuilds, and
`docker compose down` preserve the data. `docker compose down -v` removes the
volume. Later changes to the host file leave the database in the volume as it
was. Stop the API before rebuilding OSM data. The importer preserves legacy
backend tables, but replacing the entire database file requires the API to be
stopped.

By default, the backend stores application records in `data/application.sqlite3`
(`DATABASE_PATH`) and the OSM catalog and facts in `data/krakow.sqlite3`
(`OSM_DATABASE_PATH`). The API opens the OSM database in read-only mode.
On first startup it copies existing application records into the new database
in one transaction. Repeating the migration leaves one copy of each record.
The originals remain in the old database. Importers continue to update the
OSM catalog independently of the application database. Set both variables
to use custom paths. Setting only `DATABASE_PATH` retains the legacy shared
database mode. To roll back, stop the API and use an earlier copy of the
shared database. Transfer any new application records separately.

Saved place summaries, facts, and assessments can contain OSM data or
derivatives even when the databases are separate. Check the provenance and
source licenses when exporting data, including for sale. Compose loads the
optional `.env` file and sets `SESSION_COOKIE_SECURE=false` for local HTTP.
Set `SESSION_COOKIE_SECURE=true` when using HTTPS. Secure cookies are enabled
by default outside Compose. Owner and moderator roles and place assignments
require a trusted administrator to grant them outside public registration.
Moderators can review reports and missions at `/review`.

After registering an account, grant it the moderator role on the server.

```bash
PYTHONPATH=src uv run python -m hackyeah.auth moderator@example.com
# Compose:
docker compose exec api python -m hackyeah.auth moderator@example.com
```

Use the email address of an existing administrator account. The command
invalidates its sessions. The review panel appears after the user signs in
again. Add `--revoke` to remove the role. The API prevents users from granting
themselves the role and moderators from approving their own missions. The
backend awards points in the same transaction as the decision, including for
automated decisions. Repeating the same decision leaves the points balance
unchanged.

To run the backend without Compose, use these commands.

```bash
docker build -t hackyeah-api .
docker run --rm -p 8000:8000 -e SESSION_COOKIE_SECURE=false \
  -v hackyeah_backend_data:/app/data hackyeah-api
```

Redeeming points for discounts, notifications, and a local government dashboard
are outside the scope of the current interface.

## Interpreting accessibility needs

`POST /api/v1/needs/interpret` accepts
`{"description": "No stairs, a place to rest every 300 m"}`.
The agent returns `constraints`, `summary`, `questions`, and
`requires_confirmation: true`. The endpoint leaves the profile and description
unsaved. Confirm the result before searching.

The backend reads `OPENAI_API_KEY` from the project's `.env` file.
Environment variables take precedence. The optional `OPENAI_MODEL` variable
selects the model. The default is `gpt-6-luna` via the Responses API. With
Docker, pass the configuration using `--env-file .env`. Compose loads `.env`
automatically. A missing key or provider error returns
`503 DEPENDENCY_UNAVAILABLE`.

## Checks

```bash
uv run --group data ruff check src scripts tests
uv run pyright
PYTHONPATH=src uv run --group data python -m unittest discover -s tests
```

## Route data without a database

```bash
uv sync --group data
PYTHONPATH=src uv run python -m hackyeah.route_data
# Refresh the OSM extract from BBBike:
PYTHONPATH=src uv run python -m hackyeah.route_data --download
```

The export creates `data/routes/network.geojsonl` and a data coverage manifest.
The API models facts and constraints for stairs, thresholds, curbs, ramps,
surfaces, and lighting. Missing data remains unknown. The export is independent
of the route planning prototype. See the [route data documentation](docs/dane-tras.md).

## Kraków place database from OSM

Use these commands to import OSM data into the SQLite file used by the backend.

```bash
uv sync --group data
uv run --group data python -m scripts.download_osm
uv run --group data python -m scripts.build_places_db
uv run --group data python -m scripts.report_places
```

The commands generate `data/krakow.sqlite3` and coverage reports. Subsequent
downloads use the cache. To refresh it, run
`python -m scripts.download_osm --refresh`. See the [OSM database documentation](docs/osm-data.md)
for instructions, import rules, and supplementary sources, and the
[coverage report](docs/osm-coverage.md) for field-level coverage.

## Citywide pedestrian routing

The planner uses the full Małopolska extract and Kraków's administrative
boundary. Start and end points can come from the place catalog or from
coordinates selected on the map. A* minimizes travel time and the obstacles
identified in the profile. The planner excludes known impassable segments and
excludes stairs when step-free access is required. Results show any remaining
constraint violations and data gaps.

```bash
uv sync --group data
PYTHONPATH=src uv run --group data python -m scripts.build_route_graph
```

The command creates `data/routes/city.sqlite3`. Set `ROUTE_GRAPH_PATH` to use
a different location. To use a saved `profile_id`, sign in to the account that
owns it. Anonymous users can pass confirmed `constraints`.

```bash
curl -X POST http://localhost:8000/api/v1/routes/plan \
  -H 'Content-Type: application/json' \
  -d '{"origin":{"lat":50.0617,"lon":19.9373},"destination":{"lat":50.072,"lon":20.037},"constraints":{"max_steps":0,"max_threshold_cm":null,"max_slope_percent":null,"min_entrance_width_cm":null,"max_distance_without_rest_m":null,"require_step_free_access":true,"require_accessible_toilet":null,"allowed_surfaces":null}}'
```

See the [city routing documentation](docs/city-routing.md) for import details,
weights, uncertainty assessments, tests, and limitations. The small graph in
`routing.py` serves only as an earlier example and a test fixture.

## Updating SQLite with one command

```bash
# Quick update: add only missing roadworks from the local copy:
PYTHONPATH=src uv run --group data python -m scripts.update_database --missing-only
# Refresh all sources and rebuild the database:
PYTHONPATH=src uv run --group data python -m scripts.update_database
```

The full update downloads OSM data, runs the ZDMK scraper, imports places and
roadworks, and generates a coverage report. It publishes the database after
all steps and checks pass and keeps the previous copy in
`data/krakow.previous.sqlite3`. Use `--cached-osm` to reuse OSM files.

The planner fetches weather live for every request that returns a route,
without persisting it in SQLite or a file. The response includes `weather`
and segment-level risk indicators. If the weather request fails, the response
includes a warning and `weather=null`. See the
[time-sensitive data documentation](docs/dane-czasowe.md).

## Frontend

The responsive React and TypeScript interface lives in the
[frontend directory](frontend/README.md). Place search, place details, route
planning, and profiles use the API.

```bash
cd frontend
npm ci
npm run dev
```

The frontend requires Node.js >=22.12 and is available at http://localhost:5173.

## Enriching place information from websites

OSM includes website addresses, phone numbers, opening hours, operators, and
access restrictions. You can fetch additional public metadata from the listed
websites and import it directly into SQLite.

```bash
PYTHONPATH=src uv run python -m scripts.scrape_public_places
PYTHONPATH=src uv run python -m scripts.scrape_place_websites
PYTHONPATH=src uv run python -m scripts.scrape_place_photos
```

The scraper reads page titles, descriptions, and Schema.org JSON-LD. It limits
downloads to 1 MB per page, applies a timeout, pauses between sites, and rejects
private network addresses. It stores the data in `place_web_data` with the
source URL and retrieval time. The page description is attributed to its
source and does not verify accessibility. Details are available via
`GET /api/v1/places/{id}`.

The scrapers update SQLite automatically. Public data imports include MSIP,
the Kraków Library public information bulletin (BIP), and Wikidata. Place
details display Wikimedia Commons photos with author and license information.
Use `--snapshot-only` to skip importing records. The full
`scripts.update_database` process also includes these sources. See the
[place and photo enrichment documentation](docs/place-enrichment.md) for
results, commands, matching rules, and Google Places options.

## Automated verification of report photos

On upload, the backend checks the format, strips metadata, saves a private
working file, and immediately returns `201` with status `processing`. A
background job runs the local
[Grounding DINO Tiny detector](https://huggingface.co/IDEA-Research/grounding-dino-tiny).
It covers detected bounding boxes for people, faces, license plates,
documents, screens, and text with a solid color. It treats text as potentially
personal data and masks it without reading it. After applying EXIF
orientation, it preserves all pixels outside the boxes and saves the result
as a lossless PNG without metadata.

Set `PHOTO_PRIVACY_MODEL` to use a compatible model or a local directory.
The model downloads its weights on the first upload. Photos stay on the
server. If the detector fails, the backend marks the photo as `rejected`,
deletes the private working file, and marks the report analysis as `failed`.
The preview becomes available when the status is `ready`. The detector can
miss objects, so some personal data may remain visible.

The backend automatically verifies reports containing photos and
`observations` in the background after creation or editing. The local
[SmolVLM-256M-Instruct model](https://huggingface.co/HuggingFaceTB/SmolVLM-256M-Instruct)
receives the photos and a prompt with the metric's name and type. The prompt
omits the user's value and description. Inference runs on CPU only (PyTorch
float32 with eager attention) and requires no API key. `uv sync` installs the
CPU build of PyTorch, and Docker uses the same dependencies.

The backend downloads the model from Hugging Face on first use and then
caches it. Set `REPORT_VLM_MODEL` to use a compatible model or a local model
directory. `HF_HOME` changes the cache location, and `HF_HUB_OFFLINE=1`
allows offline use with previously downloaded weights. `REPORT_VLM_THREADS`
sets the number of CPU threads (4 by default). The first report takes longer
while the backend downloads and loads the model.

Photos stay on the server. A supervised analysis process loads the model once
and runs jobs sequentially. `PHOTO_ANALYSIS_TIMEOUT_SECONDS` sets a hard
timeout per stage (120 seconds by default, with a range of 1 to 600 seconds).
Anonymization and description run in one stage, and metric verification runs
in a second stage. If the process hangs, the supervisor terminates it and
restarts it for the next job. A timeout sets `ai_status=failed`. The mission
shows an error and lets the user submit a new photo. Incomplete analysis
earns no points. Metric verification can still run if description alone
fails. SQLite stores the queue state so processing resumes after a restart.
The current worker is designed for one API process. The mission view and
previews refresh their status every 3 seconds.

If **all** values match, the report gets `status=accepted`. A mismatch or
unreadable value (`null`, including malformed responses) gives
`status=rejected`. Numeric comparisons are exact, with no tolerance.
`3` and `3.0` represent the same value. The verification result is recorded
in `ai_status=completed`, `ai_proposals`, and `review_comment`. Proposals
have `confidence_percent=0` because the model provides no calibrated
confidence score. Dimensional metrics require a visible scale or measurement
in the photo.

If the photo or metrics are missing, the report remains `pending` with
`not_requested`. If the model fails, it remains `pending` with `failed`,
and the user can resubmit a photo through the mission. An automated decision
also updates the mission and points. Editing a regular report reruns
verification. The small vision-language model can misread photos, so a match
alone cannot establish that the physical measurement is correct.
