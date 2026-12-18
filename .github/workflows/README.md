# GitHub Actions workflows

- `publish.yml` builds the specification and publishes documentation from upstream `main` to GitHub Pages.
- `version-consistency.yml` installs the Python dependencies, runs the LinkML and version-check regression tests, verifies generated Reference property tables and checks current-release version references.
