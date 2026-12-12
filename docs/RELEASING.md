# Release process

This document describes how SONQIRA releases will be published on this repository. No release has been published yet.

## Versioning

SONQIRA uses [Semantic Versioning](https://semver.org): `MAJOR.MINOR.PATCH`. Tags are written `vMAJOR.MINOR.PATCH`, for example `v1.0.0`. Pre-release builds use a suffix such as `v1.0.0-beta.1` and are marked as pre-release on GitHub.

## What a release contains

- Signed installer for each supported platform.
- `SHA256SUMS.txt` listing the SHA-256 checksum of every published file.
- Release notes, mirrored in [CHANGELOG.md](../CHANGELOG.md).

Source code is not published. SONQIRA is proprietary software.

## Publication checklist

1. Build is produced from a tagged, reviewed commit in the private development repository.
2. Installer is code-signed. Confirm the signature is valid and names the SONQIRA publisher.
3. Generate `SHA256SUMS.txt` after signing, from the exact files to be uploaded.
4. Install and launch the signed build on a clean machine.
5. Create a draft release with the tag, the notes, the installers and `SHA256SUMS.txt`.
6. Review the draft. Check that no file contains secrets, internal paths or private data.
7. Publish the release, then update [CHANGELOG.md](../CHANGELOG.md) and the download link on [sonqira.com](https://sonqira.com).

## Verifying a download

Compare the SHA-256 checksum of the downloaded file with the value in `SHA256SUMS.txt`:

```powershell
Get-FileHash .\SONQIRA-Setup.exe -Algorithm SHA256
```

The installer must also show a valid digital signature from SONQIRA in its file properties.
