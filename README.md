# Diagrams

Central repo for Excalidraw diagrams: one place for architecture, flows, and onboarding visuals. **Always commit the `.excalidraw` source and a rendered `.svg` next to it** so GitHub can preview the SVG and editors can reopen the source.

## Browse diagrams

| Diagram | Description |
| --- | --- |
| [API Gateway](./architecture/api-gateway-overview.svg) | Ingress + routing |
| [Checkout / payment flow](./flows/checkout-payment-flow.svg) | End-to-end checkout and payment |
| [New hire journey](./onboarding/new-hire-journey.svg) | Onboarding steps for new hires |

## Conventions

- **Folders:** Group by domain or team (`architecture/`, `flows/`, `onboarding/`, …).
- **Naming:** Descriptive, stable names — e.g. `flows/checkout-payment-flow.excalidraw` — not `diagram-final-v2-USE-THIS.excalidraw`.
- **Two files per diagram:** `name.excalidraw` + `name.svg` in the same directory.
- **README:** Add a row linking the new `.svg` whenever you add a diagram.

## Workflow

- **VS Code:** Install the Excalidraw extension, edit `.excalidraw` files locally, export SVG, commit both.
- **Web:** Use [excalidraw.com](https://excalidraw.com) and use Save to GitHub when you want to push from the browser.

After adding this table row and both files, open a PR to `main` like any other repo change.
