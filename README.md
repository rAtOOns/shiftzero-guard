# ShiftZero Guard

ShiftZero Guard is a local-first security scanner for Visual Studio Code. It scans source code, staged changes and supported dependencies without requiring an account.

> [!IMPORTANT]
> **Complete setup blocks commits inside VS Code.** After the VSIX, CLI and repository hook are installed, ShiftZero Guard blocks both the VS Code Source Control commit button and `git commit` in the VS Code integrated terminal. It also blocks commits from an external terminal.

> [!NOTE]
> Installing only the VSIX enables scanning and findings, but not Git enforcement. Full protection requires two additional actions: install the CLI once on the machine, then enable the hook once in each repository.

This public repository contains the client demonstration build. It is an alpha release, not a production release.

## Downloads

Open [ShiftZero Guard 0.1.12 Alpha](https://github.com/rAtOOns/shiftzero-guard/releases/tag/v0.1.12-alpha) or download the files directly:

- [`shiftzero-guard-0.1.12-alpha.vsix`](https://github.com/rAtOOns/shiftzero-guard/releases/download/v0.1.12-alpha/shiftzero-guard-0.1.12-alpha.vsix) — VS Code scanner and interface.
- [`shiftzero-guard-cli-0.1.12.tgz`](https://github.com/rAtOOns/shiftzero-guard/releases/download/v0.1.12-alpha/shiftzero-guard-cli-0.1.12.tgz) — commit protection for Source Control and terminal commits.
- [`SHA256SUMS`](https://github.com/rAtOOns/shiftzero-guard/releases/download/v0.1.12-alpha/SHA256SUMS) — integrity checksums for both packages.

## Protection at a glance

| Behaviour | Complete setup: VSIX + CLI + hook | VSIX only |
| --- | :---: | :---: |
| Scan and show findings in VS Code | ✅ Yes | ✅ Yes |
| Check the next commit automatically | ✅ Yes | ✅ Yes |
| Scan on save | ✅ Yes | ✅ Yes |
| **Block the VS Code Source Control commit button** | **✅ Yes** | ❌ No |
| **Block `git commit` in the VS Code integrated terminal** | **✅ Yes** | ❌ No |
| **Block `git commit` in an external terminal** | **✅ Yes** | ❌ No |

**Why the hook is required:** inside VS Code, both Source Control and the integrated terminal invoke Git. Once installed for that repository, the same pre-commit hook blocks both paths. It also blocks commits made from an external terminal.

The settings **Check next commit automatically** and **Scan on save** keep detection current. They do not control Git and therefore cannot block a commit without the repository hook.

## Windows quick start

### 1. Verify the downloads

Open PowerShell in the download directory:

```powershell
cd $env:USERPROFILE\Downloads
Get-FileHash .\shiftzero-guard-0.1.12-alpha.vsix -Algorithm SHA256
Get-FileHash .\shiftzero-guard-cli-0.1.12.tgz -Algorithm SHA256
```

Compare the results with `SHA256SUMS` or the values in [Integrity](#integrity).

### 2. Install the VSIX

1. Open Visual Studio Code.
2. Open **Extensions**.
3. Select the `...` menu and choose **Install from VSIX...**.
4. Select `shiftzero-guard-0.1.12-alpha.vsix`.
5. Reload Visual Studio Code.
6. Open a Git repository and select the ShiftZero Guard shield in the Activity Bar.

At this point scanning works, but commit blocking is not enabled yet.

### 3. Install the CLI once on the machine

Node.js 24 or later is required.

```powershell
node --version
cd $env:USERPROFILE\Downloads
npm install --global --ignore-scripts .\shiftzero-guard-cli-0.1.12.tgz
```

Close and reopen Visual Studio Code, then verify the command:

```powershell
shiftzero-guard --help
```

### 4. Enable blocking once per repository

Run these commands from the Git repository that needs protection:

```powershell
cd C:\path\to\your\repository
shiftzero-guard hook install --mode enforce
shiftzero-guard hook status
```

Expected status:

```text
ShiftZero Guard hook: installed.
```

The same hook now protects all three commit paths for this repository:

- VS Code Source Control.
- `git commit` in the VS Code integrated terminal.
- `git commit` in an external terminal.

## Expected blocking behaviour

When staged changes contain a blocking finding, Source Control displays:

```text
Git: ShiftZero Guard: block; analysis complete.
```

The terminal displays:

```text
ShiftZero Guard: block; analysis complete.
ShiftZero Guard: commit blocked because staged changes did not pass security checks.
Run "shiftzero-guard check --staged --verbose" for details.
```

The commit is not created, and the affected files remain staged so they can be fixed and checked again.

## macOS and Linux

Install the same CLI package with Node.js 24 or later:

```bash
npm install --global --ignore-scripts ./shiftzero-guard-cli-0.1.12.tgz
shiftzero-guard hook install --mode enforce
shiftzero-guard hook status
```

Run the hook commands inside each repository that needs commit protection.

## Troubleshooting

### `shiftzero-guard` is not recognized or command not found

Installing only the VSIX does not install the CLI. Install `shiftzero-guard-cli-0.1.12.tgz`, restart Visual Studio Code and open a new terminal.

On Windows, check npm's global command directory:

```powershell
$npmPrefix = npm config get prefix
$npmPrefix
Get-ChildItem $npmPrefix -Filter "shiftzero-guard*"
$env:Path = "$npmPrefix;$env:Path"
shiftzero-guard --help
```

The final `PATH` command affects only the current PowerShell session. If it fixes the problem, add the displayed npm prefix to the Windows user `PATH`, then restart Visual Studio Code.

### Runtime is unsupported

Run `node --version`. ShiftZero Guard requires Node.js 24 or later.

### Scanning works but commits are not blocked

Run this command from the repository root:

```powershell
shiftzero-guard hook status
```

If blocking is not installed, run:

```powershell
shiftzero-guard hook install --mode enforce
```

### No repository is detected

Open the Git repository itself as the VS Code workspace. A folder containing only the downloaded VSIX is not a scannable project.

### The result is Incomplete

Incomplete never means Pass. Open **Coverage and Logs** in ShiftZero Guard to review missing inputs, unsupported tooling, timeouts or unavailable advisory data.

## Security model and limitations

- Scanning runs locally on the workspace host.
- No ShiftZero Guard account is required.
- Secret values are masked in findings and output.
- ShiftZero Guard does not contact credential providers to validate secrets.
- A local Git hook can be bypassed deliberately with `git commit --no-verify`.
- Production repositories should also require the ShiftZero Guard CI check on a protected branch so bypassed commits cannot merge.

## Remove commit protection

From the protected repository:

```powershell
shiftzero-guard hook uninstall
```

To remove the machine-wide CLI:

```powershell
npm uninstall --global shiftzero-guard-cli
```

The VSIX can be removed separately from the VS Code Extensions view.

## Integrity

Expected SHA-256 values for version 0.1.12 Alpha:

```text
8f0b54f86db366ad310212a686c146e21b93acb4946b88eeacaea1e9f647333a  shiftzero-guard-0.1.12-alpha.vsix
7aed9af1019d09bd99105af5d886edca265c932688565dbdf8437709d9bfc488  shiftzero-guard-cli-0.1.12.tgz
```

## Status

Alpha demonstration build. Do not use as a production release.
