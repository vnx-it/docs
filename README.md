# Vanex Developer API — Swagger UI

Interactive API documentation for the **Vanex Client Portal** developer API,
generated from [`vanex_api_reference.md`](./vanex_api_reference.md).

The OpenAPI 3.0 specification lives in [`openapi.yaml`](./openapi.yaml) and is
rendered with [Swagger UI](https://github.com/swagger-api/swagger-ui).

## Endpoints covered

- **Authentication** — `POST /authenticate`
- **Local Shipments** — create shipment, track by waybill, tracking logs
- **Geography** — cities, sub-cities & shipping prices
- **International Shipments** — addresses, packages, wallet, shipping rates
- **Safe Storage** — products CRUD, warehouse in/out orders, inventory, lookups
- **Pickups** — book / list / cancel courier pickup requests

Base URL: `https://app.vanex.ly/api/v1` · Auth: HTTP Bearer token.

## Run locally

```bash
npm install      # downloads the Swagger UI assets into node_modules/
npm start        # serves at http://localhost:8080
```

Any static file server works — the site is just `index.html` + `openapi.yaml`
plus the vendored Swagger UI assets in `node_modules/swagger-ui-dist`.

## Editing the docs

Edit `openapi.yaml` and refresh the browser. No build step required.
