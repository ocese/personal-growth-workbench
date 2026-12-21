# Private Personal Workspace

A mobile-first four-section workspace: daily records, food and exercise,
volunteering, and experience notes. Code can be shared; records and originals
remain private to the signed-in account.

## Run and deploy

Use Node 24. Install the locked dependencies, then run `npm test` and
`npm run build`. Register your own Sites project and keep its generated
project ID in your own hosting configuration. Never reuse another user's Site ID.
Sites supplies ChatGPT sign-in, D1 and R2 bindings; apply the included schema-only
migrations through the supported deployment workflow. A public entry can support separate signed-in accounts; records remain account-scoped.

This is a Sites-hosted application, not a standalone authentication server.
Read SECURITY.md before using any other hosting environment. Its development
login simulator must never be exposed as production authentication.

## ChatGPT workflow

Publish your own Site, install and connect its generated plugin, then
use `prepare_record` and `commit_analyzed_record` after presenting the final
analysis in chat. Do not save ordinary discussion. Reuse event IDs and versions;
cross-section links require explicit confirmation. Raw image-first write shortcuts
are not exposed as ChatGPT tools.

`RecordCard` supports multi-photo galleries and original-image viewing. The same
event and stored originals can be shown in multiple explicitly approved views.
Website edits are read back through the same MCP data source. Refresh checks run
while the page is visible; this is not a promise of instantaneous push.

## Data and privacy

Records, images and exports are private. Import personal migration packages only
after signing into your own deployment; never commit them. Export a ZIP backup or
restorable JSON transfer package from Settings. Confirmed deletion removes records,
originals and history for the current account only.

An app manifest, PNG home-screen icons and a service worker provide a basic PWA
shell. Private API responses and photos are not cached for offline use.

See SECURITY.md and .env.example. The project is distributed under the MIT license;
third-party dependencies and included helper notices retain their own licenses.


## Source archive

The complete reviewed source export is available as [`personal-growth-workbench-source.zip`](./personal-growth-workbench-source.zip). It contains 181 archived entries and excludes personal records, photos, databases, secrets, runtime state, and Site-specific identifiers.

SHA-256: `9b08e0a43a2267f7d9f887e818129dd646a249ca22fa40cae79cdcf4d3ef264c`
