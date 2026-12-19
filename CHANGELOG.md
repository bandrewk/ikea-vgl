# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [2.0.6] - 2026-12-19

### Security

- vite 8.3.4 → 8.4.4. Closes GHSA-p4f5-76q4-ffq7, a critical advisory
  about remote code execution through the network-exposed development
  server. The shipped app never used it.
- undici 8.11.2 → 8.12.3 (pulled in by jsdom, used only in tests). Closes
  eight Dependabot alerts, including a TLS certificate-validation bypass.
  The shipped app never used it.
- write-excel-file 4.1.1 → 4.1.20. The archiver-node 9 that comes with it
  drops the minimatch 10 chain four moderate advisories flagged (glob
  denial of service and escaping edge cases). No release ever shipped the
  vulnerable chain.

### Changed

- Dependency updates: react and react-dom 19.3.0 → 19.3.1, lucide-react
  1.54 → 1.93, recharts 3.10 → 3.11, read-excel-file 9.3.12 → 9.3.29,
  @fontsource/inter 5.3.0 → 5.3.2, @types/react 19.3.0 → 19.3.4,
  @vitejs/plugin-react 6.1.2 → 6.2.1, vitest and @vitest/coverage-v8
  5.0 → 5.1, msw 3.0.2 → 3.0.4 and @testing-library/user-event 14.6.7 →
  14.6.8. All minor or patch, with no behaviour change.

## [2.0.5] - 2026-10-18

### Added

- Visitor counter in the footer, served by the site's own `counter.php`. It
  counts page loads and stores nothing about the visitor.

### Changed

- The live EUR/PLN rate is fetched on the first article lookup instead of on
  page load, so opening the site makes no third-party requests.
- The product list and theme are only saved in the browser once the user
  changes something; a first visit stores nothing.
- msw 2.15 → 3.0 (used only in tests).

### Removed

- Google Analytics, including its cookies and CSP entries.

### Fixed

- A PL price could be converted with the fallback rate if the live rate
  arrived while the PL request was still pending.

## [2.0.4] - 2026-10-12

### Changed

- Dependency updates: react and react-dom 19.2.8 → 19.3.0, lucide-react
  1.33 → 1.54, read-excel-file 9.3.10 → 9.3.12, vite 8.2.2 → 8.3.4,
  @vitejs/plugin-react 6.1.1 → 6.1.2, jsdom 30.0.1 → 30.1.2, and @types/react
  and @types/react-dom → 19.3.0. All minor or patch, with no behaviour change.
- vitest and @vitest/coverage-v8 4.1 → 5.0. The test setup now loads
  `@testing-library/jest-dom/vitest`, since Vitest 5 no longer picks up the
  matcher types from the default entry. Dependabot bumps the vitest packages
  as one group from now on.

### Security

- undici 8.10.0 → 8.11.2 (pulled in by jsdom, used only in tests). Closes
  seven Dependabot alerts, two of them high. The shipped app never used it.

## [2.0.3] - 2026-09-07

### Changed

- Dependency updates: lucide-react 1.31 → 1.33, @testing-library/react
  16.3.2 → 16.3.3, @testing-library/user-event 14.6.4 → 14.6.7,
  @types/react-dom 19.2.4 → 19.2.7, @vitejs/plugin-react 6.0.5 → 6.1.1, and
  vite 8.2.1 → 8.2.2. All minor or patch, with no behaviour change.
- The hardcoded fallback exchange rate `EUR_TO_PLN_RATE_AVG` was refreshed
  from 4.2593 to 4.3148. It only takes effect when the Frankfurter API is
  unreachable; the old value had drifted about 1.3 percent from the live rate.

## [2.0.2] - 2026-08-15

### Changed

- Major dependency updates: React 18 → 19, Recharts 2 → 3, TypeScript 5.9 → 7,
  lucide-react 0.468 → 1.31, jest-dom 6 → 7, and the GitHub Actions used by the
  workflows (checkout v4 → v7, setup-node v4 → v7, FTP-Deploy 4.3.5 → 4.4.0).
- The GitHub link in the footer uses an inlined mark, since lucide removed its
  brand icons in v1. The footer looks unchanged.
- Node floor raised to ^22.22.2 || ^24.15.0 || >=26.0.0. jsdom 30 and jest-dom 7
  both dropped Node 20.

## [2.0.1] - 2026-08-15

### Fixed

- Live exchange rate was silently broken: `api.frankfurter.app` now redirects to
  `api.frankfurter.dev` and the redirect carries no CORS headers, so every rate
  lookup failed and the app fell back to the hardcoded average (4.2593 instead
  of the actual 4.3068 — every PL price and discount off by roughly 1 %).
  Switched to the new endpoint and updated the CSP.
- Test suite failed on Node 22 and newer: Node's experimental global
  `localStorage` stays undefined without `--localstorage-file` and shadows the
  jsdom implementation, breaking 41 of 105 tests. The test setup now restores a
  Storage-compatible implementation when that happens.
- Excel export tests replaced the global `URL` with a plain object, which
  dropped its constructor and broke unrelated code calling `new URL(...)`.

### Changed

- Replaced SheetJS (`xlsx`) with `write-excel-file` and `read-excel-file`. The
  two high-severity advisories against `xlsx` have no fix on the npm registry,
  since the patched releases were never published there. Excel files keep the
  same two sheets and column headers, and files written by earlier versions
  still import. The Excel chunk drops from 424 kB to 134 kB (141 kB → 37 kB
  gzipped) and splits so export and import load separately.
- Upgraded the test and build toolchain: Vitest 2 → 4, Vite 6 → 8, jsdom 25 → 30,
  plus minor bumps for MSW, user-event and Fontsource. Together with the SheetJS
  replacement this clears every advisory reported by `npm audit`.
- CI and CD now run on Node 24, and CI also runs for pull requests against
  `development`.

### Added

- Dependabot configuration for npm and GitHub Actions, targeting `development`.
- Tests for the Excel export and import, which previously had none: a full
  round trip and a check that columns are matched by header name.
- `engines` field pinning the Node floor the toolchain actually requires
  (^20.19.0 || >=22.12.0).

## [2.0.0] - 2026-03-20

### Added

- Complete rewrite in React 18 + TypeScript with Vite
- Bento-grid UI layout with CSS Modules and design tokens
- Dark/light theme toggle
- Item quantity support (qty +/-)
- Sortable item grid (by discount, price, or name)
- CSV & Excel export/import with live price refresh on import
- Price comparison bar chart (Recharts)
- Example kitchen demo with 49 real METOD/VEDDINGE articles
- Missing-PL-item warning in stats
- Content Security Policy
- CI workflow (type check, tests, build)
- CD workflow (type check, tests, build, FTP deploy)
- 105 tests with Vitest, Testing Library, and MSW

### Changed

- Migrated from vanilla JavaScript to React + TypeScript
- Replaced manual DOM manipulation with component architecture
- Switched build tooling to Vite

### Removed

- Legacy vanilla JS source files

## [1.0.3] - 2026-03-17

### Fixed

- IKEA API integration: updated product price field path to match current API response structure

### Added

- Live EUR/PLN exchange rates from ECB via frankfurter.app (with hardcoded fallback)
- Exchange rate display in footer with ECB attribution
- Retired/discontinued product handling ("Nicht mehr verfügbar")
- GitHub link in footer

### Changed

- License changed from GPL-3.0 to AGPL-3.0
- README rewritten with features, usage notes, and IKEA trademark disclaimer
- Updated copyright to 2022-2026
- Updated favicon and logos

## [1.0.2] - 2022-06-20

### Added

- New responsive layout
- Persistent storage of items

### Changed

- Updated EUR/PLN exchange rate to the average of 2022

### Fixed

- Minor fixes

## [1.0.1-beta] - 2022-05-14

### Added

- Initial release
- IKEA product lookup by article number
- Side-by-side DE/PL price comparison
- Automatic PLN to EUR conversion
- Demo mode with pre-loaded example products
