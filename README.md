# Structured Itinerary Map

Structured Itinerary Map turns validated travel data into an interactive, accessible itinerary with destinations, days, contextual points of interest, transport routes, stay areas, notes, filters, and responsive map/timeline navigation.

The project provides one rendering system in three delivery modes:

| Mode | Best for | Entry point |
|---|---|---|
| Browser library | Portable itinerary pages and multi-map applications | `dist/itinerary-map.v1.js` and `<itinerary-map>` |
| Copilot canvas | Agent-driven exploration inside a project session | `.github/extensions/structured-itinerary-map/` |
| Static exporter | Validated deployment folders or generated one-HTML consumers | `scripts/export-map.mjs` |

All modes share the versioned itinerary contract, semantic validator, renderer, view-model helpers, MapLibre 6.9.0 integration, and OpenFreeMap basemap styles.

## Trip-planning skill

The project-scoped `plan-trip` Agent Skill turns requests such as “plan my trip,” “turn this trip into an itinerary,” and “update my itinerary” into the canonical map-ready document. It distinguishes booked anchors from preferences, selectively verifies current facts that affect feasibility, and presents a concise day-by-day proposal before changing files.

For updates, the skill reassesses the whole trip, rebalances affected days, and shows a full revised day-by-day proposal with material changes highlighted. It keeps unaffected decisions and booked anchors intact rather than patching events in isolation. The approval gate is strict: the skill does not write JSON or open a map until the user explicitly approves the draft and its output path. After approval it writes to the approved project-relative path, preserves stable IDs and booked decisions during updates, validates the file, and previews the map if the target repository has the `structured-itinerary-map` canvas.

To use the skill in another repository, copy `.github/skills/plan-trip/` into that repository's skill directory. It uses canonical schema version 1.0, but does not require the target repository to have this project's scripts, schema, npm dependencies, or canvas. Keep a separate tooling checkout outside the target repository. At the start of each trip request, clone it if absent, or refresh a clean existing checkout to the latest `origin/main`:

```text
git clone https://github.com/j03wang/trip-planner.git "<tooling-checkout>"
git -C "<tooling-checkout>" fetch origin main
git -C "<tooling-checkout>" checkout --detach origin/main
git -C "<tooling-checkout>" rev-parse HEAD
```

Only clone if the checkout does not exist, and check for local changes before updating it. Reuse the checkout across repositories; Node.js 24, Git, and network access to fetch the latest tooling are required, but no `npm install` is needed for validation or static map export. From the target repository root, run:

```text
node "<skill-directory>/scripts/validate.mjs" "<tooling-checkout>" "<project-relative-output-path>"
```

The wrapper fetches `origin/main` and refuses to validate if the checkout fell behind during planning. Refresh the checkout and recheck the contract before continuing, so the final document is never silently validated against a different version. The tooling path must identify the checkout root; Windows short-path and casing aliases are supported. It validates paths against the **target** repository and uses the same checkout for optional static map export when the target repository does not have the canvas. Do not copy the checkout into the target repository or assume a canvas exists there.

For **new** trip JSON, the skill follows an explicit path or the target repository's output instructions and naming conventions, including `AGENTS.md` templates such as `trips/<trip-id>/itinerary.json`. If neither supplies a path, it asks before approval; updates remain at their existing paths. Alternatively, to configure a default in the GitHub Copilot app, add a `plan-trip` instruction to `.github/github-app.yml` in the target repository (preserve any existing instructions):

```yaml
instructions: |
  For plan-trip, write new itinerary JSON under travel-plans/.
```

Replace `travel-plans/` with your desired project-relative directory and review and accept the repository configuration in the app before using it. This uses the app's supported `instructions` field, not a custom configuration key. The selected path must be inside the project and end in lowercase `.json`. This repository leaves the default unset.

Validate any itinerary directly:

```powershell
npm run validate:itinerary -- "<project-relative-output-path>"
```

The command uses the exact canonical JSON Schema and semantic validator, enforces the 1 MiB limit and project-contained path rules, prints actionable errors, and exits nonzero on failure. Add `--json` for machine-readable output. See [the skill instructions](.github/skills/plan-trip/SKILL.md) and [workflow examples](.github/skills/plan-trip/references/scenarios.md).

### On-demand pre-trip guide

Ask `plan-trip` to "make a pre-trip guide", "refresh my guide", or "make a packing list for this trip". It reads the entire existing itinerary and creates a separate Markdown readiness companion tailored to activities, destination conditions, baggage/laundry assumptions, and traveler needs. A full guide includes packing and pre-departure checklists, weather context, local etiquette, relevant precautions, and compact arrival and emergency information. Narrow requests stay within the requested scope.

Guide generation and refresh are **explicitly requested**, not automatically created or offered with itinerary updates. The skill follows the target repository's guide-specific output conventions or asks for a Markdown path, then presents the draft and obtains separate approval before writing. Guide-only work does not change itinerary JSON, install or refresh canonical tooling, run the JSON validator, or open a map. Requested refreshes reassess the whole guide while preserving applicable user notes and completed tasks. Current facts have dated sources, and distant trips use seasonal expectations rather than invented forecasts. See [the guide workflow](.github/skills/plan-trip/references/pre-trip-guide.md).

## Features

- Destination, day, category, and stay-area controls
- Independent Flight and Transfer controls and category-colored routes for schema 1.0 transport legs
- Active, selected, and contextual markers without implicit filter navigation
- Transport routes, including antimeridian-safe multi-line geometry
- Recommended stay-area polygons
- Desktop, embedded, and mobile layouts driven by component width
- System light/dark themes, keyboard navigation, reduced-motion support, and accessible diagnostics
- Hash-based focus synchronization as an explicit per-component option
- Strict JSON Schema and semantic validation with actionable errors
- Map-independent timeline and controls when WebGL or map resources are unavailable

Destination and Day are explicit filters. Only the Destination selector changes
the destination; only the Day selector or a visible day heading changes the day.
Selecting an activity, transport leg, marker, or route highlights and frames that
map content without changing either filter. **Overview** explicitly clears both
filters and returns to the trip-wide view.

Transport route color identifies the structural type: Flight uses the resolved
`categoryStyles.flight` color and Transfer uses `categoryStyles.transfer`.
Line width, opacity, and pattern independently distinguish booked, planned,
optional, tentative, and cancelled status; cards retain text status badges.

## Recommended usage

Create one static HTML document containing a validated itinerary, reference the versioned browser library, and connect the data with `data-source`.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Weekend in Singapore</title>
  <style>
    html, body { height: 100%; margin: 0; }
    itinerary-map { display: block; height: 100%; min-height: 420px; }
  </style>
  <script
    defer
    src="./dist/itinerary-map.v1.js"
    integrity="sha384-Q/FzKE1ea9uKoGDG+fUa3mqFWvpnBEHyA8MwpsWPODnjda8DRi4bNNrVd0NMCAY8"
    crossorigin="anonymous"></script>
</head>
<body>
  <itinerary-map data-source="trip-data"></itinerary-map>
  <script id="trip-data" type="application/json">
  {
    "schemaVersion": "1.0",
    "trip": {
      "id": "singapore-weekend",
      "title": "Weekend in Singapore",
      "startDate": "2026-12-11",
      "endDate": "2026-12-11"
    },
    "locations": [
      {
        "id": "singapore",
        "name": "Singapore",
        "country": "Singapore",
        "timezone": "Asia/Singapore",
        "coordinates": { "latitude": 1.3, "longitude": 103.86 }
      }
    ],
    "places": [
      {
        "id": "marina-bay",
        "name": "Marina Bay",
        "locationId": "singapore",
        "coordinates": { "latitude": 1.2868, "longitude": 103.8545 },
        "category": "architecture"
      }
    ],
    "days": [
      {
        "id": "singapore-waterfront",
        "date": "2026-12-11",
        "title": "Waterfront evening",
        "locationIds": ["singapore"],
        "activities": [
          {
            "id": "marina-bay-walk",
            "name": "Marina Bay walk",
            "kind": "activity",
            "placeId": "marina-bay",
            "category": "architecture",
            "energy": "low",
            "startTime": "18:00"
          }
        ]
      }
    ]
  }
  </script>
</body>
</html>
```

Serve the page over static HTTP. The library is distributed by this repository; no production CDN URL is published. For another host, replace `src` with a version-pinned HTTPS URL and replace the SRI value with the hash for that exact file.

JSON inside an HTML script element must be produced with a safe serializer: replace `<` with `\u003c`, U+2028 with `\u2028`, and U+2029 with `\u2029`. Do not interpolate untrusted strings into HTML. The exporter applies these rules automatically.

## Browser component API

### Attributes

| Attribute | Meaning |
|---|---|
| `data-source="id"` | Reads JSON from a document-level `<script type="application/json" id="id">`. |
| `style-nonce="value"` | Applies a CSP nonce to styles created inside the shadow root. |
| `sync-hash="namespace"` | Synchronizes focus through `namespace.location` and `namespace.day` hash parameters. |

Omitting `sync-hash` disables hash parsing, listeners, and history writes. An empty attribute derives its namespace from the component `id`, with `itinerary` as the fallback. Distinct namespaces isolate multiple maps. Components sharing a namespace intentionally share focus and use the latest valid update.

### Properties and methods

```js
const map = document.querySelector("itinerary-map");
map.itinerary = itineraryObject; // overrides data-source
map.reload();                    // reparses, revalidates, and rerenders

const version = customElements.get("itinerary-map").version; // "1.0.0"
```

An `itinerary` property assigned before the library defines the element is recovered at definition time. Attribute and property updates are coalesced into one effective render. Disconnected components defer work until reconnection.

### Events

| Event | `detail` |
|---|---|
| `itinerary-map-ready` | `{ schemaVersion, tripId }` |
| `itinerary-map-error` | `{ code, message, errors }` |

Events bubble and cross the shadow boundary. Multiple components keep DOM, map, focus, listeners, and lifecycle state isolated.

See [Browser library guide](docs/browser-library.md) for loading order, CSP, sizing, lifecycle, hosting, accessibility, and failure behavior.

## Copilot canvas

The project extension declares the `structured-itinerary-map` canvas. Its open input uses a stable `documentId` plus exactly one itinerary source:

```json
{
  "documentId": "asia-sample",
  "itineraryPath": "examples/sample-itinerary.json",
  "initialFocus": {
    "locationId": "singapore",
    "dayId": "singapore-waterfront"
  }
}
```

`documentId` identifies the itinerary document; the host-provided `instanceId` identifies a panel. The canvas also accepts an inline `itinerary` object. Agent-facing actions are `get_summary` and `set_focus`.

Each canvas instance uses a tokenized HTTP server bound to `127.0.0.1`. It validates Host and Origin headers and synchronizes focus through HTTP and Server-Sent Events.

## Static export

Generate a self-contained deployment folder:

```powershell
node scripts\export-map.mjs examples\sample-itinerary.json .test-work\sample-map
```

Generate one HTML itinerary that references the repository library:

```powershell
node scripts\export-map.mjs examples\sample-itinerary.json .test-work\sample.html `
  --library-url ../dist/itinerary-map.v1.js
```

Generate one HTML itinerary that references an HTTPS-hosted library:

```powershell
node scripts\export-map.mjs examples\sample-itinerary.json .test-work\sample.html `
  --library-url https://your-host.example/assets/itinerary-map.v1.js `
  --integrity (Get-Content dist\itinerary-map.v1.sri)
```

`your-host.example` is a placeholder. The integrity value must match the bytes served at the chosen URL. See [Standalone export guide](docs/standalone-export.md) for overwrite safety, nested hosting, output files, validation errors, and deployment.

## Development

Node.js 24 is required.

```powershell
npm ci
npm run build
npm test
npm run validate:itinerary -- examples\sample-itinerary.json
npm run build:check
npm run check
```

- `npm run build` generates the browser bundle, local MapLibre assets, SRI file, licenses, example page, and generated documentation fragments.
- `npm test` runs the Node test suite.
- `npm run build:check` proves generated artifacts match source and exact-byte SRI output.
- `npm run check` checks JavaScript syntax, parses project JSON and documentation JSON fences, and checks generated artifacts.

Preview an export with a static HTTP server:

```powershell
npx --yes serve@14.2.5 .test-work\sample-map --listen 8000
```

Open `http://127.0.0.1:8000`. Stop the server with `Ctrl+C`.

## Architecture

| Layer | Responsibility |
|---|---|
| `itinerary.schema.json` | Canonical structural contract with `urn:trip-planner:itinerary:1.0` identity |
| `validation.mjs` | Cross-reference, date, timezone, geometry, and transport semantics |
| `renderer.mjs` and shared helpers | Full-page and component markup, styles, marker state, routes, and map lifecycle |
| `runtime-adapters.mjs` | Canvas focus synchronization and optional browser hash synchronization |
| `browser-component.mjs` | Shadow-DOM custom element API and component lifecycle |
| `extension.mjs` | Copilot canvas registration and loopback runtime wiring |
| `export-map.mjs` | Validated folder and one-HTML generation |

MapLibre 6.9.0 and its worker are bundled locally. OpenFreeMap supplies styles, vector tiles, glyphs, and sprites over the network. Itinerary JSON is processed locally and is not sent to OpenFreeMap. OpenFreeMap and OpenStreetMap attribution stays visible in map mode.

## Contract and reference

- [Itinerary contract](docs/itinerary-contract.md)
- [Canonical JSON Schema](.github/extensions/structured-itinerary-map/itinerary.schema.json)
- [Browser library guide](docs/browser-library.md)
- [Standalone export guide](docs/standalone-export.md)
- [Representative itinerary](examples/sample-itinerary.json)
- [Generated HTML example](examples/standalone.html)
- [MIT project license](LICENSE)
- [Third-party licenses](THIRD_PARTY_LICENSES.md)

## License

Structured Itinerary Map source and the distributable browser library are available under the [MIT License](LICENSE). The generated `dist/itinerary-map.v1.LICENSES.txt` includes the project license and bundled MapLibre GL JS license. Static-folder exports include both that combined notice and a root `LICENSE` file. OpenFreeMap/OpenStreetMap attribution stays visible in the map.

## Operational limits

- Every mappable location and place requires coordinates; the project performs no geocoding.
- OpenFreeMap basemaps require network access. The timeline and controls continue to operate when map resources fail.
- `file://` behavior varies by browser; static HTTP is the supported preview and deployment path.
- The planning skill requires explicit approval before it writes or updates an itinerary.
- The repository does not publish a hosted browser-library CDN.
