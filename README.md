# OpenCow Tool Releases

Public binary release carrier for OpenCow tools whose source repositories are
not always public at release time.

Artifacts are grouped by tool and version:

```text
artifacts/<tool>/<version>/
```

Each archive or package should have a sibling `.sha256` file. GitHub releases
on this repository should use tool-scoped tags, for example
`potassium-0.0.2`, so multiple tools can share this public release repo without
tag collisions.

## Current Artifacts

- `artifacts/potassium/0.4.0/` - Potassium CLI `pot` 0.4.0 for macOS
  universal, Linux x86_64, and Linux ARM64.

## Release Docs

- [Potassium release runbook](docs/potassium-release.md)
