# Quick start: one credential, one agent

Start with a disposable example on a Mac running Credential Harbor. This check makes no network request and never prints a secret. Harbor limits which credentials it hands out; it is not a sandbox for an agent or the command it runs.

## 1. Install and open Harbor

Follow [Install and launch](Install-and-launch) for requirements and the source build. Open the installed app by its full path, then choose **Open Credential Harbor** from its shield in the menu bar. Leave Harbor running while you test. In Terminal, `harbor help` confirms the CLI is available. If it isn't on your `PATH`, see [Troubleshooting](Troubleshooting).

## 2. Add one demo credential

In **Credentials**, choose **Add**. Name the credential `AI-DEMO-SERVER`, enter a throwaway value that does not work anywhere, and add a note like “Local Harbor walkthrough, no real server.” The username is optional. Keep the value out of the note, screenshots, and chat. Save the credential. At this point it still isn't granted to any agent.

![Credential Harbor showing the single fake AI-DEMO-Wiki credential, demo-user and no agent grants](assets/credentials-list.png)

*Actual app-window capture: one disposable `AI-DEMO-Wiki` credential with username `demo-user`, never used and granted to zero agents. The walkthrough uses `AI-DEMO-SERVER` as its example name; use your chosen name consistently. This image does not demonstrate a completed CLI test.*

## 3. Connect one agent and grant only that credential

In **Agents**, select or add the test agent. Use the connection method in [Agents and grants](Agents-and-grants); store the key in its approved config or key file, never in a prompt. Select only `AI-DEMO-SERVER` and restart the agent if its configuration changed. Run the next commands from the connected agent's environment, not an unrelated Terminal session.

## 4. Verify the connection and local injection

```sh
harbor doctor
harbor list
harbor run --env HARBOR_DEMO_VALUE='{{AI-DEMO-SERVER}}' -- /bin/sh -c 'test -n "$HARBOR_DEMO_VALUE"'
```

`doctor` should identify the expected caller, and `list` should include the demo name and note, not its value. The last command exits successfully without printing the value; it only checks that the child process received a nonempty variable. This is a local test, not a check against a remote service. In **Activity**, look for the example run. If access is denied (`77`), check the selected agent, grant, pause state and Keychain availability; if Harbor can't be reached (`69`), start Harbor and check whether the caller can reach its local socket. See [CLI reference](CLI-reference) for details.

## 5. Finish the demo

Remove the demo grant when finished. If you test denial, rerun the same command and expect `77` after revoking the grant. Never use a real secret to prove redaction. For unattended runs or containers, use the [CLI reference](CLI-reference); before relying on Harbor in production, read the [Security model](Security-model).
