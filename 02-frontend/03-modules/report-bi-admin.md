# Report BI Module Documentation

## Overview

The `report-bi` module is a Business Intelligence (BI) reporting system that allows users to create, manage, and visualize reports using a flexible widget-based architecture. It is designed for extensibility, modularity, and ease of use, supporting dynamic report generation and widget management.

---

## Directory Structure

```
report-bi/
├── components/
│   ├── forms/         # Form components for widget configuration
│   ├── icons/         # Icon components for widget types
│   ├── view/          # Components for rendering widgets in reports
│   └── widgets/       # Widget panel and sidebar UI
├── composables/
│   └── useReportGenerator.js  # Core logic for widgets and report generation
├── router/
│   └── routes.js      # Route definitions for report-bi module
├── views/
│   ├── report-generator/  # Report editing and generation UI
│   ├── reports/           # Report list and management UI
│   └── widgets/           # Widget list and management UI
├── index.vue          # Module entry point
└── report-bi.md       # (This documentation)
```

---

## Routing

Defined in `router/routes.js`:

- `/report-bi/widgets` — Widget management (add, update, view widgets)
- `/report-bi/reports` — Report management (list, add, edit reports)
- `/report-bi/reports/:slug` — Report generator/editor for a specific report

---

## Widgets System

### Widget Types

Widgets are modular components that can be added to reports. Each widget has:

- A unique `slug`
- A title and icon
- A form component (for configuration)
- A view component (for rendering in reports)
- An interface definition (default data/config)

Widget types include: Title, Cover, Paragraph, List, Text, Table, Column, Break, Chart, and more. Icons and forms are mapped in `useReportGenerator.js`.

### Widget Management

- **List, Add, Update, View**: Managed in `views/widgets/index.vue` using modals and API calls.
- **WidgetPanel.vue** and **WidgetsSide.vue**: UI for displaying and selecting widgets in the report editor.

---

## Report Generation Logic

### Core Composable: `useReportGenerator.js`

- Exposes:
  - `staticWidgets`: List of available widget types and their configs
  - `dynamicWidgets`: (if any) for runtime widget types
  - Helper maps for icons, colors, etc.

- Handles:
  - Widget registration and configuration
  - Mapping between widget slugs and their components
  - Internationalization for widget titles

### Report Editor

- **Entry**: `/views/report-generator/index.vue`
- Loads report data and widget list by `slug`
- Allows drag-and-drop arrangement of widgets (`vuedraggable`)
- Supports widget configuration, resizing, and status management
- Renders widgets using their mapped view components

---

## API Integration

- Uses a generic `API.getContextList` and `API.getContextBySlug` for fetching widgets and reports.
- Pagination, filtering, and CRUD operations are supported for both widgets and reports.

---

## API Endpoints Used by report-bi

The following API methods from `src/services/API.js` are used for widgets and reports in the report-bi module:

- **getContextList(payload)**
  - `POST admin/assessment/context/list`
  - Fetches a paginated list of widgets or reports (depending on `source` in payload).

- **getContextBySlug(payload)**
  - `POST admin/assessment/context/get`
  - Fetches a single widget or report by its slug.

- **addContext(payload)**
  - `POST admin/assessment/context/add`
  - Creates a new widget or report.

- **updateContext(payload)**
  - `POST admin/assessment/context/update`
  - Updates an existing widget or report.

- **deleteContext(payload)**
  - `POST admin/assessment/context/delete`
  - Deletes a widget or report.

All of these methods use the `useMyFetch` composable and the `apiV3` base URL. The payload should specify the type (e.g., `source: 'widgets'` or `source: 'report'`) and relevant data.

---

## UI Components

- **Forms**: For widget configuration (e.g., `FormTitle.vue`, `FormTable.vue`)
- **Icons**: For visual identification of widget types
- **Views**: For rendering widgets in the report (e.g., `ViewTable.vue`, `ViewText.vue`)
- **Modals**: For adding, updating, and viewing widgets and reports

---

## Extending the System

- To add a new widget type:
  1. Create icon, form, and view components in their respective folders.
  2. Register the new widget in `useReportGenerator.js` with its slug, title, icon, form, view, and interface.
  3. The widget will automatically appear in the widget panel and be available for use in reports.

---

## Example Widget Registration (from `useReportGenerator.js`)

```js
{
  slug: 'title',
  title: $t('title.title'),
  icon: IconTitle,
  form: FormTitle,
  view: ViewTitle,
  interface: {
    title: null,
    content: null,
    config: { isToc: false, title: { ... } }
  }
}
```

---

## Widget Types, Views, and Interfaces

Below are all available widgets, their view components, and their interface structure (from `useReportGenerator.js`):

### Title Widget
- **View:** `ViewTitle.vue`
- **Interface:**
```js
{
  title: null,
  content: null,
  config: {
    isToc: false,
    title: { fontSize: 14, alignment: 'justify', bold: true, margin: [0,5,0,0], color: '#000000', width: '*', lineHeight: null },
    content: { fontSize: 12, alignment: 'justify', bold: false, margin: [0,5,0,0], color: '#000000', width: '*', lineHeight: null }
  },
  filter: null
}
```

### Text Widget
- **View:** `ViewText.vue`
- **Interface:**
```js
{
  title: null,
  content: null,
  config: { ...same as Title },
  filter: null
}
```

### Paragraph Widget
- **View:** `ViewParagraph.vue`
- **Interface:**
```js
{
  title: null,
  content: null,
  config: { ...same as Title },
  filter: null
}
```

### List Widget
- **View:** `ViewList.vue`
- **Interface:**
```js
{
  title: null,
  content: [],
  config: { ...same as Title },
  filter: null
}
```

### Table Widget
- **View:** `ViewTable.vue`
- **Interface:**
```js
{
  title: '',
  content: { headers: [], rows: [] },
  config: {
    layout: 'noBorders',
    width: ['*'],
    bodyColor: '#f8f8f8',
    headerColor: '#fff',
    title: { fontSize: 14, alignment: 'justify', bold: true, margin: [0,5,0,0], color: '#444', width: '*', lineHeight: null },
    content: { fontSize: 12, alignment: 'justify', margin: [0,5,0,0], lineHeight: 1.2, color: '#555' }
  },
  filter: null
}
```

### Chart Widget
- **View:** `ViewList.vue`
- **Interface:**
```js
{
  title: null,
  content: [],
  config: { ...same as Title },
  filter: null
}
```

### Column Widget
- **View:** `ViewColumn.vue`
- **Interface:**
```js
{
  config: { isToc: false, title: {}, content: {} },
  title: '',
  content: null,
  columns: [],
  filter: null
}
```

### Cover Widget
- **View:** `ViewCover.vue`
- **Interface:**
```js
{
  title: null,
  content: { subtitle: null, preparedFor: null, preparedBy: null, date: null, status: null, bottomText: null },
  filter: null
}
```

### Break Widget
- **View:** `ViewBreak.vue`
- **Interface:**
```js
{
  config: { isToc: false, title: {}, content: {} },
  title: '',
  content: null,
  columns: [],
  filter: null
}
```

---

## Packages and Menus Using report-bi

The following packages and menu items use or link to the `report-bi` module:

- **Main Menu:**
  - `menu.report-bi` (parent)
    - `menu.widgets` → `/report-bi/widgets`
    - `menu.reports` → `/report-bi/reports`
- **Company Package:**
  - `menu-main-report-bi` (parent)
    - `menu-sub-report-bi-reports-compliance`
    - `menu-sub-report-bi-reports-audit`
    - `menu-sub-report-bi-reports-maturity`
    - `menu-sub-report-bi-reports-risk`
    - `menu-sub-report-bi-reports-vulnerability`

These entries are found in `src/constants/menu.js` and `src/modules/app/company-package/views/package/views/list/constants/package-items.js`.

---

## Summary

The `report-bi` module is a robust, extensible BI reporting system built on a widget-based architecture. It supports dynamic report creation, widget management, and a modular UI, making it easy to extend and maintain.

---
