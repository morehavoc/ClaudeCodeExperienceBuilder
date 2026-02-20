# ArcGIS Experience Builder 1.19 — Custom Widget Development

## Project Overview

This is an ArcGIS Experience Builder Developer Edition 1.19 project for building custom widgets.
Custom widgets live in `client/your-extensions/widgets/<widget-name>/`.

## Compatibility Matrix (ExB 1.19)

- **ExB Version**: 1.19
- **ArcGIS Maps SDK for JavaScript**: 4.34
- **React**: 19
- **Node.js**: 22
- **Calcite Design System**: 3.3.3
- **TypeScript**: (bundled with ExB)

Before writing any code, verify your approach against these versions. Do NOT use APIs, hooks,
or patterns from newer or older versions of React or the JSAPI.

Official compatibility reference:
https://developers.arcgis.com/experience-builder/guide/release-versions/

### Enterprise Version Mapping

If deploying to ArcGIS Enterprise, the Enterprise version determines the ExB version:

| Enterprise Version | ExB Version | JSAPI Version | React Version |
|-------------------|-------------|---------------|---------------|
| 11.4              | 1.14        | 4.28          | 17            |
| 11.5              | 1.17        | 4.32          | 18            |
| 12.0              | 1.18        | 4.33          | 18            |

Set `exbVersion` in your manifest to match or be LESS than Enterprise's ExB version.
If building with ExB Dev 1.19 but deploying to Enterprise 11.5 (ExB 1.17), set:
```json
"exbVersion": "1.17.0"
```

## CRITICAL: Import Conventions

**This is the #1 source of errors. Getting this wrong causes "can't access property 'default', t is null" errors due to module resolution conflicts with SystemJS.**

```tsx
// ✅ CORRECT — Always import React and hooks from jimu-core
import { React, type AllWidgetProps, DataSourceComponent, Immutable, appActions } from 'jimu-core'
const { useState, useEffect, useRef, useCallback, useMemo } = React

// ❌ WRONG — NEVER import React or hooks from 'react' directly
import React from 'react'           // NEVER — causes SystemJS module resolution conflict
import { useState } from 'react'    // NEVER — same issue
```

**This applies to ALL .tsx and .ts files in the widget** — not just widget.tsx but also
custom sub-components (e.g., ItemSelector.tsx, FilterPanel.tsx), utility files, and
any file that uses React or hooks.

Other key imports:
```tsx
// Map interaction
import { JimuMapViewComponent, type JimuMapView } from 'jimu-arcgis'

// UI components
import { Button, TextInput, Modal } from 'jimu-ui'

// Settings panel layout
import { SettingSection, SettingRow, MapWidgetSelector } from 'jimu-ui/advanced/setting-components'

// Data source selectors
import { DataSourceSelector } from 'jimu-ui/advanced/data-source-selector'

// Settings props — from jimu-for-builder, NOT jimu-core
import type { AllWidgetSettingProps } from 'jimu-for-builder'

// ArcGIS JS API modules — use esri/ path, NOT @arcgis/core/
import FeatureLayer from 'esri/layers/FeatureLayer'
import Query from 'esri/rest/support/Query'
import { executeQueryJSON } from 'esri/rest/query'
```

## Widget File Structure

Every widget folder must contain at minimum:
```
client/your-extensions/widgets/my-widget/
├── manifest.json              # REQUIRED — metadata, dependencies, capabilities
├── icon.svg                   # Widget icon for the builder UI
├── config.json                # Default configuration values
├── config.ts                  # TypeScript interface for config (IMConfig)
└── src/
    ├── runtime/
    │   ├── widget.tsx         # REQUIRED — main widget component
    │   ├── components/        # (Optional) sub-components
    │   ├── utils/             # (Optional) utility functions
    │   └── translations/
    │       └── default.ts     # i18n strings
    ├── setting/
    │   └── setting.tsx        # Builder configuration panel
    └── types/                 # (Optional) custom type declarations
        └── jimu-core.d.ts     # Type stubs for better IDE/Claude Code intellisense
```

**The widget folder name MUST match the `name` field in manifest.json. No spaces.**

**ExB compiles to:** `client/dist/widgets/my-widget/dist/runtime/widget.js`

### Optional: Type Declaration Stubs

If Claude Code or your IDE struggles with jimu-core type resolution, create type stubs:

**src/types/jimu-core.d.ts:**
```typescript
declare module 'jimu-core' {
  export const React: typeof import('react')
  export type AllWidgetProps<T> = {
    id: string
    config: T
    useDataSources?: any[]
    useMapWidgetIds?: string[]
    theme: any
    intl: any
    state: any
    dispatch: any
    label?: string
    [key: string]: any
  }
  export const DataSourceComponent: any
  export const DataSourceManager: any
  export const DataSourceStatus: any
  export const Immutable: any
  export const appActions: any
  export const MessageManager: any
  export type ImmutableObject<T> = T & {
    set: (key: string, value: any) => ImmutableObject<T>
    setIn: (path: string[], value: any) => ImmutableObject<T>
  }
  export type SerializedStyles = any
  export type IMThemeVariables = any
  export function css(...args: any[]): SerializedStyles
}

declare module 'jimu-arcgis' {
  export const JimuMapViewComponent: any
  export type JimuMapView = {
    view: __esri.MapView | __esri.SceneView
    [key: string]: any
  }
}

declare module 'jimu-for-builder' {
  export type AllWidgetSettingProps<T> = {
    id: string
    config: T
    onSettingChange: (setting: any) => void
    useDataSources?: any[]
    useMapWidgetIds?: string[]
    [key: string]: any
  }
}
```

Don't configure these in tsconfig — ExB handles module resolution. These are purely
for IDE intellisense and Claude Code type awareness.

## manifest.json Template

```json
{
  "name": "my-widget",
  "label": "My Widget",
  "type": "widget",
  "version": "1.0.0",
  "exbVersion": "1.19.0",
  "author": "Dymaptic",
  "description": "Description of what this widget does",
  "copyright": "",
  "license": "Apache-2.0",
  "properties": {},
  "translatedLocales": ["en"],
  "defaultSize": {
    "width": 400,
    "height": 300
  }
}
```

### Manifest Dependency Rules — READ CAREFULLY

The `dependency` field controls which OPTIONAL Jimu modules are loaded for your widget.

**If the widget uses maps, map views, JimuMapViewComponent, or ArcGIS data types**, add:
```json
{
  "dependency": ["jimu-arcgis"]
}
```

**If the widget does NOT use maps**, omit the dependency field entirely.

**NEVER include `jimu-core` or `jimu-ui` in the dependency array.**
These are always loaded automatically. Including them causes "Unknown dependency" errors.

```json
// ❌ WRONG — causes "Unknown dependency: jimu-core" error
{ "dependency": ["jimu-core", "jimu-ui", "jimu-arcgis"] }

// ✅ CORRECT for map widgets — only include optional modules
{ "dependency": ["jimu-arcgis"] }

// ✅ CORRECT for non-map widgets — omit entirely
// (just don't include the dependency field at all)
```

**For the `properties` object:** Keep it empty `{}` or minimal. ExB auto-detects most capabilities:
- It finds your settings panel from `src/setting/setting.tsx` automatically
- It detects data source usage automatically
- Don't add explicit flags like `"hasSettingPage": true` — ExB infers these and
  over-specifying can cause conflicts

## Config Pattern

config.ts — Define the shape:
```tsx
import { type ImmutableObject } from 'jimu-core'

export interface Config {
  someProperty: string
  anotherProperty: number
}

export type IMConfig = ImmutableObject<Config>
```

config.json — Default values:
```json
{
  "someProperty": "default",
  "anotherProperty": 42
}
```

**Config objects are IMMUTABLE. Never mutate directly.**
```tsx
// ✅ CORRECT
const newConfig = props.config.set('someProperty', 'newValue')
const nested = props.config.setIn(['nested', 'path'], value)

// ❌ WRONG
props.config.someProperty = 'newValue'  // NEVER DO THIS
```

## Minimal Widget Template

```tsx
import { React, type AllWidgetProps } from 'jimu-core'
import type { IMConfig } from '../config'

const { useState, useEffect } = React

const Widget = (props: AllWidgetProps<IMConfig>) => {
  const { config, id, useDataSources, useMapWidgetIds } = props

  return (
    <div className="widget-my-widget jimu-widget" style={{ padding: '1rem', overflow: 'auto' }}>
      <p>Hello from my widget</p>
    </div>
  )
}

export default Widget
```

## Settings Panel Template

```tsx
import { React } from 'jimu-core'
import type { AllWidgetSettingProps } from 'jimu-for-builder'
import { SettingSection, SettingRow, MapWidgetSelector } from 'jimu-ui/advanced/setting-components'
import type { IMConfig } from '../config'

const Setting = (props: AllWidgetSettingProps<IMConfig>) => {
  const onPropertyChange = (name: string, value: any) => {
    props.onSettingChange({
      id: props.id,
      config: props.config.set(name, value)
    })
  }

  const onMapWidgetSelected = (useMapWidgetIds: string[]) => {
    props.onSettingChange({
      id: props.id,
      useMapWidgetIds
    })
  }

  return (
    <div className="widget-setting-my-widget">
      <SettingSection title="Map">
        <SettingRow>
          <MapWidgetSelector
            useMapWidgetIds={props.useMapWidgetIds}
            onSelect={onMapWidgetSelected}
          />
        </SettingRow>
      </SettingSection>
    </div>
  )
}

export default Setting
```

## Map Interaction Pattern

```tsx
import { React, type AllWidgetProps } from 'jimu-core'
import { JimuMapViewComponent, type JimuMapView } from 'jimu-arcgis'

const { useState, useRef, useEffect } = React

const Widget = (props: AllWidgetProps<IMConfig>) => {
  const [jimuMapView, setJimuMapView] = useState<JimuMapView>(null)
  const clickHandlerRef = useRef<any>(null)

  const onActiveViewChange = (jmv: JimuMapView) => {
    if (clickHandlerRef.current) {
      clickHandlerRef.current.remove()
    }

    setJimuMapView(jmv)

    if (jmv?.view) {
      clickHandlerRef.current = jmv.view.on('click', (event) => {
        console.log('Clicked:', event.mapPoint)
      })
    }
  }

  useEffect(() => {
    return () => {
      if (clickHandlerRef.current) {
        clickHandlerRef.current.remove()
      }
    }
  }, [])

  return (
    <div className="jimu-widget">
      {props.useMapWidgetIds?.length > 0 ? (
        <JimuMapViewComponent
          useMapWidgetId={props.useMapWidgetIds[0]}
          onActiveViewChange={onActiveViewChange}
        />
      ) : (
        <p>Please select a map widget in settings.</p>
      )}
    </div>
  )
}
```

## Data Source Patterns

### Declarative (render-prop via DataSourceComponent)
```tsx
import { React, DataSourceComponent, type AllWidgetProps } from 'jimu-core'

const Widget = (props: AllWidgetProps<IMConfig>) => {
  return (
    <div className="jimu-widget">
      {props.useDataSources?.length > 0 ? (
        <DataSourceComponent
          useDataSource={props.useDataSources[0]}
          query={{ where: '1=1', outFields: ['*'] }}
          widgetId={props.id}
        >
          {(ds) => {
            const records = ds.getRecords()
            return <div>{records.length} records loaded</div>
          }}
        </DataSourceComponent>
      ) : (
        <p>Please configure a data source in settings.</p>
      )}
    </div>
  )
}
```

### Imperative (direct access via DataSourceManager)
```tsx
import { DataSourceManager, type QueriableDataSource } from 'jimu-core'

// Get data source and its REST URL
const dsManager = DataSourceManager.getInstance()
const ds = dsManager.getDataSource(dataSourceId) as QueriableDataSource
const serviceUrl = ds.url  // REST endpoint URL

// Query it
const results = await ds.query({
  where: '1=1',
  outFields: ['*'],
  returnGeometry: false
})
```

## External Libraries

To use external libraries (d3, chart.js, etc.):

```bash
# Install in the client directory
cd client
npm install d3 --save
```

```tsx
// Import normally in your widget — ExB bundles it automatically
import * as d3 from 'd3'
```

ExB's webpack handles bundling and tree-shaking. Libraries like jimu-*, react, and
esri/* are treated as externals — everything else gets bundled into your widget.

**Do NOT try to replicate ExB's build system with custom webpack configs.
It uses SystemJS module format and external dependency management that is
extremely difficult to reproduce. Always develop inside ExB Developer Edition.**

## Development Workflow

```bash
# Start the builder — server FIRST, then client (two terminals)
cd server && npm ci && npm start     # Builder UI (check terminal output for port)
cd client && npm ci && npm start     # Webpack watcher for widget compilation

# Production build
cd client && npm run build:prod
```

**IMPORTANT**: After adding a new widget folder, renaming a widget, or editing manifest.json,
you MUST restart the client service (`npm start` in /client). Hot reload does NOT pick up
structural changes — only code changes within existing widget files.

## Development Approach

1. **Plan first.** Before writing code, produce a clear plan including: file structure,
   key components, data flow, which jimu APIs will be used, and any JSAPI classes needed.
   Get plan reviewed before coding.

2. **Build progressively.** Start with a minimal widget that just renders text. Verify it
   appears in the builder. Then add hooks (useState, useEffect). Then add type imports.
   Then add utility functions. Then add sub-components. Then add full logic. **Test each
   step — if it breaks, you know exactly what caused it.** Don't add everything at once
   and debug.

3. **Watch for JSAPI deprecations.** The ArcGIS Maps SDK for JavaScript frequently deprecates
   APIs between versions. For ExB 1.19, we are on JSAPI 4.34. Check that any JSAPI class,
   method, or property you use is not deprecated in 4.34. When in doubt, check the
   official JSAPI release notes.

4. **Build one widget at a time.** Complete and verify one widget before starting the next.
   Subsequent widgets benefit from patterns established in earlier ones.

5. **Always handle the unconfigured state.** Every widget must gracefully show a helpful
   message when data sources, map widgets, or required config are not yet set up.

6. **Test in the builder.** After making changes, verify in the ExB builder UI that:
   - The widget appears in the widget panel
   - The settings panel renders correctly
   - The widget functions in both builder and preview mode

7. **Never build outside ExB.** Don't try to replicate the ExB build system with custom
   webpack configurations. It handles SystemJS module format, external dependency management,
   and build optimization. Use ExB Developer Edition for all widget development.

## Common Errors Quick Reference

| Error | Cause | Fix |
|-------|-------|-----|
| `can't access property "default", t is null` | Importing hooks from `'react'` | Use `const { useState } = React` from jimu-core |
| `Unknown dependency: jimu-core` | `jimu-core` listed in manifest dependency array | Remove it — only `jimu-arcgis` belongs there |
| `Module not found: jimu-core/react` | Trying to import from `jimu-core/react` | Import from `jimu-core` only |
| Widget not in builder panel | Manifest error or client not restarted | Check manifest.json syntax, restart client |
| Settings panel doesn't show | Over-specified manifest properties | Use `"properties": {}` (empty), let ExB auto-detect |
| Map doesn't connect | Missing jimu-arcgis dependency | Add `"dependency": ["jimu-arcgis"]` to manifest |
| TypeScript errors on import | Extension not in tsconfig | Add folder to `client/tsconfig.json` include array |
| `__set_webpack_public_path__ is null` | Trying to build outside ExB | Always use ExB Dev Edition build system |
| 404 widget not found (Enterprise) | Widget hosted on server Portal can't reach | Host on HTTPS server with CORS enabled |

## API Type Reference (Local .d.ts Files)

When you need exact prop signatures, method types, or interface definitions for jimu
APIs, check the TypeScript declaration files already in this project. They are the
authoritative source for what's available.

Look in these locations (check which exists — structure varies by ExB version):
- `client/jimu-core/lib/types/` or `client/node_modules/jimu-core/`
- `client/jimu-arcgis/lib/types/` or `client/node_modules/jimu-arcgis/`
- `client/jimu-ui/lib/types/` or `client/node_modules/jimu-ui/`
- `client/jimu-for-builder/lib/types/` or `client/node_modules/jimu-for-builder/`

These `.d.ts` files contain every interface, type, and prop definition. Use them to
verify component props, check available methods, and confirm import paths before writing
code. This is faster and more reliable than guessing.

## Project Documentation

See `docs/CustomWidgetDeveloperGuide.md` for comprehensive Jimu framework patterns,
code examples, and ExB widget development conventions. **Read this file before starting
any new widget.** It contains full working examples for data source components, map
integration, settings panels, theming, inter-widget communication, error handling,
and performance optimization.

If a `samples/` directory exists, it contains the official Esri sample widgets repo
with 40+ working widget examples. Reference these for patterns not covered in the guide.

## Reference Resources

- Official docs: https://developers.arcgis.com/experience-builder/
- API reference: https://developers.arcgis.com/experience-builder/api-reference/
- Sample widgets: https://github.com/Esri/arcgis-experience-builder-sdk-resources
- Storybook (jimu-ui components): https://developers.arcgis.com/experience-builder/storybook/
- JSAPI 4.34 reference: https://developers.arcgis.com/javascript/latest/api-reference/
- Compatibility matrix: https://developers.arcgis.com/experience-builder/guide/release-versions/
