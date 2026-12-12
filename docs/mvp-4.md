# MVP-4: A brand per tenant (plan)

MVP-4 gives each tenant its own brand: its own colours, in light, dark and system themes, on every unit of
its pages. Each brand is made with the design system's `createBrand()`. Every MFE keeps working, and stays
testable, both integrated in the Shell and standalone on the Shell stub, in any brand. It builds on
[MVP-1](mvp.md), [MVP-2](mvp-2-sso.md) and [MVP-3](mvp-3.md), all tagged (`mvp-1`, `mvp-2`, `mvp-3`).

- **Additive and off by default.** With no brand settings, every unit looks and behaves as in MVP-3, in the
  `arun` brand, and MVP-1's criteria 1–14, MVP-2's criteria 1–17 and MVP-3's criteria 1–10 still pass.
- **One build for every tenant** (MVP-3): a brand is a setting, never a build.
- **Docker Desktop only.** Staging and production come later.
- **Done** on 2026-12-12: [phase 1](#phase-1-result), [phase 2](#phase-2-result). Every criterion below is
  met.

## Goals

1. **A brand per tenant:** `orga` and `orgb` each show their own brand on every page, in every unit.
2. **Both modes, any brand:** an MFE can be run and tested in a given brand integrated in the Shell and
   standalone on the Shell stub, and looks the same in both.
3. **Nothing lost:** the default tenant, the theme switcher, no-flash loading, lazy loading, fallbacks and
   every MVP-1 to MVP-3 check keep working unchanged.

## Terms

| Term            | Meaning                                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------------------- |
| Brand           | The design system's brand tier: the palette and the semantic tokens built on it, per theme. Chosen per tenant |
| Theme           | Light, dark or system. Chosen by each user with the Shell's switcher, as in MVP-1                             |
| Integrated mode | An MFE inside the Shell, through the router: on Docker, or locally on `localhost:3000`                        |
| Standalone mode | An MFE on the Shell stub with only its own servers, `standalone` or `standalone:dev` (MVP-1)                  |

## Vision change

The vision said "All clients use one common brand from the design system." MVP-4 is a subset of the vision,
so the vision changes first, in the same pull request as this plan:

| Section         | Today                                                                       | After                                                                                                                 |
| --------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Units           | All clients use one common brand from the design system.                    | All clients on a page use one brand from the design system: the tenant's. A tenant's brand is a setting, not a build. |
| Micro frontends | Each MFE can run **standalone** against a Shell stub, with theme switching. | Each MFE can run **standalone** against a Shell stub, with theme switching, in any tenant's brand.                    |

## What the design system gives

`@arun-dev/tokens` 1.0.0, from [arun-design-system](https://github.com/arun9483/arun-design-system):

- `createBrand({ name, seed })` returns a complete brand stylesheet from one seed colour: the 11-step
  palette, the neutrals and the semantic tokens, with the light, dark and system variants. A seeded palette
  is fitted so every pair in `CONTRAST_REQUIREMENTS` meets WCAG contrast in both themes.
- The published `@arun-dev/tokens/brands/arun` is `createBrand({ name: 'arun', seed: '#7c3aed' })`, byte for
  byte (its unit test guarantees it).
- **One brand per document, at `:root`** (architecture decision 2). Two brands on one page, and brands
  rescoped under `[data-brand]`, are ruled out: portaled popups would lose the tokens.
- Components and MFE styles read only semantic tokens, so they need no change for a new brand. Today no
  client's CSS reads the palette tier or a colour literal.

MVP-4 changes nothing in the design system and publishes no brand: it uses `createBrand()` and the published
`arun` brand from `@arun-dev/tokens` 1.0.0 as they are. A tenant's brand exists only in its settings and in its
Shell FES's response.

## Design

### The brand is a stylesheet the Shell FES serves

Today the Shell and the Shell stub build `@arun-dev/tokens/brands/arun` into their bundles. In MVP-4 both
take it out of the bundle and serve the brand as its own file:

1. At start, the Shell FES reads two settings, `BRAND_NAME` and `BRAND_SEED`.
   - Neither set: it serves the published `@arun-dev/tokens/brands/arun` file, unchanged.
   - Both set: it calls `createBrand({ name: BRAND_NAME, seed: BRAND_SEED })` once.
   - Only one set, or an invalid value: it refuses to start, as with any other required setting.
2. It serves the stylesheet at a content-hashed path, `/brand/<hash>.css`, as `immutable`. Any other path
   under `/brand/` is a 404. The router already sends `/brand/*` to the Shell (everything outside
   `/mfe/<name>`, `/api/<name>` and its own paths goes to `SHELL_URL`).
3. It adds `<link rel="stylesheet" href="/brand/<hash>.css">` to the page's `<head>`, where it already adds
   the app config. A stylesheet in the `<head>` blocks the first paint, so the page never shows the wrong
   brand, as the inline theme script already ensures for the theme.

Nothing changes on the page apart from where the tokens come from. The brand stylesheet is the only file that
declares brand and semantic tokens, so the order of the stylesheets does not matter. The theme switcher and
the `data-theme` attribute work as before, because every brand from `createBrand()` has all three variants.

**In line with the design system.** The browser never generates styles, and the stylesheet is
`createBrand()`'s output as is, declared at `:root`, one per page. Running `createBrand()` at server start
gives the same file a build script would write.

**Not in the app config.** The brand reaches the page as a stylesheet link, not as a field of the app config,
so MVP-3's allow-list (criterion 10) is unchanged. Brand values are public by design, and none is a secret.

**Changing a brand** is a settings change and a Shell FES restart. No image is rebuilt and no MFE is
redeployed. The new hash gives a new path, so no browser or edge cache serves the old brand; `index.html` is
already `no-cache`.

### Integrated mode

MFEs load no design-system CSS (MVP-1). They read the semantic tokens on `:root`, which the Shell's brand
stylesheet declares, so **every MFE shows the tenant's brand with no change to its code or build**. An MFE
team checks its MFE in a brand by running the shop with that brand:

- **Docker:** a tenant's settings file (`docker/tenants/<id>.env`), or `BRAND_NAME` and `BRAND_SEED` in
  `docker/.env` for the default stack.
- **Locally on `localhost:3000`:** `BRAND_NAME` and `BRAND_SEED` in the Shell FES's `.env`.

### Standalone mode

The Shell stub works as the Shell does. It drops the bundled `arun` brand and serves `/brand/<hash>.css` from
the same two settings, with the same validation and the same `<link>` in its page:

```sh
pnpm standalone -- --brand-name orga --brand-seed '#0284c7'
pnpm standalone:dev -- --brand-name orga --brand-seed '#0284c7'
```

- Flags `--brand-name` and `--brand-seed`. As for the stub's other settings, the environment overrides them:
  `SHELL_STUB_BRAND_NAME` and `SHELL_STUB_BRAND_SEED`, which can also go in `--env-file`.
- With neither set, the stub uses the `arun` brand, as today.
- The theme switcher, HMR in development mode and the login bypass work as before, in any brand.

MFEs gain no new code: each bumps `@arun-shop/shell-stub` and documents the two flags.

### Tenant settings

|              | Default          | `orga`                      | `orgb`                      |
| ------------ | ---------------- | --------------------------- | --------------------------- |
| `BRAND_NAME` | unset            | `orga`                      | `orgb`                      |
| `BRAND_SEED` | unset            | e.g. `#0284c7` (sky)        | e.g. `#15803d` (green)      |
| Brand        | published `arun` | `createBrand()` of its seed | `createBrand()` of its seed |

The seeds are examples. Each tenant picks its own in its settings file. `compose.tenant.yaml` passes both
settings to the tenant's Shell FES, and `tenants/<id>.env.example` lists them. The default stack sets
neither.

### Validation

**Accessibility is already guaranteed.** For any valid seed, `createBrand()` moves the shades until every
pair in `CONTRAST_REQUIREMENTS` passes in light and dark (e.g. yellow `#ffff00` gets a 700 of `#595900`), and
its tests check 480 seeds across the colour wheel. MVP-4 relies on this and adds nothing to it.

**The input format is checked by the Shell FES and the stub.** `createBrand()` expects trusted input from a
build script and does not check its format; in MVP-4 the input comes from settings and ends up in CSS.
Checked against `@arun-dev/tokens` 1.0.0:

| Setting      | Rule                                     | Passed to `createBrand()` unchecked                                                    |
| ------------ | ---------------------------------------- | -------------------------------------------------------------------------------------- |
| `BRAND_SEED` | `#rrggbb`, six hex digits                | `red` or `#12` give `--color-brand-700: #NaNNaNNaN`, with no error                     |
| `BRAND_NAME` | `[a-z][a-z0-9-]*`, at most 32 characters | Goes into a CSS comment as is: `x */ :root{--a:1} /*` ends the comment and adds a rule |

Before calling `createBrand()`, the Shell FES and the stub check both settings, and that both or neither are
set. On any failure they refuse to start with a message naming the setting and its rule, e.g.
`BRAND_SEED must be #rrggbb, got "red"`; they never fall back to the default brand.

### Where the code lives

| Repository                  | Change                                                                                                                                   | Release                       |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| `arun-design-system`        | None: `createBrand()` and the `arun` brand are used as they are                                                                          | —                             |
| `shop-shell`                | Shell FES checks the brand settings and serves the brand; the client drops the bundled brand; the stub does the same and takes the flags | `@arun-shop/shell-stub` 0.4.0 |
| `shop-catalog`, `shop-cart` | Stub bump; README: standalone in a brand                                                                                                 | —                             |
| `shop-mfe-platform`         | `BRAND_*` in tenant settings, `compose.tenant.yaml`, `.env.example`, README                                                              | —                             |
| `shop-router`               | None: `/brand/*` already goes to the Shell                                                                                               | —                             |
| `arun-web-foundation`       | None                                                                                                                                     | —                             |
| `arun-mfe-platform`         | Vision change, this plan, results                                                                                                        | —                             |

The Shell FES and the stub each read and check the two settings and call `createBrand()` directly, in about
20 lines with the same unit tests. Both live in `shop-shell`. A shared package for this little code would cost more
than it saves, and `@arun-dev/server` stays free of design-system code.

### Not in MVP-4

| Item                                              | Why                                                                                                                                                    |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| A tenant's name, logo or favicon                  | The colours are the design system's brand tier. The header's "Shop", the logo and the favicon are content, a feature of their own                      |
| A full palette or custom neutrals per tenant      | A seed always meets the contrast requirements; a palette passed in is used unchecked. Can be added later with `CONTRAST_REQUIREMENTS` checked at start |
| Fonts per tenant                                  | The tokens' font primitives are not part of a brand                                                                                                    |
| A brand per user, or switching brands in the page | One brand per document (design system decision 2). A tenant's users all see its brand                                                                  |
| A brand from an MFE                               | MFEs load no design-system CSS. The Shell, or the stub, owns the page's brand                                                                          |
| Staging and production                            | Docker Desktop only. Staging stays paused (MVP-3) and keeps the `arun` brand                                                                           |

## What could regress, and how it is kept

| MVP feature                                | Risk                                               | Kept by                                                                                            |
| ------------------------------------------ | -------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| MVP-1 13: standalone looks as in the Shell | Stub and Shell in different brands                 | Same settings, same code path; the e2e test compares both in a non-default brand too               |
| MVP-1 14: no flash of the other theme      | A brand loaded late would flash                    | The brand is a render-blocking `<link>` in `<head>`; the theme script is unchanged                 |
| MVP-1 2–4: lazy loading and budgets        | The brand leaves the bundle                        | Only CSS moves; the Shell's entry gets smaller; no chunk changes                                   |
| MVP-1 5: fallbacks                         | A missing brand file would leave the page unstyled | The brand is made at start, or the FES refuses to start; the Shell's health stays as is            |
| MVP-1 11: health and `version.json`        | None                                               | Unchanged                                                                                          |
| WCAG 2.2 AA                                | A tenant's colours could fail contrast             | `createBrand()` fits a seed to the contrast requirements; the axe tests run in each tenant's brand |
| MVP-3 4: same images for every tenant      | A brand built in                                   | The brand is a setting                                                                             |
| MVP-3 7: no tenant value in source         | Seeds in source                                    | Seeds live only in `tenants/*.env`; defaults are the published `arun` brand                        |
| MVP-3 10: allowed public fields            | New fields                                         | The brand is not in the app config                                                                 |

## Phases

The vision change is made with this plan.

1. **The Shell and the stub serve the brand.** The Shell FES and the stub check the settings and serve
   `/brand/<hash>.css`; the Shell's and the stub's clients drop the bundled brand; stub 0.4.0; Catalog and
   Cart bump the stub. With default settings, MVP-1's, MVP-2's and MVP-3's suites pass unchanged, plus the new
   tests for a non-default brand in both modes. Criteria 1–5 and 8. Done: [phase 1 result](#phase-1-result).
2. **A brand per tenant.** Brand settings for `orga` and `orgb`, `compose.tenant.yaml`, the tenant e2e tests;
   checks on both tenants side by side. Criteria 6 and 7. Then the `mvp-4` tag on every repository.
   Done: [phase 2 result](#phase-2-result).

Each phase is planned again before it starts, and the next starts only when asked.

## Phase 1 result

Done on 2026-12-12. The Shell FES and the Shell stub serve the brand; no client bundle contains one
(criteria 2–5 and 8).

| Repository   | Pull request                                    |
| ------------ | ----------------------------------------------- |
| shop-shell   | #27; #28 releases `@arun-shop/shell-stub` 0.4.0 |
| shop-catalog | #21                                             |
| shop-cart    | #21                                             |

- **Shell FES** (`fes/src/brand.ts`): `BRAND_NAME` and `BRAND_SEED` unset give the published `arun` file;
  both set give `createBrand({ name, seed })`, made once at start. It serves `/brand/<hash>.css` as
  `immutable` (other `/brand/*` paths are 404s) and links it from every page's `<head>`, before the app
  config.
- **Shell stub** 0.4.0: the same, from `--brand-name` and `--brand-seed` or `SHELL_STUB_BRAND_NAME` and
  `SHELL_STUB_BRAND_SEED`, in `standalone` and `standalone:dev`. Catalog and Cart only bump the stub and
  document the flags.
- **Validation** as planned: both or neither, name `[a-z][a-z0-9-]*` of at most 32 characters, seed
  `#rrggbb`; the FES and the stub stop at start with the setting named.
- `@arun-dev/tokens` 1.0.0 is a runtime dependency of the Shell FES and the stub. No design-system change.

**Checked**

- Unit tests: the FES's and the stub's brand modules and pages (FES 39, stub 37 tests).
- Local e2e: 106 passed, with a new `brand.spec.ts` (14 tests): a Shell FES and router of its own in a
  non-default brand; the Shell, Catalog and Cart integrated and standalone (built and development mode) in
  that brand, in light and dark with axe; the standalone MFE looks as it does in the Shell; the first HTML
  links one brand stylesheet in its `<head>`; bad settings stop the FES and the stub.
- Docker default stack with the new Shell image: MVP-1's suite 66 passed, 5 skipped (MVP-3's 65 and the new
  default-brand check: one stylesheet, the published `arun` file); MVP-2's `sso.spec.ts` 28 passed;
  `sso-check.sh --quick` 16 passed.
- The published stub 0.4.0, from Catalog and Cart: serves the given brand, and a bad flag stops it.
- Not yet run: the IdP-down test and MVP-3's tenant checks; both run in phase 2 with the tenants' brands.

**Found:** the client bundles declare no brand or semantic tokens, so the order of the brand stylesheet and
the bundled ones does not matter. In the stub the brand link comes before the bundled stylesheet, in the
Shell after it; both are in the `<head>`.

## Phase 2 result

Done on 2026-12-12. `orga` and `orgb` each run in their own brand, side by side, from the same images
(criteria 1, 3, 6 and 7).

| Repository        | Pull request |
| ----------------- | ------------ |
| shop-mfe-platform | #16          |
| shop-shell        | #29          |

- `compose.yaml` passes `BRAND_NAME` and `BRAND_SEED` to the Shell FES, empty by default (the `arun` brand).
  `tenants/orga.env.example` sets `orga` and `'#0284c7'` (sky), `tenants/orgb.env.example` `orgb` and
  `'#15803d'` (green). The seed is quoted, so Compose and `tenant.sh` read it alike.
- `tenants.spec.ts` takes each tenant's brand (`E2E_TENANT_A_BRAND`, `E2E_TENANT_B_BRAND`, as `name:#rrggbb`)
  and checks, for each tenant: the first HTML links one brand stylesheet in its `<head>`, `createBrand()` of
  its own settings, not the other's or `arun`'s; the Shell, Catalog and Cart show it on `:root`; no other
  brand stylesheet is ever requested.

**Checked** on Docker Desktop, every image rebuilt from `main`, both tenants behind the front door:

- `tenants.spec.ts`: 3 passed (MVP-3's login isolation and the new brand check for each tenant).
- On each tenant: MVP-2's `sso.spec.ts` 28 passed (with the tenant's `OIDC_REALM`), and the full
  `sso-check.sh`, all 20 checks.
- Criterion 3: orgb's seed changed in its settings file and `tenant.sh up orgb` run again: the same image,
  a new `/brand/<hash>.css` served through the front door with `createBrand()`'s colours; then restored.
- MVP-3 criterion 6: with orga's IdP stopped, orgb's `sso.spec.ts` 28 passed, and orga's 28 passed once it
  was back.
- `check-tenant-values.sh` passes (MVP-3 criterion 7). On the default stack, the IdP-down test passes.
- Not re-checked: MVP-3 criterion 9 (client errors resolve in each tenant's New Relic app, by hand); MVP-4
  changes neither source maps nor monitoring.

**Changed from the plan**

- The brand settings are in `compose.yaml`, not `compose.tenant.yaml`: a tenant's settings file already
  fills `compose.yaml`'s variables, and the default stack can then set a brand in `docker/.env` too.

**Found:** the local front door resolves `host.docker.internal` to an IPv4 and an IPv6 address, and the IPv6
one is unreachable on Docker Desktop. One failed attempt marks the tenant down for 10 s ("no live
upstreams"), so a burst of requests in that window fails: one of three orgb runs did. It dates from MVP-3 and
is not changed in MVP-4; `max_fails=0` on each tenant's upstream would fix it.

## Tests

| Where                         | What                                                                                                                                                                                                                                                                                                                                                              |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shell FES and stub unit       | No settings: the published `arun` file. Both set: `createBrand()`'s output. One set, a seed that is not `#rrggbb` (`red`, `#12`, `#12345g`), or a name outside the rule (`Orga`, `x */`, 33 characters): no start, with the setting named. The page holds exactly one brand `<link>` with the hashed path, served `immutable`; any other `/brand/*` path is a 404 |
| `shell.spec.ts`               | The default page has one brand stylesheet and `arun`'s tokens on `:root`; the theme switcher works as before                                                                                                                                                                                                                                                      |
| `mfes.spec.ts`                | Each MFE, integrated, follows the page's brand and theme, with no WCAG 2.2 AA violations, in `arun` and in a non-default brand                                                                                                                                                                                                                                    |
| `standalone.spec.ts`          | "Looks as it does in the Shell", run in `arun` and in a non-default brand; theme switching and axe in that brand; the same in development mode                                                                                                                                                                                                                    |
| `tenants.spec.ts`             | `orga` and `orgb` each show their own brand on `:root`, in the Shell and in each MFE; with JavaScript off, the first HTML already gives the tenant's tokens (no flash); neither loads the other's or `arun`'s stylesheet                                                                                                                                          |
| `sso.spec.ts`, `sso-check.sh` | Unchanged, against the default stack and each tenant                                                                                                                                                                                                                                                                                                              |

## Success criteria

1. With default settings, MVP-1's criteria 1–14, MVP-2's criteria 1–17 and MVP-3's criteria 1–10 pass
   unchanged, and the page looks as in MVP-3.
2. No client bundle contains a brand. The Shell and the stub each serve exactly one brand stylesheet per page,
   unmodified `createBrand()` output or the published `arun` file, declared at `:root`.
3. Changing a tenant's brand needs only its settings and a Shell FES restart: no image is rebuilt, and no MFE
   is redeployed.
4. Integrated, every MFE shows the page's brand in light, dark and system themes, with no WCAG 2.2 AA
   violations, and with no change to the MFE's code.
5. Standalone on the stub, every MFE can be run in any brand, in both `standalone` and `standalone:dev`, and
   looks as it does in the Shell in that brand.
6. `orga` and `orgb` run side by side, each in its own brand, from the same images; neither page loads the
   other's or the default brand.
7. The first paint shows the tenant's brand and the user's saved theme, with no flash of either.
8. The Shell FES and the stub reject a `BRAND_SEED` that is not `#rrggbb`, a `BRAND_NAME` outside
   `[a-z][a-z0-9-]*` (at most 32 characters), and only one of the two set: they stop at start with a message
   naming the setting, and never serve a page without a brand or with the default in its place.
