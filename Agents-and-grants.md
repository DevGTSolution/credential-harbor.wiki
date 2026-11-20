# Agents and grants

**A new agent can use nothing until you tick credentials for it.**

## Add a credential

Names start with `AI-`, for example `AI-DEMO-SERVER` or `AI-DEMO-CLOUD-API`.

* **In the app:** **Credentials → Add**, then name, username (optional), secret, and a note for agents such as "admin on server.example.com; sudo works".
* **From the login keychain:** create a password item named `AI-DEMO-SERVER` in Keychain Access, click **Scan** (↻) in Harbor and approve it.

The note is what agents see in `harbor list`. Never put a secret in it. **Copy name** copies the name only, never the secret.

## Add an agent

![Agents list showing Claude, Codex and Cursor with no key yet](assets/agents-list.png)

*The clean demo lists Claude, Codex and Cursor with no keys yet. The selected Claude entry has nothing linked and its fake credential grant is off. This is a setup view, not proof of a connected or tested agent.*


1. **Agents → Add**, pick the type: Claude, Codex, Cursor, Hermes (container) or Other.
2. **Generate key**, then give it the key:
   * **Claude Code / Codex:** **Add key to … config** writes `HARBOR_AGENT_KEY` into `~/.claude/settings.json` or `~/.codex/config.toml` and keeps a `.before-harbor` backup.
   * **Containers and services:** **Write key file** saves it to `/Users/Shared/CredentialHarbor/keys/<agent>.key` (0600, in a 0700 folder).
   * **Anything else:** copy the setup line into the agent's environment.
3. **Copy AI instructions** and paste them into its system prompt, `CLAUDE.md` or `AGENTS.md`. They contain no secrets.
4. Tick the credentials it may use.
5. Restart the agent, then have it run `harbor doctor` and `harbor list`.

## Linked apps (no key)

For tools you can't give a key to, add **Linked apps**: an app (for example `Cursor.app`) or the folder a CLI agent runs from. Harbor asks macOS for the PID on the other end of the socket and walks up its parent processes, so any `harbor` call launched by that app counts as the agent. Container callers always need a key, because Harbor can't see their process tree.

## Demo example

| Agent | Type | Recognized by | May use |
| -- | -- | -- | -- |
| DEMO-AGENT-1 | Claude | key in config | AI-DEMO-SERVER |
| DEMO-AGENT-2 | Codex | key in config + allow rules | AI-DEMO-JAMF-LAB |
| DEMO-AGENT-3 | Other | Linked app | AI-DEMO-ROUTER |
| DEMO-AGENT-4 | Hermes (container) | key file | AI-DEMO-CLOUD-API |

## Day to day

* **Rotate a secret:** credential → **Replace secret**. Names, notes and access stay the same.
* **Replace an agent's key:** **Replace key**. Key files are rewritten in place; config-based agents need a restart.
* **Stop one agent:** **Paused** (temporary) or untick its credentials (revoke).
* **Stop everything:** **Settings → Pause all**. Every call is denied, nothing is revoked.
* **Another Mac:** **Settings → Export settings…** / **Import settings…** carries agents, grants by name and notes. Secrets, usernames and agent keys never travel.

## Lesson: a grant can look right and still not apply

If the GUI shows a credential ticked but `harbor list` returns nothing, the CLI may be talking to a different Harbor instance than the one you're looking at. See [Grant ticked but list is empty](Troubleshooting#grant-ticked-but-harbor-list-is-empty).

