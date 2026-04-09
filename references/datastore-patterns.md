# Datastore Patterns

## Check Namespace Existence

```js
// useDatastoreNamespace.js
import { useEffect, useState } from 'react'
import { useDataEngine } from '@dhis2/app-runtime'

export function useDatastoreNamespace(namespace) {
    const engine = useDataEngine()
    const [state, setState] = useState({ exists: false, loading: true, error: null })

    useEffect(() => {
        let cancelled = false
        engine.query({ namespaces: { resource: 'dataStore' } })
            .then(({ namespaces }) => {
                if (cancelled) return
                setState({ exists: Array.isArray(namespaces) && namespaces.includes(namespace), loading: false, error: null })
            })
            .catch(err => {
                if (cancelled) return
                setState({ exists: false, loading: false, error: err })
            })
        return () => { cancelled = true }
    }, [namespace]) // eslint-disable-line react-hooks/exhaustive-deps

    return state
}
```

## Per-Instance Plugin Config (usePluginConfig)

Stores plugin configuration per dashboard item instance in `dataStore/{namespace}/config-{itemKey}`.

```js
// hooks/usePluginConfig.js
import { useState, useEffect, useRef, useCallback } from 'react'
import { useDataEngine } from '@dhis2/app-runtime'

const NAMESPACE = 'trend-sketch'   // replace with your namespace

export function usePluginConfig(itemKey) {
    const engine = useDataEngine()
    const dsKey = `config-${itemKey}`
    const keyExistsRef = useRef(false)
    const [config, setConfig] = useState(null)  // null = still loading
    const [loading, setLoading] = useState(true)

    useEffect(() => {
        let cancelled = false
        engine.query({ data: { resource: `dataStore/${NAMESPACE}/${dsKey}` } })
            .then(({ data }) => {
                if (cancelled) return
                keyExistsRef.current = true
                setConfig(data)
                setLoading(false)
            })
            .catch(err => {
                if (cancelled) return
                const is404 = err?.details?.httpStatusCode === 404 || err?.message?.includes('404')
                if (is404) {
                    keyExistsRef.current = false
                    setConfig(null)
                }
                setLoading(false)
            })
        return () => { cancelled = true }
    }, []) // eslint-disable-line react-hooks/exhaustive-deps

    const saveConfig = useCallback(async (newConfig) => {
        const mutation = keyExistsRef.current
            ? { type: 'update', resource: `dataStore/${NAMESPACE}/${dsKey}`, data: newConfig }
            : { type: 'create', resource: `dataStore/${NAMESPACE}/${dsKey}`, data: newConfig }
        await engine.mutate(mutation)
        keyExistsRef.current = true
    }, [engine, dsKey]) // eslint-disable-line react-hooks/exhaustive-deps

    return { config, loading, saveConfig }
}
```

### Using usePluginConfig in Plugin.jsx

```js
const { config, loading: configLoading, saveConfig } = usePluginConfig(dashboardItemId ?? 'dev')

// Apply loaded config once available
useEffect(() => {
    if (configLoading || !config) return
    if (config.selectedVizId) setSelectedVizId(config.selectedVizId)
    if (config.hiddenPeriods != null) setHiddenPeriods(config.hiddenPeriods)
    if (config.saveEstimates != null) setSaveEstimates(config.saveEstimates)
}, [configLoading]) // eslint-disable-line react-hooks/exhaustive-deps

// Save on every change
function handleVizChange(vizId) {
    setSelectedVizId(vizId)
    setHiddenPeriods(3)
    saveConfig({ selectedVizId: vizId, hiddenPeriods: 3, saveEstimates })
}
```

Config shape:
```json
{ "selectedVizId": "NxyEVic2BOh", "hiddenPeriods": 3, "saveEstimates": true }
```

## Append User Data to a Datastore Key (useSaveEstimate pattern)

For collecting multiple user entries under a shared key (e.g., estimates from different users):

```js
// Read existing, snapshot priors, append new entry, write back
async function saveEstimate(contextKey, data) {
    // 1. Try to read existing
    let existing = { users: [] }
    let keyExists = false
    try {
        const resp = await engine.query({ data: { resource: `dataStore/${NAMESPACE}/${contextKey}` } })
        existing = resp.data
        keyExists = true
    } catch (err) {
        const is404 = err?.details?.httpStatusCode === 404 || err?.message?.includes('404')
        if (!is404) throw err
    }

    // 2. Build updated structure
    const priorEntries = existing.users || []
    const newEntry = { user, userid, date, inverseEuclidean, data }
    const updated = { users: [...priorEntries, newEntry] }

    // 3. Create or update
    const mutation = keyExists
        ? { type: 'update', resource: `dataStore/${NAMESPACE}/${contextKey}`, data: updated }
        : { type: 'create', resource: `dataStore/${NAMESPACE}/${contextKey}`, data: updated }
    await engine.mutate(mutation)

    return priorEntries  // return snapshot of entries before this one
}
```

Data structure for multi-user estimates:
```json
{
  "users": [
    {
      "user": "john_doe",
      "userid": "abc123",
      "date": "2026-02-24",
      "inverseEuclidean": 0.91,
      "data": [
        { "period": "202501", "value": 100 },
        { "period": "202502", "value": 150 }
      ]
    }
  ]
}
```

## Context Key Construction

For a key that uniquely identifies a specific question/scope across users:

```js
// vizId_ouId_firstHiddenPeriod_lastHiddenPeriod
const contextKey = `${vizId}_${ouId}_${hiddenPeriods[0].id}_${hiddenPeriods[hiddenPeriods.length - 1].id}`
```

## 404 Handling -- Standard Pattern

```js
try {
    const { data } = await engine.query({ data: { resource: `dataStore/${NS}/${key}` } })
    // key exists, use data
} catch (err) {
    const is404 = err?.details?.httpStatusCode === 404 || err?.message?.includes('404')
    if (is404) {
        // key doesn't exist yet -- initialize with defaults
    } else {
        throw err  // re-throw unexpected errors
    }
}
```

## Registering a Namespace

In `d2.config.js`:

```js
module.exports = {
    type: 'app',
    entryPoints: { plugin: './src/Plugin.jsx' },
    dataStoreNamespace: 'trend-sketch',  // required for datastore write access
}
```
