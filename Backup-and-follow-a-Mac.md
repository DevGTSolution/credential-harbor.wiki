# Backup and follow a Mac

**Harbor can carry its setup to your other Macs. Passwords and agent keys never go with it.**

## What a backup holds

| Included | Never included |
| -- | -- |
| Agents: name, type, credentials they may use (by name), paused, linked app paths | Secrets and passwords |
| Credential notes | Credential usernames |
| Pause all, notifications, activity retention, theme, Containers | Agent keys and key files |
| Log export: type, address, credential name | Health-check commands |
| | Activity and last-used times |
| | The backup switch, and which Mac this one follows |

A backup isn't secret, but it shows which credentials exist, who may use them and your notes. Treat it as private, and keep secrets out of notes.

## Automatic iCloud backup

**Settings → iCloud backup** saves the setup to `iCloud Drive/Credential Harbor/Backups/<Mac name>.json` a few seconds after each change. It's on by default. **Back up automatically** turns it off for this Mac only: restoring or following never changes that switch.

If two Macs have the same name, the second one's file gets a short code, such as `Mac mini (1a2b3c).json`.

![iCloud backup turned on, with Following: Demo Mac, Up to date, and a Stop Following button](assets/settings-icloud-following.png)

*Demo data. This Mac backs itself up and follows Demo Mac.*

## Restore or set up a new Mac

1. Choose **Settings → Restore from iCloud…**. On a Mac with nothing set up, Harbor offers **Set up from another Mac?** when you first open its window.
2. Choose the Mac to copy from.
3. Read the list of changes, then choose **Import** or **Cancel**. Nothing changes before you import.
4. Add or approve the credentials on this Mac, and **Generate Key** for each agent.
5. Turn on any linked apps you trust: they arrive **Not turned on**.

![Set up from another Mac sheet offering Demo Mac, with Set Up as New and Continue](assets/setup-from-another-mac.png)

*Demo data. On a new Mac, Harbor offers the settings of your other Macs.*

![Import these changes sheet listing two new agents, notes and activity retention, with Keep following Demo Mac ticked](assets/import-review.png)

*Demo data. Nothing changes until you choose Import.*

Agents are matched by name. Agents that exist only on this Mac stay.

## Follow a Mac

Leave **Keep following** ticked when you import, and this Mac keeps up with the other one. It checks the other Mac's backup every 30 seconds; iCloud decides how fast that file arrives.

| Updates on its own | Waits for your review |
| -- | -- |
| Notes, theme, notifications, longer activity retention | New agents, agent type, credentials added or removed, pausing and unpausing |
| Linked apps, which arrive not turned on | Pause all, Containers, log export |
| | Shorter activity retention, because it deletes older activity |

When something waits, Harbor shows a bar and a menu bar item with **Review…**:

* **Apply** takes the changes over.
* **Later** keeps them waiting.
* **Skip These Changes** leaves this Mac as it is and doesn't ask about them again.

If something changes while you read the list, Harbor applies nothing and offers **Show Current Changes**.

![Changes from Demo Mac sheet listing three access changes, with Skip These Changes, Later and Apply](assets/follow-review.png)

*Demo data. Changes to what agents can do wait here for you.*

Good to know:

* Following is one way. This Mac still writes its own backup.
* Only what changes on the other Mac carries over, so anything you set differently here stays.
* An agent removed on the other Mac isn't removed here.
* To stop, choose **Stop Following** in **Settings → iCloud backup**, or import from that Mac again with **Keep following** unticked.
* The other Mac needs its backup switched on, and both need iCloud Drive on the same Apple Account.

## Use a file instead

**Settings → Export Settings…** saves the same information to a file you choose, and **Import Settings…** on the other Mac shows the same list of changes first. An imported file can't be followed.

## Sync the secrets themselves

That is separate, and only in Developer ID builds: turn on **Sync with iCloud Keychain** on a credential's page. Replacing or revoking a synced credential changes it on every Mac. Agent access still comes from each Mac's own settings.

[Home](Home) · [Agents and grants](Agents-and-grants) · [Security model](Security-model) · [Troubleshooting](Troubleshooting)
