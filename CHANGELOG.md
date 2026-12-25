# CHANGELOG

## Emoji Cheatsheet
- :pencil2: doc updates
- :bug: when fixing a bug
- :rocket: when making general improvements
- :white_check_mark: when adding tests
- :arrow_up: when upgrading dependencies
- :tada: when adding new features

## Version History

### Pending Release

### v1.6.0 - 2026-12-25

- :bug: A very large email could stall the Layer in the location parser - only the first 100 KB of text, or 200 KB of HTML, is parsed
- :bug: A timezone named `constructor` threw in place of being reported as unknown
- :arrow_up: Update `@tak-ps/node-safeurl` to v1.11.0 - guards the connect address against DNS rebinding and drops credential headers on a cross-origin redirect
- :rocket: Pass the tag name to the release workflow through the environment & add a `.dockerignore`

### v1.5.0

- :arrow_up: Update Core Dependencies

### v1.4.0 - 2026-11-17

- :arrow_up: Migrate to TS7 for blazing build times
- :arrow_up: Migrate off ESLint onto OXLint for blazing lint times
- :bug: Fix numerous small bugs in the codebase surfaced by OXLint

### v1.3.0

- :arrow_up: Update `@tak-ps/etl` to 11.x - Output schemas are published as named schemas, as required by CloudTAK v14

### v1.2.0

- :arrow_up: Update Core Dependencies

### v1.1.0

- :arrow_up: Update Core Dependencies
- :tada: Receive carrier location emails via the `Email` invocation of `@tak-ps/etl@10.22` & submit each location as a point with a circle of its uncertainty
- :tada: Add the `tmobile` parser for T-Mobile location emails
- :tada: Add the `Uncertainty` option to disable the uncertainty circle
- :white_check_mark: Add parser, time zone, feature & email tests
- :rocket: Build & push via `cloudtak-etl` so `capabilities.json` is annotated onto the OCI manifest
- :tada: Add starter `capabilities.json`
- :arrow_up: Update Github Actions to current versions & run build/test in CI

### v1.0.0

- :rocket: Initial Approach
