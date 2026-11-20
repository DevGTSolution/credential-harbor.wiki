# Activity and settings

## Review requests

Open **Activity** to see which agent requested which credential and the reported exit code. The menu-bar menu also shows recent requests. Harbor does not log secret values. Activity helps review requests, but Harbor is not a sandbox: grant access only to agents you trust. See [Security model](Security-model).

![Activity with no requests recorded](assets/activity-empty.png)

*The demo Activity page has no activity yet. This illustrates the empty log, not a successful call or denial test.*

## Pause or remove access

- **One agent, temporarily:** open the agent and enable **Paused**.
- **One credential grant:** untick that credential on the agent.
- **All agents:** enable **Settings → Pause all**. Requests are denied without deleting grants.
- **Stop the broker:** quit Harbor. Closing its window does not quit it.

Removing a Harbor grant does not revoke the credential at its external provider.

## Replace credentials and agent keys

Use **Replace secret** on a credential to update Harbor's stored value while retaining its name, notes and grants. If the external service requires rotation, update the credential there too.

Use **Replace key** on an agent to issue a new Harbor key. Harbor rewrites its managed key file. Config-based agents need the replacement key and a restart; verify that other consumers reload the updated file. Never paste keys into prompts or include them in documentation screenshots.

## Everyday settings

Settings includes launch at login, notifications, activity retention, theme, Pause all and Containers. Enable launch at login if Harbor should be available after sign-in. Unattended commands still require the app to be running; see [Jobs and containers](Jobs-and-containers).

![General Settings controls in Credential Harbor](assets/settings-general.png)

*The demo Settings page shows theme, Pause all, notifications, launch at login and retention controls. The displayed build is 1.6.3 (163), the version this wiki covers. No settings were changed for the walkthrough.*

## Export or import a setup

1. Open **Settings → Export settings…** and save the settings file.
2. On the destination Mac, choose **Import settings…**.
3. Review proposed changes, especially new grants, linked apps, unpaused agents and Containers.
4. Import only the intended changes.
5. Add or approve credentials on that Mac and generate its agent keys.

Exports include agent definitions, credential grants by name, credential notes and selected settings. They exclude secrets, usernames, agent keys and key files, health-check commands, activity history and last-used times.

Import matches agents by name and applies their imported settings. Destination-only agents remain; newly imported agents have no key.

![Settings export and import controls with Containers switched off](assets/settings-containers-backup.png)

*Lower Settings shows export/import controls and Containers switched off. No export, import or container connection was performed for this image.*

Treat exports as private configuration: they reveal credential names, grants and notes. Secret syncing through iCloud Keychain is a separate, optional Developer ID build feature.

[Home](Home) · [Agents and grants](Agents-and-grants) · [Troubleshooting](Troubleshooting)

Source: [Official how-to guide](https://github.com/DevGTSolution/credential-harbor/blob/main/docs/guide.md)
