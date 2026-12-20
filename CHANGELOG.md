# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.2] - 2026-12-17

### Changed

- **Editor dependencies** — GraphiQL moves from 5.2.4 to 5.4.0 with `@graphiql/react` 0.39.1 (coupled pair bump), `@graphiql/plugin-explorer` from 5.1.3 to 5.1.5 and `graphql` from 16.11.0 to 16.15.0. The editor bundle was rebuilt.

### Security

- The DOMPurify copy embedded in the editor bundle moves from 3.4.17 to 3.5.1 (GHSA-qm7q-q8h9-jg8q, GHSA-hrxw-jjj6-2g2j, `SAFE_FOR_TEMPLATES` bypasses). The editor does not use `SAFE_FOR_TEMPLATES`; the update follows the advisories anyway.

### Added

- Spanish, French and Portuguese interface texts. The catalogues were already in the source and now reach the browser with the rebuilt bundle.

### Fixed

- Leaving the studio page while the editor is still loading no longer throws `mountStudioEditor requires a container element`.
- Leaving the studio page no longer logs React's warning about unmounting a root while React is still rendering.

## [1.0.1] - 2026-11-09

### Changed

- A fresh installation is inactive until an administrator activates it, so installing the plugin no longer opens the internal `/api/v1/graphql` endpoint on a production instance by itself. Existing installations stay active; if you do not need the studio on a production instance, deactivate it once.

## [1.0.0] - 2026-11-01

The initial public release of the GraphQL Studio plugin.

### Added

- An editor page with schema introspection and live queries for exploring the Core GraphQL API from the browser, with a Tools nav item.
- Saved-query load and save from the editor, using the Core saved-query endpoints and the caller's own permissions.
- Activating the plugin is what serves the HTTP GraphQL endpoint in a production deployment; deactivating it hides the endpoint again.

**Compatibility:** plugin version 1.0.0 requires IndraMesh Core 1.0.0.
It declares `api_version` 1.0.0.
