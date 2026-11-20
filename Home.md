# Credential Harbor

**Credential Harbor lets AI agents use credentials on a Mac without pasting raw secrets into their prompts.**

Agents keep stopping to ask for a password, an API key or a sudo prompt, and pasting secrets into a chat puts them in transcripts and logs. Harbor is a small macOS menu bar app plus a `harbor` CLI. The owner approves credentials once, decides which agent may use which one, and agents run commands with those credentials injected. The normal workflow is designed to keep raw values out of model context. This is not a security boundary against an agent authorized to use a secret; see [Security model](Security-model).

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
| Activity | Who asked for what, when, and the exit code. The CLI redacts exact secret values from captured output; this does not cover every possible transformation or destination. |

## How a call flows

1. The agent runs `harbor run …` with its `HARBOR_AGENT_KEY` in its environment.
2. The CLI sends the key and the credential names to the app over `/Users/Shared/CredentialHarbor/harbor.sock`.
3. The app checks the agent may use each credential and returns the values, or denies with exit 77.
4. The CLI runs the command as the caller with the secret injected, and redacts exact matches of the secret to `{{AI-X}}` in captured output.

## Key facts

* Permissions last until revoked: no timers, no prompt per command.
* `harbor` only works while the app is running in the owner's login session.
* Docker agents reach it over `host.docker.internal:47821` when **Settings → Containers** is on.
* It is not a sandbox. Read [Security model](Security-model) before granting anything.

## Pages in this wiki

1. [Quick start](Quick-start)
2. [Overview](Home)
3. [Install and launch](Install-and-launch)
4. [Agents and grants](Agents-and-grants)
5. [CLI reference](CLI-reference)
6. [Activity and settings](Activity-and-settings)
7. [Jobs and containers](Jobs-and-containers)
8. [Troubleshooting](Troubleshooting)
9. [Security model](Security-model)

All examples use demo data: `AI-DEMO-*` credentials, `DEMO-AGENT-*` agents, `example.com` hosts and `10.0.0.x` addresses. Written for Credential Harbor 1.6.3 (163), the build shown in the screenshots.

