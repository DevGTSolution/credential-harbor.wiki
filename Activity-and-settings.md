# Activity and settings

## Review requests

Open **Activity** to see which agent requested which credential and the reported exit code. Every call that reaches the app is listed: `run`, `ssh`, `script`, `list`, `check` and `doctor`, allowed or denied. The menu-bar menu also shows recent requests. Harbor does not log secret values. Activity helps review requests, but Harbor is not a sandbox: grant access only to agents you trust. See [Security model](Security-model).

![Activity page with seven demo calls; one was denied because the agent may not use that credential](assets/activity-list.png)

*Demo data. DEMO-AGENT-2 was denied AI-DEMO-SERVER because it isn't ticked for that agent.*

**Export** saves the log as a file. With one agent selected, it offers that agent's rows or all rows.

## Send activity to a log server

**Settings → Log export** sends the same events to Loki, a JSON webhook or syslog (UDP). Choose the type, enter the address, optionally pick a credential to sign in with, then **Send Test Event**. Events hold the agent, credential names, command, result, user and time, never a secret Harbor handed out. Loki and webhook events wait on disk while the server is down; syslog over UDP has no delivery check.

Commands are sent as typed, so a secret pasted straight into a command would be in the log. Use `{{AI-X}}` instead.

Every event also goes to the macOS log (subsystem `com.devgtsolution.credentialharbor`), with the command text marked private.

![Log export set to Loki with an example.com address and no sign-in, above the iCloud backup card](assets/settings-log-export.png)

*Demo data. Events go to a Loki server, with no sign-in chosen.*

## Pause or remove access

- **One agent, temporarily:** open the agent and enable **Paused**.
- **One credential grant:** untick that credential on the agent.
- **All agents:** enable **Settings → Pause all**. Requests are denied without deleting grants.
- **Stop the broker:** quit Harbor. Closing its window does not quit it.

Removing a Harbor grant does not revoke the credential at its external provider.

## Replace credentials and agent keys

Use **Edit** on a credential to change its username, its secret or both while keeping its name, notes and grants. If the external service requires rotation, update the credential there too.

Use **Replace Key** on an agent to issue a new Harbor key. Harbor rewrites its managed key file. Config-based agents need the replacement key and a restart; verify that other consumers reload the updated file. Never paste keys into prompts or include them in documentation screenshots.

## Everyday settings

Settings includes launch at login, notifications, activity retention, theme, Pause all, log export, iCloud backup and Containers. The **System** theme follows the Mac's light or dark mode and accent color. Enable launch at login if Harbor should be available after sign-in. Unattended commands still require the app to be running; see [Jobs and containers](Jobs-and-containers).

![General Settings controls in Credential Harbor](assets/settings-general.png)

*Demo data. Theme, Pause all, notifications, launch at login and how long activity is kept.*

## Keyboard shortcuts

| Shortcut | Action |
| -- | -- |
| ⌘1 to ⌘4 | Credentials, Agents, Activity, Settings |
| ⌘N | New credential |
| ⇧⌘N | New agent |
| ⌘F | Find a credential |
| ⌘, | Settings |
| ↑ ↓ | Move through a list |
| Esc | Cancel a sheet |

## Back up, move or follow a setup

See [Backup and follow a Mac](Backup-and-follow-a-Mac).

[Home](Home) · [Agents and grants](Agents-and-grants) · [Troubleshooting](Troubleshooting)

Source: [Official how-to guide](https://github.com/DevGTSolution/credential-harbor/blob/main/docs/guide.md)
