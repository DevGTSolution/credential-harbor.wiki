<p align="center"><img src="https://raw.githubusercontent.com/DevGTSolution/credential-harbor/main/Resources/logo.png" width="160" alt="Credential Harbor logo"></p>

# Credential Harbor

**Credential Harbor lets AI agents use credentials on a Mac without pasting raw secrets into their prompts.**

Agents keep stopping to ask for a password, an API key or a sudo prompt, and pasting secrets into a chat puts them in transcripts and logs. Harbor is a small macOS menu bar app plus a `harbor` CLI. The owner approves credentials once, decides which agent may use which one, and agents run commands with those credentials injected. The normal workflow is designed to keep raw values out of model context. This is not a security boundary against an agent authorized to use a secret; see [Security model](Security-model).

![Credential Harbor with four demo credentials; AI-DEMO-SERVER is open, showing its note, agents and a passed health check](assets/credential-detail.png)

*Demo data. You choose which agents may use each credential.*

```sh
harbor run --stdin AI-DEMO-SERVER -- ssh demo-admin@server.example.com 'sudo -S -p "" uptime'
harbor run --env API_TOKEN='{{AI-DEMO-CLOUD-API}}' -- ./deploy.sh
```

New here? Start with the [local quick start](Quick-start).

## The four parts

| Part | What it is |
| -- | -- |
| Credentials | Secrets the owner approved. Names start with `AI-`. Harbor stores its own copy in Keychain; access depends on signing and Keychain policy. |
| Agents | Each AI tool that may call Harbor. Each gets a key (or a linked app) and a list of credentials it may use. |
| `harbor` CLI | What agents call. It asks the app for values over a local socket and runs the command as the caller. |
| Activity | Who asked for what, when, and the exit code. The CLI masks secret values in command output, also when they span lines or are base64, hex, URL-encoded or JSON-escaped. This does not cover every transformation or destination. |

## How a call flows

1. The agent runs `harbor run …` with its `HARBOR_AGENT_KEY` in its environment.
2. The CLI sends the key and the credential names to the app over `/Users/Shared/CredentialHarbor/harbor.sock`.
3. The app checks the agent may use each credential and returns the values, or denies with exit 77.
4. The CLI runs the command as the caller with the secret injected, and replaces the secret with `{{AI-X}}` in the output, also in its common encoded forms.

## Key facts

* Permissions last until revoked: no timers, no prompt per command.
* `harbor` only works while the app is running in the owner's login session.
* Docker agents reach it over `host.docker.internal:47821` when **Settings → Containers** is on.
* Settings are backed up to iCloud Drive, without secrets, and another Mac can [follow them](Backup-and-follow-a-Mac).
* It is not a sandbox. Read [Security model](Security-model) before granting anything.

## Pages in this wiki

1. [Quick start](Quick-start)
2. [Overview](Home)
3. [Install and launch](Install-and-launch)
4. [Agents and grants](Agents-and-grants)
5. [CLI reference](CLI-reference)
6. [Activity and settings](Activity-and-settings)
7. [Jobs and containers](Jobs-and-containers)
8. [Backup and follow a Mac](Backup-and-follow-a-Mac)
9. [Troubleshooting](Troubleshooting)
10. [Security model](Security-model)

All examples use demo data: `AI-DEMO-*` credentials, `DEMO-AGENT-*` agents, `example.com` hosts and `10.0.0.x` addresses. Written for Credential Harbor 1.7.0. Under **Settings**, your copy shows its version where the pictures say "Appearance preview".

## New in 1.7

* [iCloud backup and following another Mac](Backup-and-follow-a-Mac)
* [Edit a credential, health check examples](Agents-and-grants#day-to-day) and [scripts](CLI-reference#scripts)
* [Log export](Activity-and-settings#send-activity-to-a-log-server) to Loki, a webhook or syslog
* Wider [masking of secrets in output](Security-model#what-redaction-covers)
* [Keyboard shortcuts](Activity-and-settings#keyboard-shortcuts), a System theme and better VoiceOver support
* A second copy of Harbor no longer takes over from the running one

