# Chimes JavaScript SDK

This repository contains the Node.js SDK for the Chimes ChMS API. The GitHub repository is `Chimes-CMS/chimes_javascript_sdk`, and the npm package is `chimes_sdk`. The public module should support `import * as Chimes from "chimes_sdk"` and expose the client as `Chimes.Client`. Ship TypeScript declarations with the JavaScript package.

## Tooling

- Run `mise install` from the repository root to install the pinned development tools in `mise.toml`.
- Run Node.js and npm commands through Mise, for example `mise exec -- node --version` and `mise exec -- npm --version`.
- Run the relevant build, type checks, and tests through Mise after they are added. Check changes to the public entry point with an installed npm tarball.

## API implementation

- Start with the v1 server-to-server integration API. Use a configurable API origin for self-hosted installations and keep credential handling explicit.
- Use the shared API contract for endpoint availability, authentication, permissions, media types, pagination, and write semantics. Keep examples and test fixtures synthetic and keep credentials out of source control and diagnostics.
- Add a method for each supported operation and verify the request and response against the contract. Use the API's documented reconciliation behavior for ambiguous write outcomes.

Track scope and delivery in the [SDK roadmap](https://github.com/Chimes-CMS/chimes_javascript_sdk/issues/1) and the [shared API contract issue](https://github.com/Chimes-CMS/chimes_javascript_sdk/issues/2).
