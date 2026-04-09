---
name: dhis2-dashboard-plugin
description: >
  Build, extend, and debug DHIS2 dashboard plugins using the DHIS2 App Platform
  (@dhis2/cli-app-scripts), @dhis2/app-runtime data engine, and @dhis2/ui component
  library. Use when the user invokes /dashboard-plugin, asks to build a new DHIS2
  dashboard plugin, add features to an existing one, work with the DHIS2 datastore,
  query analytics or visualizations API, or handle dashboardMode (edit/view/print)
  lifecycle. Also covers D3-based custom charting, plugin config persistence, and
  datastore read/write patterns.
---

# DHIS2 Dashboard Plugin Skill

## Project Structure

A dashboard plugin is a standalone DHIS2 app whose entry point is `src/Plugin.jsx`,
receiving `dashboardItemId` and `dashboardMode` props from the host dashboard.

```
my-plugin/
  d2.config.js          # type: "app", entryPoints.plugin = "./src/Plugin.jsx"
  package.json          # @dhis2/cli-app-scripts, @dhis2/app-runtime, @dhis2/ui
  src/
    App.jsx             # Wraps Plugin with D2Shim / DataProvider
    Plugin.jsx          # Receives dashboardItemId, dashboardMode props
    components/         # React components (use @dhis2/ui primitives)
    hooks/              # Custom hooks (useDataEngine wrappers)
    utils/              # Pure helpers (period formatting, math)
```

## Key Props: dashboardMode and dashboardItemId

```js
function Plugin({ dashboardItemId, dashboardMode }) {
  const noContext = dashboardMode == null   // dev mode
  const editMode  = dashboardMode === 'edit'
  const viewMode  = dashboardMode === 'view'
}
```

- **Dev mode** (`dashboardMode == null`): plugin runs standalone via `yarn start`.
  Use hardcoded defaults so it renders without a real dashboard.
- **Edit mode**: dashboard editor is open. Show configuration UI.
- **View mode**: dashboard is being used. Show interactive content only.
- `dashboardItemId`: stable unique string per plugin instance on a dashboard.
  Use it to namespace any per-instance state (datastore keys, etc.).

## Data Fetching Patterns

See `references/api-patterns.md` for all query and mutation examples.

Two hooks available from `@dhis2/app-runtime`:

| Hook | Use for |
|---|---|
| `useDataQuery(query)` | Declarative, runs on mount, re-runs when params change |
| `useDataEngine()` | Imperative, call `engine.query()` / `engine.mutate()` in effects or handlers |

Prefer `useDataEngine` in custom hooks for full control over loading state,
cancellation, and sequential async calls.

## DHIS2 UI Components

Import from `@dhis2/ui`. Common components:

```js
import {
  SingleSelectField, SingleSelectOption,  // dropdowns
  Switch,          // toggle: onChange({ checked }) => ...
  Button,          // primary, secondary, destructive
  CircularLoader,  // loading spinner
  NoticeBox,       // error / info banners
} from '@dhis2/ui'
```

Design system: https://developers.dhis2.org/design-system

## Datastore Patterns

See `references/datastore-patterns.md` for complete hook implementations.

Key rules:
- Namespace must be registered in `d2.config.js` under `dataStoreNamespace`.
- Keys are strings. Use structured names: `config-{itemId}`, `{vizId}_{ouId}_{p1}_{p2}`.
- Always handle 404 on GET (key may not exist yet).
- Track `keyExists` with a `useRef` to choose `create` vs `update` mutation.
- Check namespace existence with `GET dataStore` (returns array of namespace strings).

## Plugin Config Persistence

Store per-instance config in `dataStore/{namespace}/config-{dashboardItemId}` rather
than localStorage. Server-side storage survives incognito / cache clears, works across
devices, and is unique per plugin instance.

Use the `usePluginConfig` hook pattern from `references/datastore-patterns.md`.

## Development Mode Defaults

When `dashboardMode == null`, use hardcoded fallback values so the plugin renders locally:

```js
const [selectedVizId, setSelectedVizId] = useState(noContext ? DEFAULT_VIZ_ID : null)
const [hiddenPeriods, setHiddenPeriods] = useState(noContext ? DEFAULT_HIDDEN_PERIODS : 3)
```

Remove these defaults before a production build.

## Analytics API

See `references/api-patterns.md` for the two-step visualization + analytics query pattern.

Short form:
1. `GET visualizations/{vizId}?fields=...` -- get dimension config (dx, pe, ou)
2. `GET analytics?dimension=dx:{dxId}&dimension=pe:{periods}&filter=ou:{ouId}` -- get values

Use `metaData.dimensions.pe` from the analytics response for server-resolved period IDs
(handles relative periods like `LAST_6_MONTHS`).

## Common Pitfalls

- **Stale closures**: when calling `saveConfig(...)` in event handlers,
  reference the latest state values directly.
- **Race conditions**: always use a `cancelled` flag in `useEffect` cleanup.
- **Relative periods**: resolve period IDs from `analytics.metaData.dimensions.pe`,
  not from the visualization config (which contains relative IDs like `LAST_12_MONTHS`).
- **Multiple instances**: each plugin instance gets its own `dashboardItemId`. Never
  use a global or module-level variable for per-instance state.
- **D3 + React**: manage D3 in a `useEffect` with `svgRef`. Clear SVG contents at
  the top of the effect before re-drawing.

## Suggested Hook File Structure

```
hooks/
  useAnalyticsData.js       # Two-step viz config + analytics fetch
  useVisualizations.js      # List + filter available visualizations
  useDatastoreNamespace.js  # Check if a namespace exists
  usePluginConfig.js        # Read/write per-instance plugin config
  useSaveEstimate.js        # Append user data entries to a datastore key
```

## Adding a New Feature -- Workflow

1. Identify which mode it applies to (edit/view/both).
2. Determine if new state is needed (add to `Plugin.jsx`, pass as props).
3. If it reads DHIS2 data, add or extend a hook in `hooks/`.
4. If it writes to datastore, follow the create-vs-update pattern.
5. Use `@dhis2/ui` components for all controls.
6. If dev-mode defaults are needed, add them behind `noContext` guard.
