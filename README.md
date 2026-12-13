# arun-mfe-platform

Micro frontend platform and infrastructure analysis.

This repository contains **only documentation and figures**. Code lives in separate repositories.

- [Vision](docs/vision.md): requirements that are independent of technology, framework and library.
- [MVP](docs/mvp.md): the MVP (POC) and the technology decisions behind it. Frozen at tag `mvp-1`.
- [MVP-2: single sign-on](docs/mvp-2-sso.md): login with an identity provider, built on MVP-1. Done, tagged `mvp-2`.
- [MVP-3: shared packages and isolated tenants](docs/mvp-3.md): shared code moved into npm packages, and each tenant run with its own IdP and domains. Done, tagged `mvp-3`.
- [MVP-4: a brand per tenant](docs/mvp-4.md): each tenant's own brand, made with the design system's `createBrand()`, on every unit. Done, tagged `mvp-4`.

## Architecture decisions

| ADR                                                  | Decision                                      | Status   |
| ---------------------------------------------------- | --------------------------------------------- | -------- |
| [0001](docs/adr/0001-shop-router-placement.md)       | Keep `shop-router` separate from `shop-shell` | Accepted |
| [0002](docs/adr/0002-authentication-architecture.md) | Authentication architecture                   | Accepted |
| [0003](docs/adr/0003-session-cookies.md)             | Session cookies                               | Accepted |
| [0004](docs/adr/0004-idp-adapter.md)                 | IdP adapter                                   | Accepted |
| [0005](docs/adr/0005-backend-to-backend-access.md)   | Backend-to-backend access                     | Accepted |
