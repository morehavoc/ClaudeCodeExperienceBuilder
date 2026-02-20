# Building Custom Widgets in ArcGIS Experience Builder 1.19 (Developer Edition)

## Overview: Frameworks and Tools

ArcGIS Experience Builder Developer Edition provides a **React** and **TypeScript** based framework for building custom web app widgets. Widgets are React function components written in TypeScript, with ArcGIS Maps SDK for JavaScript (JSAPI 4.x) powering mapping capabilities. The extensibility framework is called **Jimu** — a collection of libraries and APIs that inject props and manage widget integration.

**Compatibility Matrix (ExB 1.19):**

| Component | Version |
|-----------|---------|
| Experience Builder | 1.19 |
| ArcGIS Maps SDK for JavaScript | 4.34 |
| React | 19 |
| Node.js | 22 |
| Calcite Design System | 3.3.3 |

Official compatibility reference: https://developers.arcgis.com/experience-builder/guide/release-versions/

**Prerequisites:**
- ArcGIS Experience Builder Developer Edition 1.19 installed and extracted
- Node.js 22
- Visual Studio Code or similar IDE with TypeScript support
- Familiarity with TypeScript, React (including JSX), and ArcGIS Maps SDK for JavaScript basics
- An ArcGIS Online or Enterprise organization account (Creator or Professional user type)

You'll work in the **`client`** directory of the installation for front-end development.

---

## CRITICAL: Import Conventions

**This is the single most important convention in ExB widget development. Getting this wrong causes silent failures.**

```tsx
// ✅ CORRECT — Always import React and hooks from jimu-core
import { React, type AllWidgetProps, DataSourceComponent, Immutable, appActions, css } from 'jimu-core'
const { useState, useEffect, useRef, useCallback, useMemo } = React

// ✅ CORRECT — Map interaction from jimu-arcgis
import { JimuMapViewComponent, type JimuMapView } from 'jimu-arcgis'

// ✅ CORRECT — UI components from jimu-ui
import { Button, TextInput, Select, Switch, Loading, Alert, Label } from 'jimu-ui'

// ✅ CORRECT — Settings components
import { SettingSection, SettingRow, MapWidgetSelector } from 'jimu-ui/advanced/setting-components'
import { DataSourceSelector, FieldSelector } from 'jimu-ui/advanced/data-source-selector'

// ✅ CORRECT — Settings props from jimu-for-builder (NOT jimu-core)
import type { AllWidgetSettingProps } from 'jimu-for-builder'

// ✅ CORRECT — ArcGIS JS API modules use esri/ path
import FeatureLayer from 'esri/layers/FeatureLayer'
import Query from 'esri/rest/support/Query'
import { executeQueryJSON } from 'esri/rest/query'

// ❌ WRONG — NEVER import React or hooks from 'react' directly
import React from 'react'                    // NEVER
import { useState, useEffect } from 'react'  // NEVER

// ❌ WRONG — NEVER import AllWidgetSettingProps from jimu-core
import { AllWidgetSettingProps } from 'jimu-core'  // NEVER — use jimu-for-builder
```

---

## Project Setup and Folder Structure

### Extension Repository Setup
Custom widgets reside in an **extension folder** inside the `client` directory. The Developer Edition includes `client/your-extensions` that you can use, or create a new one. An extension folder must contain a top-level **`manifest.json`**:

```json
{
  "name": "my-extensions",
  "type": "exb-web-extension-repo",
  "description": "Custom widgets for my organization",
  "license": "MIT",
  "version": "1.0.0"
}
```

### Widget Folder Structure
Inside the extension folder:

```text
my-extensions/                   # Your extension repo
├─ manifest.json                 # Extension repo manifest (type=exb-web-extension-repo)
├─ widgets/                      # All custom widgets go here
│   └─ my-custom-widget/         # Folder for a custom widget
│       ├─ manifest.json         # Widget manifest (metadata & settings)
│       ├─ config.json           # Default configuration for the widget
│       ├─ config.ts             # TypeScript interface for config (IMConfig)
│       ├─ icon.svg              # Widget icon for the builder UI
│       ├─ src/                  # Source code
│       │   ├─ runtime/          # Runtime (client-side) widget code
│       │   │   ├─ widget.tsx            # Main React component for the widget
│       │   │   ├─ assets/               # (Optional) static assets
│       │   │   └─ translations/         # Localization files
│       │   │       └─ default.ts        # Default (English) strings
│       │   └─ setting/          # Settings panel code (optional)
│       │       ├─ setting.tsx           # React component for widget's setting UI
│       │       └─ translations/         # Localization for settings
│       │           └─ default.ts        # Default strings for settings
│       └─ dist/                 # Compiled output (populated on build)
└─ themes/                       # (Optional) custom theme folders
```

**CRITICAL: The widget folder name MUST match the `name` field in manifest.json. No spaces.**

### Development Server Setup
After placing your widget files, run the Experience Builder development server:

1. Open two terminal windows
2. Terminal 1: `cd server && npm ci && npm start` (start server FIRST — Builder UI, check terminal for port)
3. Terminal 2: `cd client && npm ci && npm start` (start client SECOND — Webpack watcher for widget compilation)
4. Sign in with your ArcGIS organizational account

**IMPORTANT — You MUST restart the client service when you:**
- Add or remove widget folders
- Rename files or folders
- Install new npm packages
- Modify any manifest.json file
- Change TypeScript configuration

Hot reload only picks up code changes within existing widget files.

### TypeScript Configuration
If you created a new extension folder, add it to `tsconfig.json` in the `client` folder:

```json
{
  "include": [
    "your-extensions",
    "my-new-extensions"
  ]
}
```

---

## Widget Manifest JSON

Every widget requires a **`manifest.json`**. Here's a comprehensive example:

```json
{
  "name": "data-display-widget",
  "label": "Data Display Widget",
  "type": "widget",
  "version": "1.0.0",
  "exbVersion": "1.19.0",
  "author": "Dymaptic",
  "description": "Displays data from feature layers with filtering capabilities",
  "license": "Apache-2.0",
  "copyright": "Copyright 2026 Dymaptic",
  "defaultSize": {
    "width": 400,
    "height": 300
  },
  "properties": {
    "hasEmbeddedLayout": false,
    "canCreateMapView": false
  },
  "dependency": ["jimu-arcgis"],
  "translatedLocales": ["en"],
  "publishMessages": [
    {
      "messageType": "DataRecordsSelectionChange",
      "description": "Published when user selects records"
    }
  ],
  "messageActions": [
    {
      "name": "ZoomToFeatures",
      "uri": "src/message-actions/zoom-to-features.ts",
      "messageTypes": ["DataRecordsSelectionChange"]
    }
  ]
}
```

### Key Manifest Properties

**Required:**
- `name`: Unique widget identifier (alphanumeric and hyphens only, must match folder name)
- `label`: Human-readable name shown in builder UI
- `type`: Must be `"widget"`
- `version`: Your widget version
- `exbVersion`: Target Experience Builder version (`"1.19.0"`)
- `translatedLocales`: Array of supported locale codes

**Critical:**
- `dependency`: Array of Jimu packages to load. **Include `["jimu-arcgis"]` if the widget uses maps, map views, or any ArcGIS data source types.** Omitting this is a common silent failure.

**Optional:**
- `defaultSize`: Initial widget dimensions in pixels
- `properties.canCreateMapView`: Set to `true` only if widget creates its own map
- `publishMessages`: Messages this widget broadcasts to other widgets
- `messageActions`: Custom actions this widget performs when receiving messages

---

## Widget Configuration

### config.ts — Define the shape

```tsx
import { type ImmutableObject } from 'jimu-core'

export interface Config {
  displayFields: string[]
  maxRecords: number
  showPagination: boolean
  allowExport: boolean
  styling: {
    backgroundColor: string
    textColor: string
    borderRadius: number
  }
  filters: {
    enabled: boolean
    allowUserFilters: boolean
    defaultFilters: string[]
  }
}

export type IMConfig = ImmutableObject<Config>
```

### config.json — Default values

```json
{
  "displayFields": [],
  "maxRecords": 100,
  "showPagination": true,
  "allowExport": false,
  "styling": {
    "backgroundColor": "#ffffff",
    "textColor": "#000000",
    "borderRadius": 4
  },
  "filters": {
    "enabled": false,
    "allowUserFilters": true,
    "defaultFilters": []
  }
}
```

### Config Immutability Pattern

**Config objects are IMMUTABLE in Experience Builder. Never mutate directly.**

```tsx
// ✅ CORRECT — Use .set() and .setIn() which return new instances
const newConfig = config.set('maxRecords', 50)
const nested = config.setIn(['styling', 'backgroundColor'], '#ff0000')

// ✅ CORRECT — In settings panel
props.onSettingChange({
  id: props.id,
  config: props.config.set('someProperty', newValue)
})

// ❌ WRONG — Never mutate directly
config.maxRecords = 50               // NEVER
config.styling.backgroundColor = 'red' // NEVER
```

---

## Widget Source Files and Implementation

### Main Widget Component (widget.tsx)

Here's a comprehensive functional widget component:

```tsx
import {
  React,
  type AllWidgetProps,
  css,
  type SerializedStyles,
  type IMThemeVariables,
  DataSourceComponent,
  DataSourceStatus,
  MessageManager,
  DataRecordsSelectionChangeMessage
} from 'jimu-core'
import {
  Button,
  Loading,
  Alert
} from 'jimu-ui'
import type { IMConfig } from '../config'

const { useState, useEffect, useCallback, useMemo } = React

const DataDisplayWidget = (props: AllWidgetProps<IMConfig>) => {
  const { id, config, useDataSources, theme, intl } = props

  // Component state
  const [records, setRecords] = useState<any[]>([])
  const [selectedRecords, setSelectedRecords] = useState<any[]>([])
  const [currentPage, setCurrentPage] = useState(1)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  // Memoized styles using theme variables
  const styles = useMemo((): SerializedStyles => {
    return css`
      .widget-container {
        background-color: ${config?.styling?.backgroundColor || theme?.colors?.palette?.light?.[100]};
        color: ${config?.styling?.textColor || theme?.colors?.palette?.dark?.[800]};
        border-radius: ${config?.styling?.borderRadius || 4}px;
        padding: ${theme?.sizes?.[3]};
        height: 100%;
        overflow: hidden;
        display: flex;
        flex-direction: column;
      }

      .table-container {
        flex: 1;
        overflow: auto;
        margin: ${theme?.sizes?.[2]} 0;
      }

      .error-container {
        padding: ${theme?.sizes?.[3]};
      }

      .loading-container {
        display: flex;
        justify-content: center;
        align-items: center;
        height: 200px;
      }
    `
  }, [config, theme])

  // Handle record selection and publish message
  const handleRecordSelection = useCallback((selected: any[]) => {
    setSelectedRecords(selected)

    if (selected.length > 0) {
      MessageManager.getInstance().publishMessage(
        new DataRecordsSelectionChangeMessage(id, selected)
      )
    }
  }, [id])

  // Export functionality
  const handleExport = useCallback(() => {
    if (!config?.allowExport || records.length === 0) return

    const fields = config.displayFields
    const headers = fields.join(',')
    const rows = records.map(record =>
      fields.map(field => `"${record.getFieldValue(field) || ''}"`).join(',')
    )
    const csvContent = [headers, ...rows].join('\n')
    const blob = new Blob([csvContent], { type: 'text/csv' })
    const url = window.URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = url
    link.download = `${props.label || 'data'}-export.csv`
    link.click()
    window.URL.revokeObjectURL(url)
  }, [config, records, props.label])

  // Render data source content
  const renderDataSourceContent = useCallback((ds: any) => {
    if (!ds) {
      return (
        <Alert type="warning" className="m-3">
          {intl.formatMessage({ id: 'noDataSource', defaultMessage: 'No data source configured' })}
        </Alert>
      )
    }

    if (ds.getStatus() === DataSourceStatus.Loading) {
      return (
        <div className="loading-container">
          <Loading />
        </div>
      )
    }

    const loadedRecords = ds.getRecords()
    // Update local state for export and selection features
    if (loadedRecords !== records) {
      setRecords(loadedRecords)
    }

    return (
      <div className="table-container">
        {loadedRecords.map((record: any, i: number) => (
          <div key={record.getId?.() || i}>
            {config.displayFields.map(field => (
              <span key={field}>{record.getFieldValue(field)} </span>
            ))}
          </div>
        ))}
      </div>
    )
  }, [config, intl, records])

  // Main render
  return (
    <div css={styles} className="jimu-widget">
      <div className="widget-container">
        {/* Header */}
        <div className="d-flex justify-content-between align-items-center mb-3">
          <h5 className="mb-0">{props.label}</h5>
          {config?.allowExport && (
            <Button size="sm" onClick={handleExport} disabled={records.length === 0}>
              {intl.formatMessage({ id: 'export', defaultMessage: 'Export' })}
            </Button>
          )}
        </div>

        {/* Data Source Component */}
        {useDataSources && useDataSources.length > 0 ? (
          <DataSourceComponent
            useDataSource={useDataSources[0]}
            query={{
              where: '1=1',
              outFields: config.displayFields.length > 0 ? config.displayFields : ['*'],
              returnGeometry: false,
              pageSize: config.maxRecords
            }}
            widgetId={id}
          >
            {renderDataSourceContent}
          </DataSourceComponent>
        ) : (
          <Alert type="info" className="m-3">
            {intl.formatMessage({
              id: 'configureDataSource',
              defaultMessage: 'Please configure a data source in the widget settings'
            })}
          </Alert>
        )}
      </div>
    </div>
  )
}

export default DataDisplayWidget
```

---

### Widget Settings Component (setting/setting.tsx)

```tsx
import { React, Immutable, type IMFieldSchema, JimuFieldType } from 'jimu-core'
import type { AllWidgetSettingProps } from 'jimu-for-builder'
import {
  Switch,
  NumericInput,
  Label
} from 'jimu-ui'
import { SettingSection, SettingRow } from 'jimu-ui/advanced/setting-components'
import {
  DataSourceSelector,
  AllDataSourceTypes,
  FieldSelector
} from 'jimu-ui/advanced/data-source-selector'
import type { IMConfig } from '../config'

const { useState } = React

const DataDisplayWidgetSetting = (props: AllWidgetSettingProps<IMConfig>) => {
  const { id, config, onSettingChange, useDataSources } = props

  // Handle data source change
  const handleDataSourceChange = (useDataSources: any) => {
    onSettingChange({
      id,
      useDataSources
    })
  }

  // Handle field selection change
  const handleFieldsChange = (fields: IMFieldSchema[]) => {
    onSettingChange({
      id,
      config: config.set('displayFields', fields.map(f => f.jimuName))
    })
  }

  // Handle simple config changes
  const handleConfigChange = (key: string, value: any) => {
    onSettingChange({
      id,
      config: config.set(key, value)
    })
  }

  // Handle nested config changes
  const handleStylingChange = (key: string, value: any) => {
    onSettingChange({
      id,
      config: config.setIn(['styling', key], value)
    })
  }

  return (
    <div className="widget-setting-data-display">
      {/* Data Source Configuration */}
      <SettingSection title="Data Source">
        <SettingRow>
          <DataSourceSelector
            types={Immutable([
              AllDataSourceTypes.FeatureLayer,
              AllDataSourceTypes.SceneLayer
            ])}
            useDataSources={useDataSources}
            onChange={handleDataSourceChange}
            widgetId={id}
            mustUseDataSource={true}
          />
        </SettingRow>

        {useDataSources && useDataSources.length > 0 && (
          <SettingRow label="Display Fields">
            <FieldSelector
              useDataSources={useDataSources}
              onChange={handleFieldsChange}
              selectedFields={Immutable(config.displayFields)}
              isMultiple={true}
              types={Immutable([
                JimuFieldType.String,
                JimuFieldType.Number,
                JimuFieldType.Date
              ])}
            />
          </SettingRow>
        )}
      </SettingSection>

      {/* Display Options */}
      <SettingSection title="Display Options">
        <SettingRow label="Maximum Records">
          <NumericInput
            value={config.maxRecords}
            min={1}
            max={1000}
            onChange={(value) => handleConfigChange('maxRecords', value)}
            style={{ width: '100px' }}
          />
        </SettingRow>

        <SettingRow label="Show Pagination">
          <Switch
            checked={config.showPagination}
            onChange={(evt) => handleConfigChange('showPagination', evt.target.checked)}
          />
        </SettingRow>

        <SettingRow label="Allow Export">
          <Switch
            checked={config.allowExport}
            onChange={(evt) => handleConfigChange('allowExport', evt.target.checked)}
          />
        </SettingRow>
      </SettingSection>
    </div>
  )
}

export default DataDisplayWidgetSetting
```

---

### Localization Files

**src/runtime/translations/default.ts:**
```typescript
export default {
  _widgetLabel: 'Data Display Widget',
  noDataSource: 'No data source configured',
  configureDataSource: 'Please configure a data source in the widget settings',
  export: 'Export',
  loading: 'Loading...',
  error: 'An error occurred while loading data',
  noRecords: 'No records found',
  recordsFound: '{count} records found',
  page: 'Page',
  of: 'of'
}
```

**src/setting/translations/default.ts:**
```typescript
export default {
  dataSource: 'Data Source',
  displayFields: 'Display Fields',
  displayOptions: 'Display Options',
  maxRecords: 'Maximum Records',
  showPagination: 'Show Pagination',
  allowExport: 'Allow Export',
  styling: 'Styling',
  backgroundColor: 'Background Color',
  textColor: 'Text Color',
  borderRadius: 'Border Radius'
}
```

---

## Widget Lifecycle and State Management

### Widget States
Widgets have several states accessible via `props.state`:

```tsx
import { React, type AllWidgetProps, WidgetState } from 'jimu-core'
import type { IMConfig } from '../config'

const { useEffect } = React

const MyWidget = (props: AllWidgetProps<IMConfig>) => {
  useEffect(() => {
    if (props.state === WidgetState.Opened) {
      // Widget became visible — start operations
      console.log('Widget opened')
    } else if (props.state === WidgetState.Closed) {
      // Widget hidden — pause or cleanup operations
      console.log('Widget closed')
    }
  }, [props.state])

  // Component implementation...
}
```

### Redux State Management
For complex state shared across widgets:

```tsx
import { React, type AllWidgetProps, appActions } from 'jimu-core'
import type { IMConfig } from '../config'

const { useEffect } = React

const MyWidget = (props: AllWidgetProps<IMConfig>) => {
  const { dispatch, id } = props

  // Read widget state from Redux via stateProps (declared in manifest)
  // Or use the selector pattern:
  const updateWidgetState = (key: string, value: any) => {
    dispatch(appActions.widgetStatePropChange(id, key, value))
  }

  const handleDataLoad = (data: any[]) => {
    updateWidgetState('loadedData', data)
    updateWidgetState('lastUpdated', new Date().toISOString())
  }

  return (
    <div className="jimu-widget">
      {/* Widget content */}
    </div>
  )
}
```

---

## Inter-Widget Communication

### Publishing Messages
Declare messages in your widget manifest and publish them at runtime:

```tsx
import { React, MessageManager, DataRecordsSelectionChangeMessage } from 'jimu-core'

// In your widget:
const publishSelection = (selectedRecords: any[]) => {
  const message = new DataRecordsSelectionChangeMessage(props.id, selectedRecords)
  MessageManager.getInstance().publishMessage(message)
}
```

### Custom Message Actions
Create custom message actions to respond to messages from other widgets:

**src/message-actions/zoom-to-features.ts:**
```tsx
import {
  AbstractMessageAction,
  MessageType,
  type Message,
  type DataRecordsSelectionChangeMessage
} from 'jimu-core'

export default class ZoomToFeaturesAction extends AbstractMessageAction {
  filterMessage(messageDescription: any, messageType: MessageType, message: Message): boolean {
    return messageType === MessageType.DataRecordsSelectionChange
  }

  onExecute(message: DataRecordsSelectionChangeMessage, actionConfig?: any): Promise<boolean> | boolean {
    return new Promise((resolve) => {
      const { records } = message

      if (records && records.length > 0) {
        const mapWidgetId = actionConfig?.mapWidgetId
        if (mapWidgetId) {
          this.zoomToFeatures(records, mapWidgetId)
        }
      }

      resolve(true)
    })
  }

  private zoomToFeatures(records: any[], mapWidgetId: string) {
    // Get the map view and call goTo() with the features' extent
  }
}
```

---

## Data Sources & Map Integration

### Reactive Data Access with DataSourceComponent

```tsx
import { React, DataSourceComponent, DataSourceStatus, type AllWidgetProps } from 'jimu-core'
import { Loading } from 'jimu-ui'
import type { IMConfig } from '../config'

const Widget = (props: AllWidgetProps<IMConfig>) => {
  const { useDataSources, id } = props

  return (
    <div className="jimu-widget">
      {useDataSources && useDataSources.length > 0 ? (
        <DataSourceComponent
          useDataSource={useDataSources[0]}
          query={{
            where: "STATUS = 'Active'",
            outFields: ['*'],
            orderByFields: ['NAME ASC'],
            returnGeometry: true,
            pageSize: 50
          }}
          widgetId={id}
        >
          {(ds: any) => {
            if (!ds) return <p>No data source available</p>

            if (ds.getStatus() === DataSourceStatus.Loading) {
              return <Loading />
            }

            const records = ds.getRecords()
            return (
              <div>
                {records.map((record: any) => (
                  <div key={record.getId()}>
                    {record.getFieldValue('NAME')}
                  </div>
                ))}
              </div>
            )
          }}
        </DataSourceComponent>
      ) : (
        <p>Please configure a data source in settings.</p>
      )}
    </div>
  )
}
```

### Imperative Data Access

Use `QueriableDataSource` for type-safe imperative access to data sources and their REST endpoints:

```tsx
import { React, DataSourceManager, type QueriableDataSource } from 'jimu-core'

const { useState, useCallback } = React

const loadData = async (dataSourceId: string) => {
  const dsManager = DataSourceManager.getInstance()
  const ds = dsManager.getDataSource(dataSourceId) as QueriableDataSource

  if (ds) {
    // Access the REST endpoint URL directly
    const serviceUrl = ds.url

    try {
      const queryResult = await ds.query({
        where: '1=1',
        outFields: ['*'],
        returnGeometry: false
      })
      return queryResult.records
    } catch (error) {
      console.error('Query failed:', error)
      throw error
    }
  }
  return []
}
```

### Map Widget Integration with JimuMapViewComponent

```tsx
import { React, type AllWidgetProps } from 'jimu-core'
import { JimuMapViewComponent, type JimuMapView } from 'jimu-arcgis'
import type { IMConfig } from '../config'

const { useState, useEffect, useRef } = React

const MapIntegratedWidget = (props: AllWidgetProps<IMConfig>) => {
  const [jimuMapView, setJimuMapView] = useState<JimuMapView>(null)
  const clickHandlerRef = useRef<any>(null)

  const handleActiveViewChange = (jmv: JimuMapView) => {
    // Clean up previous handlers
    if (clickHandlerRef.current) {
      clickHandlerRef.current.remove()
    }

    setJimuMapView(jmv)

    if (jmv?.view) {
      // Access the native ArcGIS Maps SDK MapView
      const mapView = jmv.view

      // Add event listeners
      clickHandlerRef.current = mapView.on('click', (event: any) => {
        console.log('Map clicked at:', event.mapPoint)
      })
    }
  }

  // Clean up on unmount
  useEffect(() => {
    return () => {
      if (clickHandlerRef.current) {
        clickHandlerRef.current.remove()
      }
    }
  }, [])

  const zoomToExtent = (extent: any) => {
    if (jimuMapView?.view) {
      jimuMapView.view.goTo(extent)
    }
  }

  return (
    <div className="jimu-widget">
      {props.useMapWidgetIds?.length > 0 ? (
        <JimuMapViewComponent
          useMapWidgetId={props.useMapWidgetIds[0]}
          onActiveViewChange={handleActiveViewChange}
        />
      ) : (
        <p>Please select a map widget in settings.</p>
      )}
    </div>
  )
}

export default MapIntegratedWidget
```

### Settings Panel with MapWidgetSelector

```tsx
import { React } from 'jimu-core'
import type { AllWidgetSettingProps } from 'jimu-for-builder'
import { SettingSection, SettingRow, MapWidgetSelector } from 'jimu-ui/advanced/setting-components'
import type { IMConfig } from '../config'

const Setting = (props: AllWidgetSettingProps<IMConfig>) => {
  const onMapWidgetSelected = (useMapWidgetIds: string[]) => {
    props.onSettingChange({
      id: props.id,
      useMapWidgetIds
    })
  }

  return (
    <div className="widget-setting">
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

---

## Advanced Theming & Styling

### Using Theme Variables with Emotion CSS

```tsx
import { React, css, type SerializedStyles, type IMThemeVariables } from 'jimu-core'

const { useMemo } = React

// Create a styles function that consumes theme
const getStyles = (theme: IMThemeVariables): SerializedStyles => css`
  .widget-container {
    background-color: ${theme.colors.palette.light[100]};
    color: ${theme.colors.palette.dark[800]};
    border: 1px solid ${theme.colors.palette.light[400]};
    border-radius: ${theme.borderRadiuses.default};
    padding: ${theme.sizes[3]};
    font-family: ${theme.typography.fontFamilyBase};
    font-size: ${theme.typography.sizes.body1};
  }

  .primary-button {
    background-color: ${theme.colors.primary};
    color: ${theme.colors.white};
    border: none;
    border-radius: ${theme.borderRadiuses.sm};
    padding: ${theme.sizes[2]} ${theme.sizes[3]};

    &:hover {
      background-color: ${theme.colors.palette.primary[600]};
    }
  }

  @media (max-width: ${theme.breakpoints.sm}px) {
    .widget-container {
      padding: ${theme.sizes[2]};
    }
  }
`

// In widget component:
const MyWidget = (props) => {
  const styles = useMemo(() => getStyles(props.theme), [props.theme])

  return (
    <div css={styles} className="jimu-widget">
      <div className="widget-container">
        {/* Content */}
      </div>
    </div>
  )
}
```

---

## Error Handling and Performance

### Error Boundaries

```tsx
import { React } from 'jimu-core'

class WidgetErrorBoundary extends React.Component<any, { hasError: boolean; error: any }> {
  constructor(props: any) {
    super(props)
    this.state = { hasError: false, error: null }
  }

  static getDerivedStateFromError(error: any) {
    return { hasError: true, error }
  }

  componentDidCatch(error: any, errorInfo: any) {
    console.error('Widget error:', error, errorInfo)
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="widget-error" style={{ padding: '1rem' }}>
          <h5>Something went wrong</h5>
          <p>Please try refreshing the page or contact support.</p>
        </div>
      )
    }
    return this.props.children
  }
}

// Usage:
const SafeWidget = (props: any) => {
  return (
    <WidgetErrorBoundary>
      <MyWidget {...props} />
    </WidgetErrorBoundary>
  )
}
```

### Performance Optimization

```tsx
import { React, type AllWidgetProps } from 'jimu-core'
import type { IMConfig } from '../config'

const { useMemo, useCallback, memo } = React

const OptimizedWidget = memo((props: AllWidgetProps<IMConfig>) => {
  // Memoize expensive calculations
  const processedData = useMemo(() => {
    return someData?.map(item => ({
      ...item,
      computed: expensiveCalculation(item)
    }))
  }, [someData])

  // Memoize event handlers
  const handleClick = useCallback((id: string) => {
    // Handle click logic
  }, [])

  // Memoize styles
  const styles = useMemo(() => getStyles(props.theme), [props.theme])

  return (
    <div css={styles} className="jimu-widget">
      {processedData?.map(item => (
        <ItemComponent key={item.id} item={item} onClick={handleClick} />
      ))}
    </div>
  )
})
```

---

## Testing

### Unit Testing with jimu-for-test

Create a `__tests__` folder in your widget's `src` directory:

**src/__tests__/widget.test.tsx:**
```tsx
import { React } from 'jimu-core'
import { widgetRender, wrapWidget } from 'jimu-for-test'
import Widget from '../runtime/widget'

const render = widgetRender()

const mockConfig = {
  displayFields: ['NAME', 'STATUS'],
  maxRecords: 100,
  showPagination: true,
  allowExport: false,
  styling: {
    backgroundColor: '#ffffff',
    textColor: '#000000',
    borderRadius: 4
  }
}

describe('DataDisplayWidget', () => {
  beforeEach(() => {
    jest.clearAllMocks()
  })

  it('renders without crashing', () => {
    const { getByText } = render(<Widget widgetId="test" config={mockConfig} />)
    // Assertions
  })

  it('shows configuration message when no data source', () => {
    const { getByText } = render(
      <Widget widgetId="test" config={mockConfig} useDataSources={[]} />
    )
    expect(getByText(/configure a data source/i)).toBeInTheDocument()
  })
})
```

---

## Migrating QueryTask to REST Helpers (JSAPI 4.24+)

> **Important for ExB 1.19 (JSAPI 4.34):** The `QueryTask` class was removed in JSAPI 4.24. Use the REST helper functions instead.

### Modern Imports

```tsx
// ✅ CORRECT for JSAPI 4.24+ (including 4.34)
import { executeQueryJSON } from 'esri/rest/query'
import Query from 'esri/rest/support/Query'
```

### Migration Pattern

```tsx
// ❌ OLD (removed in 4.24)
import QueryTask from 'esri/tasks/QueryTask'
import Query from 'esri/tasks/support/Query'
const task = new QueryTask({ url })
const results = await task.execute(query)

// ✅ NEW (4.24+)
import { executeQueryJSON } from 'esri/rest/query'
import Query from 'esri/rest/support/Query'
const query = new Query({ outFields: ['*'], returnGeometry: true })
const results = await executeQueryJSON(url, query)
```

### Available REST Helpers

All in `esri/rest/query`:

| REST Helper | Replaces | Returns |
|-------------|----------|---------|
| `executeQueryJSON` | `QueryTask.execute` | `FeatureSet` |
| `executeForCount` | `QueryTask.executeForCount` | `number` |
| `executeForExtent` | `QueryTask.executeForExtent` | `Extent` |
| `executeRelationshipQueryJSON` | `RelationshipQueryTask.execute` | `RelatedFeatureSet` |

---

## Deployment and Distribution

### Building for Production
```bash
cd client
npm run build:prod
```

### Deployment Options

**Experience Builder Developer Edition (standalone):** Host the complete built ExB app on your web server with custom widgets included.

**ArcGIS Enterprise (11.0+):**

Requirements:
- HTTPS web server accessible by Portal
- CORS headers allowing your Portal domain
- JSON MIME type configured
- Anonymous access enabled for the widget files

Steps:
1. Copy `dist-prod/widgets/your-widget-name/` to your HTTPS web server
2. Configure CORS and MIME types (see IIS example below)
3. In Portal: My Content → Add Item → Application → Experience Builder Widget
4. Enter manifest URL: `https://your-server.com/widgets/widget-name/manifest.json`
5. Share with your organization
6. Widget appears in the Custom group in ExB

**IIS web.config example (place in widget hosting directory):**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <httpProtocol>
      <customHeaders>
        <add name="Access-Control-Allow-Origin"
             value="https://your-portal.domain.com" />
        <add name="Access-Control-Allow-Methods" value="GET, OPTIONS" />
      </customHeaders>
    </httpProtocol>
    <staticContent>
      <mimeMap fileExtension=".json" mimeType="application/json" />
    </staticContent>
  </system.webServer>
</configuration>
```

**Version compatibility:** Enterprise 12.0 ships with ExB 1.18. If developing with ExB Dev 1.19, set `"exbVersion": "1.18.0"` (or lower) in your manifest to match your Enterprise's ExB version.

---

## Best Practices Summary

1. **Always import React from `jimu-core`**, never from `'react'` — in ALL files, not just widget.tsx
2. **Always import `AllWidgetSettingProps` from `jimu-for-builder`**, never from `jimu-core`
3. **Include `"dependency": ["jimu-arcgis"]`** in manifest for map-using widgets — but **NEVER** include `jimu-core` or `jimu-ui` (they cause "Unknown dependency" errors)
4. **Keep manifest `properties` empty `{}`** — let ExB auto-detect settings panel and data source usage
5. **Always use `.set()` / `.setIn()`** for config updates — never mutate directly
6. **Always handle the unconfigured state** — show helpful messages when data sources, maps, or config are missing
7. **Always clean up** event listeners, watchers, and timers in useEffect return functions
8. **Start server before client** — server must be running for client to connect
9. **Always restart the client service** after adding widgets, renaming folders, or editing manifests
10. **Build progressively** — minimal widget first, add features one at a time, test each step
11. **Use function components** with hooks as the default pattern (not class components)
12. **Use `jimu-ui` components** for consistent theming (Button, TextInput, Alert, etc.)
13. **Check JSAPI deprecations** for version 4.34 before using any ArcGIS Maps SDK class or method
14. **Never build outside ExB** — its SystemJS/webpack module format cannot be replicated

---

## Additional Resources

- [Official ArcGIS Experience Builder Developer Guide](https://developers.arcgis.com/experience-builder/)
- [Experience Builder SDK Resources & Sample Widgets](https://github.com/esri/arcgis-experience-builder-sdk-resources)
- [ArcGIS Maps SDK for JavaScript 4.34](https://developers.arcgis.com/javascript/latest/)
- [Jimu Framework API Reference](https://developers.arcgis.com/experience-builder/api-reference/)
- [Jimu-UI Storybook (Component Explorer)](https://developers.arcgis.com/experience-builder/storybook/)
- [Compatibility Matrix](https://developers.arcgis.com/experience-builder/guide/release-versions/)
- [Experience Builder Community Custom Widgets](https://community.esri.com/t5/experience-builder-custom-widgets/gh-p/eb-custom-widgets)
