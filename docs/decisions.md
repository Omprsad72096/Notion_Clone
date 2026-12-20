# Phase 1 decisions

These three decisions are approved. [Progress](progress.md) tracks implementation separately. Other choices remain open until their [implementation slice](implementation-plan.md).

## D1 — Local processes and Docker

Run PostgreSQL in Docker and run Spring Boot and React with Vite on the host. Defer full containerization until delivery.

**Why.** This keeps the database reproducible while allowing direct debugging and fast reloads.

**Trade-off.** Developers need local Java and Node runtimes. Delivery must separately verify container networking and clean-machine startup.

## D2 — One root environment file

Use one ignored `.env` at the repository root for local settings. Spring Boot explicitly imports it without a dotenv dependency. Keep safe placeholders in `.env.example`.

**Why.** Compose and the host backend share database settings without maintaining separate copies.

**Trade-off.** The import must resolve from the documented launch directory. Values must parse consistently in both tools. Secrets stay outside the frontend bundle.

## D3 — Vite development proxy

Use relative `/api` paths in Axios. Vite forwards those requests to Spring Boot during development, preserving the prefix.

**Why.** The browser sees one origin and the client avoids a hardcoded backend address.

**Trade-off.** Vite provides this routing only during development. Production routing remains open for delivery.
