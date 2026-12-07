# ShiftZero Guard

ShiftZero Guard is a local-first security scanner for Visual Studio Code. This temporary public repository provides the client-demo build only.

## Install the demo build

1. Open the [v0.1.12-alpha release](https://github.com/rAtOOns/shiftzero-guard/releases/tag/v0.1.12-alpha).
2. Download `shiftzero-guard-0.1.12-alpha.vsix` and `SHA256SUMS`.
3. Verify the SHA-256 checksum.
4. In VS Code, open Extensions, choose the `...` menu, select **Install from VSIX...**, and choose the downloaded file.
5. Reload VS Code.
6. Open a Git repository, select the ShiftZero Guard shield in the Activity Bar, and choose **Security Dashboard**.

## Enable commit blocking

The VSIX provides scanning and the VS Code interface. **Check next commit automatically** and **Scan on save** keep findings current, but they do not control Git. Terminal and Source Control commit blocking use the separate CLI and repository hook.

1. Install Node.js 24 or later.
2. Download `shiftzero-guard-cli-0.1.12.tgz` from the same release.
3. Run `npm install -g --ignore-scripts ./shiftzero-guard-cli-0.1.12.tgz`.
4. From the repository to protect, run `shiftzero-guard hook install --mode enforce`.
5. Stage a change and commit through either Source Control or `git commit`.

Strong API credentials now block the commit. Local hooks can be bypassed with `--no-verify`, so production repositories should also require the ShiftZero Guard CI check on protected branches.

## Demo notes

- Use a Git repository as the workspace. A folder containing only the VSIX is not a scannable project.
- Scans run locally on the workspace host.
- No account is required.
- An **Incomplete** result is not a pass; open **Scan coverage** for the reason.

## Integrity

The release includes `SHA256SUMS`. The expected SHA-256 for the VSIX is:

`8f0b54f86db366ad310212a686c146e21b93acb4946b88eeacaea1e9f647333a`

## Status

Alpha demonstration build. Do not use as a production release.
