# CLI reference

**Agents use four commands:** `doctor`, `list`, `run` and `help`.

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

Runs a command with secrets injected, as the caller, and redacts exact secret values from captured output. See [Security model](Security-model) for limits.

| Need | Command |
| -- | -- |
| sudo on a remote host | `harbor run --stdin AI-DEMO-SERVER -- ssh demo-admin@server.example.com 'sudo -S -p "" uptime'` |
| ssh password login, `sudo -A` | `harbor run --askpass AI-DEMO-SERVER -- ssh demo-admin@10.0.0.20 uptime` |
| secret in an argument | `harbor run -- curl -u '{{AI-DEMO-ROUTER.user}}:{{AI-DEMO-ROUTER}}' https://router.example.com/api` |
| API key in an environment variable | `harbor run --env API_TOKEN='{{AI-DEMO-CLOUD-API}}' -- ./deploy.sh` |

* `{{AI-X}}` is the secret, `{{AI-X.user}}` the username.
* Prefer `--stdin`, `--askpass` or `--env`: arguments are visible in `ps`.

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
| 64 | the app is older than the CLI for this mode |

## Containers

`harbor-container` is a dependency-free Python 3 version with the same commands. It reads the key from `HARBOR_AGENT_KEY`, `HARBOR_AGENT_KEY_FILE` or `/run/secrets/harbor_agent_key`, and reaches the Mac at `HARBOR_HOST` (default `host.docker.internal:47821`).

```sh
python3 /opt/harbor/harbor-container doctor
```

## Codex sandbox

Some execution environments block local sockets. A command approval does not override a network or sandbox restriction, or make another Mac reachable. Use only an environment-supported, explicitly approved route. Do not disable sandboxing or broadly loosen network access to make Harbor work.

Scope approvals to the intended credential, executable and arguments. Never add a bare `harbor` allow rule: `harbor run` can wrap any command. Follow the current documentation for your agent environment rather than copying a broad rule from another setup.
