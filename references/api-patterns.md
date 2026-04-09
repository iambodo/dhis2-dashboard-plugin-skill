# DHIS2 API Patterns for Dashboard Plugins

## Declarative Queries (useDataQuery)

Best for simple, on-mount fetches with no async chaining:

```js
import { useDataQuery } from '@dhis2/app-runtime'

const query = {
    visualizations: {
        resource: 'visualizations',
        params: {
            fields: 'id,displayName,type,columns[dimension,items[id]],rows[dimension,items[id]],filters[dimension,items[id]]',
            paging: false,
        },
    },
}

function MyComponent() {
    const { data, loading, error } = useDataQuery(query)
    // data.visualizations.visualizations => array
}
```

## Imperative Queries (useDataEngine)

Best for conditional fetches, sequential async chains, or queries triggered by user actions:

```js
import { useDataEngine } from '@dhis2/app-runtime'

export function useMyHook() {
    const engine = useDataEngine()

    useEffect(() => {
        let cancelled = false
        engine.query({ foo: { resource: 'someResource' } })
            .then(({ foo }) => {
                if (cancelled) return
                // use foo
            })
            .catch(err => { if (!cancelled) console.error(err) })
        return () => { cancelled = true }
    }, [dependency])
}
```

## Mutations (create / update / delete)

```js
// Create (POST)
await engine.mutate({
    type: 'create',
    resource: 'dataStore/my-namespace/my-key',
    data: { key: 'value' },
})

// Update (PUT)
await engine.mutate({
    type: 'update',
    resource: 'dataStore/my-namespace/my-key',
    data: { key: 'updated-value' },
})

// Delete
await engine.mutate({
    type: 'delete',
    resource: 'dataStore/my-namespace/my-key',
})
```

## Visualizations API

Fetch a single visualization's config:

```js
engine.query({
    visualization: {
        resource: `visualizations/${vizId}`,
        params: {
            fields: [
                'id',
                'displayName',
                'rangeAxisMinValue',
                'rangeAxisMaxValue',
                'columns[dimension,items[id,displayName]]',
                'rows[dimension,items[id,displayName]]',
                'filters[dimension,items[id,displayName]]',
            ].join(','),
        },
    },
})
```

Dimension layout conventions:
- `columns` + `rows` = series (x-axis) dimensions
- `filters` = filter dimensions (org unit often here)
- `dimension === 'pe'` = periods
- `dimension === 'dx'` = data elements / indicators
- `dimension === 'ou'` = org units

## Analytics API

Two-step pattern: fetch viz config to get dimension IDs, then fetch analytics:

```js
// Step 1: get dims from visualization config
const { visualization } = await engine.query({
    visualization: { resource: `visualizations/${vizId}`, params: { fields: VIZ_FIELDS } },
})

// Extract dimensions
const peDim = [...visualization.columns, ...visualization.rows].find(d => d.dimension === 'pe')
const dxDim = [...visualization.columns, ...visualization.rows, ...visualization.filters].find(d => d.dimension === 'dx')
const ouDim = visualization.filters.find(d => d.dimension === 'ou')

// Step 2: fetch analytics values
const { analytics } = await engine.query({
    analytics: {
        resource: `analytics?dimension=dx:${dxId}&dimension=pe:${periodIds.join(';')}&filter=ou:${ouId}&skipMeta=false`,
    },
})

// Parse response
const headers = analytics.headers   // [{ name: 'dx' }, { name: 'pe' }, { name: 'value' }, ...]
const rows    = analytics.rows      // [['dxId', 'periodId', 'value'], ...]
const metaData = analytics.metaData

// IMPORTANT: use metaData.dimensions.pe for resolved period order
// (relative periods like LAST_12_MONTHS are resolved to actual IDs here)
const resolvedPeriodIds = metaData.dimensions?.pe ?? orderedPeriodIdsFromVizConfig

// Build value map
const peIdx    = headers.findIndex(h => h.name === 'pe')
const valueIdx = headers.findIndex(h => h.name === 'value')
const valueMap = {}
rows.forEach(row => { valueMap[row[peIdx]] = parseFloat(row[valueIdx]) })

// Org unit display name
const ouName = metaData.items?.[ouId]?.name
```

## Current User

```js
const { me } = await engine.query({
    me: { resource: 'me', params: { fields: 'id,username' } },
})
const { id: userId, username } = me
```

## Filtering Visualizations

When building a viz selector, filter in JavaScript after fetching all visualizations:

```js
visualizations.filter(viz => {
    if (viz.type !== 'LINE') return false

    // Count periods in columns/rows (series axis)
    const seriesDims = [...(viz.columns || []), ...(viz.rows || [])]
    const peDim = seriesDims.find(d => d.dimension === 'pe')
    const periodCount = peDim?.items?.length ?? 0
    if (periodCount < 3 || periodCount > 12) return false

    // Exactly 1 data element
    const allDims = [...(viz.columns || []), ...(viz.rows || []), ...(viz.filters || [])]
    const dxDim = allDims.find(d => d.dimension === 'dx')
    if (!dxDim || dxDim.items?.length !== 1) return false

    // Exactly 1 org unit in filters
    const ouDim = (viz.filters || []).find(d => d.dimension === 'ou')
    if (!ouDim || ouDim.items?.length !== 1) return false

    return true
})
```

## Relative Period Resolution

Relative period IDs (e.g., `LAST_6_MONTHS`, `THIS_YEAR`) from the visualization config
are NOT resolved by the visualization API. They are resolved by the analytics API.

Always use `analytics.metaData.dimensions.pe` for the actual period IDs and their order.

## Period Label Formatting

Format DHIS2 period IDs into human-readable labels:

```js
// 202501 => "Jan 2025", 2025Q1 => "Q1 2025", 2025 => "2025"
function formatPeriodId(id) {
    if (/^\d{4}$/.test(id)) return id                        // year
    if (/^\d{4}Q\d$/.test(id)) {                             // quarter
        const [year, q] = id.split('Q')
        return `Q${q} ${year}`
    }
    if (/^\d{6}$/.test(id)) {                                // month
        const year = id.slice(0, 4)
        const month = parseInt(id.slice(4, 6), 10)
        return new Date(year, month - 1).toLocaleString('default', { month: 'short', year: 'numeric' })
    }
    if (/^\d{4}W\d+$/.test(id)) {                           // week
        const [year, week] = id.split('W')
        return `W${week} ${year}`
    }
    return id
}
```
