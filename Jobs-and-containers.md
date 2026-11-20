# Jobs and containers

## Unattended jobs

Use `--noninteractive` for a scheduled command. Harbor will not launch the app or show a Keychain prompt.

This example uses a demo credential name, not a secret value. Replace the name and command with your own approved job:

```sh
harbor run --noninteractive \
  --env API_TOKEN='{{AI-DEMO-CLOUD-API}}' \
  -- ./nightly-sync.sh
status=$?

case "$status" in
  77) echo "Denied, Keychain locked, or interaction required" >&2 ;;
  69) echo "Credential Harbor is unavailable" >&2 ;;
  64) echo "Check app/CLI compatibility and command usage" >&2 ;;
esac

exit "$status"
```

A failing child command can also return these numbers. Use the accompanying error message to distinguish a Harbor failure from a job failure.

Before scheduling, verify grants and run a noninteractive test. Do not rely on a dialog appearing while nobody is present.

## Give a service its own key file

1. Add an **Other** agent and give it only the credentials required by the service.
2. Select **Generate key → Write key file**.
3. Use the exact path Harbor reports under `/Users/Shared/CredentialHarbor/keys/`.
4. Have the service read the key at startup into `HARBOR_AGENT_KEY`, without printing it or enabling shell tracing.

Managed key files use mode `0600` within a `0700` directory. Run this setup as the user that owns that directory; do not weaken permissions to work around access errors.

Harbor must already be running. A pre-login job cannot rely on launch at login.

## Docker Desktop containers

Container callers require an agent key; linked-app recognition cannot inspect their process tree.

1. Enable **Settings → Containers** in Harbor.
2. Create a **Hermes** container agent, grant its required credentials, and choose **Generate key → Write key file**.
3. Create the key file before starting the container.
4. Mount the CLI directory and that key file read-only.

Example Compose fragment, assuming the managed key file is named `demo-agent-container.key`. Substitute the exact filename Harbor reports:

```yaml
services:
  agent:
    volumes:
      - /Users/Shared/CredentialHarbor/bin:/opt/harbor:ro
      - /Users/Shared/CredentialHarbor/keys/demo-agent-container.key:/run/secrets/harbor_agent_key:ro
```

The image needs Python 3. From inside the container, check connectivity:

```sh
python3 /opt/harbor/harbor-container doctor
```

Containers mode adds Harbor's listener on `127.0.0.1:47821`. Docker Desktop reaches it through `host.docker.internal:47821`; it is not a public endpoint.

The container CLI also accepts `HARBOR_AGENT_KEY` or `HARBOR_AGENT_KEY_FILE`. Prefer a protected read-only key file over embedding a key in an image, Compose file or prompt.

## Common failures

- **Connection refused:** confirm Harbor is running and Containers is enabled.
- **Key path became a directory:** the container started before the key file existed. Stop it, inspect the mistaken mount path, create the actual managed key file and recreate the container.
- **Denied:** check the key, agent pause, credential grants and Pause all.
- **After key rotation:** verify the consumer loads the replacement key; restart it when necessary.

[Home](Home) · [CLI reference](CLI-reference) · [Security model](Security-model) · [Troubleshooting](Troubleshooting)

Sources: [Official how-to guide](https://github.com/DevGTSolution/credential-harbor/blob/main/docs/guide.md) · [Official README](https://github.com/DevGTSolution/credential-harbor/blob/main/README.md)
