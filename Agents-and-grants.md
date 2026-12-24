# Agents and grants

**A new agent can use nothing until you tick credentials for it.**

## Add a credential

Names start with `AI-`, for example `AI-DEMO-SERVER` or `AI-DEMO-CLOUD-API`.

* **In the app:** **Credentials → Add**, then name, username (optional), secret, and a note for agents such as "admin on server.example.com; sudo works". The sheet also takes a health check and, in Developer ID builds, the iCloud Keychain choice. The default is this Mac only.
* **From the login keychain:** create a password item named `AI-DEMO-SERVER` in Keychain Access, click **Scan** (↻) in Harbor and approve it.

The note is what agents see in `harbor list`. Never put a secret in it. **Copy Name** copies the name only, never the secret.

## Add an agent

![Agents page with four demo agents; DEMO-AGENT-1 has a key and may use AI-DEMO-SERVER](assets/agents-list.png)

*Demo data. DEMO-AGENT-1 has a key and may use one credential. DEMO-AGENT-3 is paused.*


1. **Agents → Add**, pick the type: Claude, Codex, Cursor, Hermes (container) or Other.
2. **Generate Key**, then give it the key:
   * **Claude Code / Codex:** **Add Key to … Config** writes `HARBOR_AGENT_KEY` into `~/.claude/settings.json` or `~/.codex/config.toml` and keeps a `.before-harbor` backup.
   * **Containers and services:** **Write Key File** saves it to `/Users/Shared/CredentialHarbor/keys/<agent>.key` (0600, in a 0700 folder).
   * **Anything else:** copy the setup line into the agent's environment.
3. **Copy AI Instructions** and paste them into its system prompt, `CLAUDE.md` or `AGENTS.md`. They contain no secrets.
4. Tick the credentials it may use.
5. Restart the agent, then have it run `harbor doctor` and `harbor list`.

## Linked apps (no key)

For tools you can't give a key to, add **Linked apps**: an app (for example `Cursor.app`) or the folder a CLI agent runs from. Harbor asks macOS for the PID on the other end of the socket and walks up its parent processes, so any `harbor` call launched by that app counts as the agent. Container callers always need a key, because Harbor can't see their process tree.

A linked app that came from a backup or settings file reads **Not turned on**. Harbor trusts a linked app by its path, and the same path can hold a different app on another Mac. Make sure it's the right app, then choose **Turn On** or **Remove**.

![An agent whose linked app, Terminal, is marked Not turned on, with Turn On and Remove buttons](assets/agent-linked-app-not-turned-on.png)

*Demo data. Terminal came from a backup, so it does nothing until you choose Turn On.*

## Demo example

| Agent | Type | Recognized by | May use |
| -- | -- | -- | -- |
| DEMO-AGENT-1 | Claude | key in config | AI-DEMO-SERVER |
| DEMO-AGENT-2 | Codex | key in config + allow rules | AI-DEMO-JAMF-LAB |
| DEMO-AGENT-3 | Other | Linked app | AI-DEMO-ROUTER |
| DEMO-AGENT-4 | Hermes (container) | key file | AI-DEMO-CLOUD-API |

## Day to day

* **Rotate a secret:** credential → **Edit**, then enter the new secret, the new username or both. Leave the secret empty to keep it. Name, note and access stay the same, and its health check can run again right away.
* **Check that a credential works:** fill in **Health check** on its page, or pick one from **Examples** (SSH, sudo, basic auth, Bearer token, GitHub and more), then **Run Test**. Harbor also runs it daily.
* **Limit a credential to scripts:** **Lock to scripts** on its page. See [Scripts](CLI-reference#scripts).

![A credential's page with Edit, the health check and its Examples menu, and Lock to scripts](assets/credential-detail.png)

*Demo data. The health check passed, and one script is approved.*

* **Replace an agent's key:** **Replace Key**. Key files are rewritten in place; config-based agents need a restart.
* **Stop one agent:** **Paused** (temporary) or untick its credentials (revoke).
* **Stop everything:** **Settings → Pause all**. Every call is denied, nothing is revoked.
* **Another Mac:** see [Backup and follow a Mac](Backup-and-follow-a-Mac). Secrets, usernames and agent keys never travel in it.

## Lesson: a grant can look right and still not apply

If the GUI shows a credential ticked but `harbor list` returns nothing, the CLI may be talking to a different Harbor instance than the one you're looking at. See [Grant ticked but list is empty](Troubleshooting#grant-ticked-but-harbor-list-is-empty).

