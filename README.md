# Diagrams

Central repo for Excalidraw diagrams. **Always commit the `.excalidraw` source and a rendered `.svg` next to it** so GitHub can preview the SVG and editors can reopen the source.

## Browse diagrams

| Diagram | Description |
| --- | --- |
| [Email campaign feed](./ingest/email-campaign-feed.svg) | Ingest path for email campaign data |
| [Attendance history](./historical/attendance-history.svg) | Historical attendance views / pipeline |

## Conventions

- **Folders:** Group by purpose (`ingest/`, `historical/`, …).
- **Naming:** Descriptive, stable names — not `diagram-final-v2-USE-THIS.excalidraw`.
- **Two files per diagram:** `name.excalidraw` + `name.svg` in the same directory.
- **README:** Add a row linking the new `.svg` whenever you add a diagram.

## Workflow

- **VS Code:** Install the Excalidraw extension, edit `.excalidraw` files locally, export SVG, commit both.
- **Web:** Use [excalidraw.com](https://excalidraw.com) and use Save to GitHub when you want to push from the browser.

After updating the table and both files, open a PR to `main` like any other repo change.
