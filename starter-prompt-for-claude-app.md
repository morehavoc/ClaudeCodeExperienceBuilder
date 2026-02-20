# ExB Widget Design — Starter Prompt for Claude

Copy everything below the line into a new Claude conversation, then add your widget
description at the bottom where indicated.

---

I'm building a custom widget for ArcGIS Experience Builder Developer Edition 1.19.
I need you to help me design and plan this widget before I implement it with Claude Code.

## Technical Context

- ExB 1.19 uses React 19, ArcGIS Maps SDK for JavaScript 4.34, Calcite Design System 3.3.3, Node.js 22
- Widgets are React function components using TypeScript
- All React imports come from `jimu-core`, NOT from `react` directly
- Map interaction uses `JimuMapViewComponent` from `jimu-arcgis` which provides a `JimuMapView` wrapping the native JSAPI `MapView`
- Data access uses `DataSourceComponent` from `jimu-core` or direct `DataSourceManager` calls
- Widget config is immutable (uses Jimu's `Immutable` wrapper, modified via `.set()`)
- Settings panels use `AllWidgetSettingProps<IMConfig>` from `jimu-for-builder`
- UI components come from `jimu-ui` (Button, TextInput, Select, etc.) built on Calcite Design System
- Widget communication options: shared data sources, shared map widgets, message/action framework, Redux widget state, output data sources

## What I Need From You

1. **Architecture & Design**: Based on my widget description below, propose the overall approach — what Jimu APIs and JSAPI classes are needed, how data flows through the widget, and what the user experience looks like in both the builder (settings) and runtime.

2. **File Structure**: List every file that needs to be created with a brief description of each file's purpose.

3. **Key Technical Decisions**: Call out any decisions that need to be made (e.g., use DataSourceComponent vs DataSourceManager, message actions vs shared data sources for communication, etc.) and recommend an approach with reasoning.

4. **Implementation Plan**: A step-by-step plan that Claude Code can follow, ordered for incremental progress (get basic rendering working first, then add features).

5. **JSAPI Deprecation Check**: Flag any ArcGIS JSAPI 4.34 classes or methods in your plan that you're uncertain about — I'll verify before we proceed.

6. **Gotchas & Edge Cases**: What could go wrong? What states need to be handled (no map configured, no data source, empty results, errors)?

Please be specific with Jimu API names, import paths, and JSAPI class references. The output should be detailed enough that I can hand it to Claude Code as a spec.

## My Widget Description

[PASTE YOUR WIDGET DESCRIPTION HERE]

Think hard about this design, and ask clarifying questions.