# Install and launch

**Build from source, launch the app by its path, and keep exactly one Harbor running.**

## Requirements

* macOS 15 or later, Xcode 16 or later.
* Signing decides how often macOS asks for Keychain access:

| Signing | Where Harbor's copies live | Keychain prompts | iCloud sync |
| -- | -- | -- | -- |
| None (ad hoc) | login keychain | once per credential after every rebuild | no |
| Apple Development (free Apple ID) | login keychain | once per credential; again on certificate renewal | no |
| Developer ID (paid account, profile in `signing/`) | data-protection keychain | none | yes, per credential |

## Build and install

```sh
git clone https://github.com/DevGTSolution/credential-harbor.git
cd credential-harbor
zsh build-app.sh --install    # → ~/Applications/Credential Harbor.app
```

On first launch the app installs the CLI to `/Users/Shared/CredentialHarbor/bin/harbor`, and the build links it to `~/.local/bin/harbor`.

## Launch

1. Open `~/Applications/Credential Harbor.app`. It starts in the menu bar (shield icon), not the Dock.
2. Menu bar icon → **Open Credential Harbor**.
3. **Settings → Launch at login**: turn on **Start Credential Harbor in the menu bar at login**.
4. Check the CLI: `harbor --version` prints the version and build. If the command is not found, check whether `~/.local/bin` is on your shell’s `PATH` and whether the CLI was installed.

**On a new Mac**, if your other Macs have a Harbor backup in iCloud Drive, Harbor offers **Set up from another Mac?** the first time you open its window. Choose a Mac, or **Set Up as New**. See [Backup and follow a Mac](Backup-and-follow-a-Mac).

**Launch by path, not by bundle ID.** Old rollback copies of Harbor can stay registered with macOS under the same bundle ID. Launching by ID (`open -b …`), or an old CLI that auto-launches the app by ID, can start an old copy instead of the current one. Since 1.7 a second 1.7 copy brings the running one forward and quits, but older builds still take over. Always use the full path:

```sh
open "$HOME/Applications/Credential Harbor.app"
```

## Updating

1. Quit Harbor from the menu bar (this cuts every agent off until it's back).
2. `zsh build-app.sh --install` from the new source.
3. Relaunch by path.
4. Confirm only one Harbor is running and the CLI matches: `pgrep -fl "Credential Harbor"`, `harbor --version` and `harbor doctor`.
5. Switching to a Developer ID build changes the bundle ID: turn **Launch at login** on again.

## Rollback copies

`deploy-mac.sh` keeps the previous app in `~/Library/Application Support/CredentialHarbor-rollback/`. Keep it for rollback, but don't let it run alongside the current app (see [Troubleshooting](Troubleshooting)).

