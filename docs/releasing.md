# Releasing

whodis is published to npm as `whodiskit` by the `Release` workflow
(`.github/workflows/release.yml`). It runs only when a GitHub release is
published. Merging to `main` never publishes.

The workflow uses npm trusted publishing. GitHub Actions proves its identity to
npm with a short-lived OIDC token, so no npm token is stored anywhere. Every
published version gets a provenance statement that links it to the commit and
workflow run.

## One-time setup

1. On GitHub, create an environment named `npm` (Settings, Environments). To
   limit it, add a deployment tag rule `v*`.
2. On npmjs.com, open the `whodiskit` package, then Settings, Trusted
   Publisher, GitHub Actions. Enter:
   - Organization or user: `Levo-Studio`
   - Repository: `whodis`
   - Workflow filename: `release.yml`
   - Environment: `npm`
3. In the same settings, under Publishing access, choose "Require two-factor
   authentication and disallow tokens". Revoke any old automation tokens.

## Publishing a version

1. Bump `version` in `package.json` in a pull request and merge it.
2. On GitHub, create a release with the tag `v<version>`, for example `v1.2.0`,
   targeting `main`, and publish it.
3. The workflow checks that the tag matches `package.json`, runs the syntax and
   CLI checks, and publishes. A mismatch stops it before anything is published.

Releases marked as pre-release are not published to npm.
