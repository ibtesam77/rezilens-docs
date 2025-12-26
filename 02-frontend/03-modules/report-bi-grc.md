# Report BI Module Documentation

## Overview

The `report-bi` module is a comprehensive solution for generating, configuring, and displaying Business Intelligence (BI) reports in the DiGRC application. It provides a modular, extensible architecture for building custom reports, supporting PDF export, dynamic widgets, and multiple report types (audit, compliance, maturity, risk, vulnerability).
The `report-bi` module enables users to:
- Generate and export PDF reports with customizable layouts
- Dynamically load widgets for different report sections
- Configure and preview reports before export
- Support multiple report types (audit, compliance, maturity, risk, vulnerability)

---

## Directory Structure

```
report-bi/
├── assets/           # Fonts and static assets for PDF generation
│   └── fonts/
├── components/       # Vue components for report generation
│   ├── PdfGenerator.vue
│   └── forms/
├── composables/      # JS composables for PDF logic and widgets
│   ├── usePdfBuilder.js
│   ├── usePdfLayouts.js
│   └── widgets/
├── router/           # Route definitions for report-bi
│   └── routes.js
├── views/            # Vue views for each report type
│   ├── audit/
│   ├── compliance/
│   ├── maturity/
│   ├── risk/
│   └── vulnerability/
├── index.vue         # Module entry point
└── report-bi.md      # This documentation
```

---

## Key Components & Files

## Widgets Reference

This module provides a rich set of widgets for building dynamic and static report content. Widgets are grouped as dynamic (context-aware, data-driven) and static (layout/content elements).

### Dynamic Widgets
Dynamic widgets are loaded based on report type (audit, compliance, maturity) and section slug. Each report type has its own implementation, but the widget slugs are consistent:

| Widget Slug                  | Description                                                                 | Typical Use Case                |
|------------------------------|-----------------------------------------------------------------------------|---------------------------------|
| `widget-answer`              | Visualizes answer distribution (e.g., satisfactory/unsatisfactory)           | Audit/compliance/maturity stats |
| `widget-priority`            | Shows priorities for controls/domains/tasks                                  | Risk or control prioritization  |
| `widget-status-priority`     | Displays status by priority                                                  | Status dashboards               |
| `widget-member-answer-status`| Member-level answer breakdown                                                | Team/participant analysis       |
| `widget-task-list`           | Lists tasks with status and details                                          | Action tracking                 |
| `widget-framework-domain-control` | Framework/domain/control mapping and status                            | Framework coverage              |
| `widget-top-strong-domain`   | Highlights top strong domains                                                | Strengths summary               |
| `widget-top-weak-domain`     | Highlights top weak domains                                                  | Weaknesses summary              |
| `widget-top-strong-control`  | Highlights top strong controls                                               | Control strengths               |
| `widget-top-weak-control`    | Highlights top weak controls                                                 | Control weaknesses              |
| `widget-minimal-control`     | Shows minimal control coverage                                               | Minimum requirements            |
| `widget-domain-control`      | Domain/control breakdown                                                     | Domain analysis                 |

Each widget is implemented in the corresponding report type’s dynamic widgets directory (e.g., `composables/widgets/dynamic/audit/index.js`).

#### Example Usage
To use a dynamic widget, set the `slug` in your section data (e.g., `widget-answer`) and ensure the report type is set in the config.

### Static Widgets
Static widgets provide reusable layout and content elements for reports. They are loaded via the `staticLoader` and include:

| Widget Type   | Description                                      |
|--------------|--------------------------------------------------|
| `cover`      | Report cover page with title, subtitle, logo, etc.|
| `title`      | Section or subsection title with optional border  |
| `paragraph`  | Paragraph of text with title                      |
| `list`       | Bulleted or numbered list                         |
| `break`      | Page break                                        |
| `chart`      | Simple chart (e.g., risk levels)                  |
| `text`       | Simple text block                                 |
| `column`     | Multi-column layout for complex content           |
| `table`      | Data table with headers and rows                  |

Each static widget is implemented in `composables/widgets/static/index.js` and can be customized via section data and options.

#### Example Usage
To use a static widget, set the `widgetType` in your config (e.g., `cover`, `title`, `table`) and provide the required section data.

---

## Widgets Reference

This module provides a rich set of widgets for building dynamic and static report content. Widgets are grouped as dynamic (context-aware, data-driven) and static (layout/content elements).

### Dynamic Widgets
Dynamic widgets are loaded based on report type (audit, compliance, maturity) and section slug. Each report type has its own implementation, but the widget slugs are consistent:

| Widget Slug                  | Description                                                                 | Typical Use Case                |
|------------------------------|-----------------------------------------------------------------------------|---------------------------------|
| `widget-answer`              | Visualizes answer distribution (e.g., satisfactory/unsatisfactory)           | Audit/compliance/maturity stats |
| `widget-priority`            | Shows priorities for controls/domains/tasks                                  | Risk or control prioritization  |
| `widget-status-priority`     | Displays status by priority                                                  | Status dashboards               |
| `widget-member-answer-status`| Member-level answer breakdown                                                | Team/participant analysis       |
| `widget-task-list`           | Lists tasks with status and details                                          | Action tracking                 |
| `widget-framework-domain-control` | Framework/domain/control mapping and status                            | Framework coverage              |
| `widget-top-strong-domain`   | Highlights top strong domains                                                | Strengths summary               |
| `widget-top-weak-domain`     | Highlights top weak domains                                                  | Weaknesses summary              |
| `widget-top-strong-control`  | Highlights top strong controls                                               | Control strengths               |
| `widget-top-weak-control`    | Highlights top weak controls                                                 | Control weaknesses              |
| `widget-minimal-control`     | Shows minimal control coverage                                               | Minimum requirements            |
| `widget-domain-control`      | Domain/control breakdown                                                     | Domain analysis                 |

Each widget is implemented in the corresponding report type’s dynamic widgets directory (e.g., `composables/widgets/dynamic/audit/index.js`).

#### Example Usage
To use a dynamic widget, set the `slug` in your section data (e.g., `widget-answer`) and ensure the report type is set in the config.

### Static Widgets
Static widgets provide reusable layout and content elements for reports. They are loaded via the `staticLoader` and include:

| Widget Type   | Description                                      |
|--------------|--------------------------------------------------|
| `cover`      | Report cover page with title, subtitle, logo, etc.|
| `title`      | Section or subsection title with optional border  |
| `paragraph`  | Paragraph of text with title                      |
| `list`       | Bulleted or numbered list                         |
| `break`      | Page break                                        |
| `chart`      | Simple chart (e.g., risk levels)                  |
| `text`       | Simple text block                                 |
| `column`     | Multi-column layout for complex content           |
| `table`      | Data table with headers and rows                  |

Each static widget is implemented in `composables/widgets/static/index.js` and can be customized via section data and options.

#### Example Usage
To use a static widget, set the `widgetType` in your config (e.g., `cover`, `title`, `table`) and provide the required section data.

---

### Components
- **PdfGenerator.vue**: Core component for assembling and exporting PDF reports.
- **forms/ConfigurationForm.vue**: UI for configuring report parameters.
- **forms/PreviewPdf.vue**: Preview the generated PDF before export.

### Composables
- **usePdfBuilder.js**: Functions for building PDF content and structure.
- **usePdfLayouts.js**: Manages different PDF layouts and templates.
- **widgets/**: Contains dynamic/static widget loaders for report sections:
  - `dynamic/`: Audit, compliance, maturity widgets (e.g., `audit-loader.js`)
  - `static/`: Static widgets for fixed report content

### Assets
- **fonts/vfs_fonts.js**: Font definitions for PDF rendering.

### Router
- **routes.js**: Defines routes for navigating between report types/views.

### Views
- **audit/index.vue**: Audit report view
- **compliance/index.vue**: Compliance report view
- **maturity/index.vue**: Maturity report view
- **risk/index.vue**: Risk report view
- **vulnerability/index.vue**: Vulnerability report view

### Entry Point
- **index.vue**: Renders the appropriate report view based on the current route.

---

## Usage & Integration

---

## Packages Used

The following packages are required or recommended for the `report-bi` module:

- **vue**: Core framework for building UI components.
- **vite**: Build tool for fast development and bundling.
- **pdfmake** or **jsPDF**: For generating PDF documents programmatically.
- **pdfjs-dist**: Used for rendering and previewing PDF files in the browser.
- **tailwindcss** (optional): For utility-first CSS styling.

### PDF Preview
- The module uses `pdfjs-dist` to preview generated PDF files within the application.
- For optimal performance and scalability, it is recommended to implement lazy loading for PDF pages in the preview component. This will improve user experience when viewing large documents.

---

1. **Import the Module**
   - Register the `report-bi` module in your application's router or module system.

2. **Configure Routes**
   - Use the routes defined in `router/routes.js` to enable navigation between report types.

3. **Generate Reports**
   - Use `PdfGenerator.vue` and related forms to configure, preview, and export reports.

4. **Customize Widgets**
   - Add or modify widgets in `composables/widgets/` to extend report content.

#### Example (Router Integration)
```js
import reportBiRoutes from './modules/app/report-bi/router/routes';
// ...
const routes = [
  // ...other routes
  ...reportBiRoutes,
];
```

---

## Extensibility & Customization

- **Add New Report Types**: Create a new folder in `views/` and define the corresponding Vue component and route.
- **Custom Widgets**: Implement new widgets in `composables/widgets/dynamic/` or `static/` and register them in the loader files.
- **PDF Layouts**: Extend `usePdfLayouts.js` to support new templates or layouts.
- **Forms**: Add new configuration or preview forms in `components/forms/` as needed.

---

## Technical Notes

### Best Practices
- Keep widgets modular and stateless. Use composables for shared logic. Follow Vue and project coding standards.

### Testing
- Test new widgets and layouts in isolation before integrating into main report flows.

---

---

## Contribution & Maintenance

1. Follow the project’s coding and documentation standards.
2. Document any new widgets, layouts, or report types added.
3. Write unit and integration tests for new features.
4. Update this documentation as the module evolves.

---

For questions or contributions, please contact the DiGRC development team.

---

## API Reference (Relevant to report-bi)

The following API methods from `src/services/API.js` are used directly by the code in `src/modules/app/report-bi`:

### Reporting & BI
- `controlsList(payload)`: List assessment controls for reports
- `controlsListLight(payload)`: Lightweight controls list for report sections

### PDF/Report Generation
- (Handled by local composables: `usePdfBuilder.js`, `usePdfLayouts.js`)

### Risk, Audit, Compliance, Maturity Data (if called directly in this module)
- (Add only if you have direct usage in this folder's code)

---
**Note:** Only APIs directly used in the code under `src/modules/app/report-bi` are listed here. All other endpoints are excluded for clarity.
