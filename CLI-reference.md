# CLI reference

**Agents mostly use** `doctor`, `list` and `run`.

| Command | What it does |
| -- | -- |
| `harbor doctor` | checks the connection, the key and what this agent may use |
| `harbor list` | lists the credentials this agent may use, without secrets |
| `harbor run` | runs a command with credentials injected |
| `harbor ssh AI-X …` | ssh with AI-X answering the password prompt and `sudo -S` |
| `harbor script FILE` | runs a script with the options on its `# harbor:` lines |
| `harbor check AI-X …` | exit 0 if this agent may use them all, 77 if not |
| `harbor completion zsh` | Tab completion: `eval "$(harbor completion zsh)"` |
| `harbor --version` | version and build |

## harbor doctor

Checks the whole path: is the app running, can this process reach the socket, which agent this key belongs to, and what it may use. Run it first whenever something fails.

```
$ harbor doctor
connect   ok
agent     DEMO-AGENT-1
may use   AI-DEMO-SERVER
```

(Output shape is illustrative; exact wording varies by version.)

## harbor list

Shows the credentials this agent may use, with the owner's notes. It never shows secrets. `doctor` and `list` both ask the broker for the same list, so they are not independent checks of a grant.

## harbor run

Runs a command with secrets injected, as the caller, and masks the secrets in its output. See [what redaction covers](Security-model#what-redaction-covers) for limits.

| Need | Command |
| -- | -- |
| sudo on a remote host | `harbor run --stdin AI-DEMO-SERVER -- ssh demo-admin@server.example.com 'sudo -S -p "" uptime'` |
| ssh password login, `sudo -A` | `harbor run --askpass AI-DEMO-SERVER -- ssh demo-admin@10.0.0.20 uptime` |
| secret in an argument | `harbor run -- curl -u '{{AI-DEMO-ROUTER.user}}:{{AI-DEMO-ROUTER}}' https://router.example.com/api` |
| API key in an environment variable | `harbor run --env API_TOKEN='{{AI-DEMO-CLOUD-API}}' -- ./deploy.sh` |

* `{{AI-X}}` is the secret, `{{AI-X.user}}` the username.
* Prefer `--stdin`, `--askpass` or `--env`: arguments are visible in `ps`.

## Scripts

A script names what it needs near the top, in any language with `#` comments:

```sh
#!/bin/zsh
# harbor: --env API_TOKEN={{AI-DEMO-CLOUD-API}}
curl -H "Authorization: Bearer $API_TOKEN" https://api.example.com/status
```

```sh
harbor script --check ./status.sh   # may this exact script run? reads no secret, runs nothing
harbor script ./status.sh
```

**Lock to scripts** on a credential's page limits it to the scripts you approve. Plain `harbor run` is then refused, and an edited script is refused until you choose **Approve New Version**. This stops accidents and quiet edits; it is not a hard boundary against a hostile process running as you.

Python scripts can use `harbor.py`, installed next to the CLI in `/Users/Shared/CredentialHarbor/bin`.

## Background jobs

```sh
harbor run --noninteractive --env API_TOKEN='{{AI-DEMO-CLOUD-API}}' -- ./nightly-sync.sh
```

`--noninteractive` never starts the app or shows a dialog. It fails instead.

## Exit codes

| Code | Meaning |
| -- | -- |
| other | the wrapped command's own exit code, passed through |
| 77 | denied: agent paused, credential not ticked, Pause all on, keychain locked, or a dialog would be needed |
| 69 | the CLI can't reach the app (not running, or the agent's sandbox blocks the socket) |
| 64 | wrong usage, or the app is older than the CLI for this command |

## Containers

`harbor-container` is a dependency-free Python 3 version of `doctor`, `list` and `run`. It reads the key from `HARBOR_AGENT_KEY`, `HARBOR_AGENT_KEY_FILE` or `/run/secrets/harbor_agent_key`, and reaches the Mac at `HARBOR_HOST` (default `host.docker.internal:47821`).

```sh
python3 /opt/harbor/harbor-container doctor
```

## Codex sandbox

Some execution environments block local sockets. A command approval does not override a network or sandbox restriction, or make another Mac reachable. Use only an environment-supported, explicitly approved route. Do not disable sandboxing or broadly loosen network access to make Harbor work.

Scope approvals to the intended credential, executable and arguments. Never add a bare `harbor` allow rule: `harbor run` can wrap any command. Follow the current documentation for your agent environment rather than copying a broad rule from another setup.
