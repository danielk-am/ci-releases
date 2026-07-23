# ci-releases

Public release channel for the Core Index WordPress plugin family
(`core-index` and the `ci-*` companions). Source lives elsewhere; this
repo only hosts release artifacts that the plugins' built-in updater
consumes via the GitHub API.

- One GitHub Release per plugin version, tagged `<slug>-v<version>`
  (e.g. `core-index-v1.7.1`), with the installable zip attached as
  `<slug>-<version>.zip`.
- Sites poll `/repos/danielk-am/ci-releases/releases` through the
  plugins' `Update URI` updater and update via the native WordPress
  update system.
