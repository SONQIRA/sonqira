# Releases

No release has been published yet. This page describes how SONQIRA releases will be identified and verified.

## Versioning

SONQIRA uses [Semantic Versioning](https://semver.org): `MAJOR.MINOR.PATCH`. Release tags are written `vMAJOR.MINOR.PATCH`, for example `v1.0.0`.

## What a release contains

- The Windows installer.
- `SHA256SUMS.txt`, listing the SHA-256 checksum of every published file.
- Release notes, mirrored in [CHANGELOG.md](../CHANGELOG.md).

Source code is not published. SONQIRA is proprietary software.

## Verifying a download

Compare the SHA-256 checksum of the downloaded file with the value in `SHA256SUMS.txt`:

```powershell
Get-FileHash .\<installer>.exe -Algorithm SHA256
```

Only download SONQIRA from [sonqira.com](https://sonqira.com).
