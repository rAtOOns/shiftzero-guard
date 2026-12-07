# ShiftZero Guard

ShiftZero Guard is a local-first security scanner for Visual Studio Code. This temporary public repository provides the client-demo build only.

## Install the demo build

1. Open the [v0.1.11-alpha release](https://github.com/rAtOOns/shiftzero-guard/releases/tag/v0.1.11-alpha).
2. Download `shiftzero-guard-0.1.11-alpha.vsix` and `SHA256SUMS`.
3. Verify the SHA-256 checksum.
4. In VS Code, open Extensions, choose the `...` menu, select **Install from VSIX...**, and choose the downloaded file.
5. Reload VS Code.
6. Open a Git repository, select the ShiftZero Guard shield in the Activity Bar, and choose **Security Dashboard**.

## Demo notes

- Use a Git repository as the workspace. A folder containing only the VSIX is not a scannable project.
- Scans run locally on the workspace host.
- No account is required.
- An **Incomplete** result is not a pass; open **Scan coverage** for the reason.

## Integrity

The release includes `SHA256SUMS`. The expected SHA-256 for the VSIX is:

`dd93963f8425c444a3b72bf0c1d6a0487e62d072554d2c18a09a076cbe31292d`

## Status

Alpha demonstration build. Do not use as a production release.
