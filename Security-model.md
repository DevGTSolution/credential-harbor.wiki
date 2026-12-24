# Security model

**Harbor is designed to reduce raw-secret exposure in model context and logs. It is not a sandbox.**

## What it protects against

* Secrets pasted into chats, transcripts and prompts.
* Accidental exposure of secret values in command output (replaced with `{{AI-X}}`). See [what redaction covers](#what-redaction-covers).
* An agent using a credential it was never granted (denied, exit 77, with a notification).
* Unknown callers: no key and no linked app means no access.

## What it does not protect against

* **Agent keys are attribution and limits, not proof of identity.** Any process running as your macOS user can read another agent's config, and Harbor's policy file lives in your home folder.
* **Redaction stops accidents, not intent.** An agent that wants a value it is allowed to use can recover it, for example by transforming it before printing. Only grant credentials you'd trust that agent with, and prefer least-privilege accounts and tokens.
* `--env` **and** `--askpass` put the value in the child process's environment, visible to same-user processes. `{{…}}` in arguments is visible in `ps`.
* **The socket accepts any local user.** Harbor still applies caller recognition and credential grants; socket access alone does not authorize a credential. That's deliberate, so a service account can run agents while the owner's session holds the Keychain.
* **The trusted helper and the consumer process hold plaintext in memory** while a command runs.

## What redaction covers

| Masked in command output | Not masked |
| -- | -- |
| the value as it is, also over several lines | reversed, compressed, hashed or split-up values |
| each line of a multi-line secret with 8 or more characters | `xxd` or `od` columns |
| base64, also inside a Basic auth header | files the command writes, and anything it sends over the network |
| hex, URL-encoded and JSON-escaped forms | encoded forms of secrets under 4 characters |

The Mac CLI and `harbor-container` mask the same forms.

## Practices

* Grant per agent, least privilege. A new agent starts with nothing.
* Keys go in config or a key file, never in a prompt. If a key lands in a chat, **Replace Key**.
* Keep notes free of secrets: they're shown to agents and travel in exported settings.
* Never add a bare `harbor` allow rule in an agent sandbox.
* Use `--noninteractive` for unattended jobs so nothing hangs on a dialog.
* Review access changes from a followed Mac before you apply them. A backup in iCloud Drive can be edited by anyone who can write to that folder, which is why access never changes on its own.
* Shared folders: since 1.5.0 Harbor refuses `/Users/Shared/CredentialHarbor` if another account created it first, because whoever owns it controls the CLI and socket.

## Where secrets live

| Signing | Store | Readable by |
| -- | -- | -- |
| Ad hoc or Apple Development | login keychain, service `CredentialHarbor` | Access controlled by macOS Keychain permissions; Harbor requests access |
| Developer ID | data-protection keychain | Governed by signing entitlements and access groups; optional iCloud Keychain sync per credential |

Exported settings files and iCloud backups never contain secrets, usernames, agent keys or health-check commands.

Based on the README "Security model" section. Applies to Credential Harbor 1.7.0.

