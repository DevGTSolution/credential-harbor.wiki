# Troubleshooting

**Start with `harbor doctor`.** It helps narrow down the cause.

## Quick table

| Symptom | Cause | Fix |
| -- | -- | -- |
| exit 69 | app not running | open it by path; turn on Launch at login |
| exit 69 inside one agent only | that agent's sandbox blocks local sockets | check whether the environment supports approved access to `/Users/Shared/CredentialHarbor/harbor.sock`; see [CLI reference](CLI-reference#codex-sandbox) |
| exit 77 | agent paused, credential not ticked, Pause all on, or keychain locked | check the agent in Harbor; with `--noninteractive`, also anything that would need a dialog |
| exit 64 | app older than the CLI | rebuild and reinstall the app |
| Keychain prompt after every rebuild | app signed ad hoc | sign with an Apple Development certificate |
| container: connection refused | Settings → Containers is off | turn it on |
| container: key path is a directory | Docker created it before the key file existed | inspect the mistaken mount first; remove only the unintended empty directory, use **Write Key File**, then recreate the container |
| "Move N credentials to Harbor's new keychain" | switched to a Developer ID build | **Move Now**, allow each prompt once |
| Harbor doesn't start at login after an update | bundle ID changed | turn **Launch at login** on again |
| "isn't linked to an agent" | no key in this environment, and its app isn't linked | add the key or link the app; see [Agents and grants](Agents-and-grants) |
| a followed Mac's changes don't arrive | its backup is off, iCloud Drive is off, or the file hasn't synced yet | look at the status under **Settings → iCloud backup** on both Macs |
| "This backup now comes from a different Mac" | another Mac with the same name wrote that file | **Restore from iCloud…** and choose again |
| a linked app does nothing after a restore | linked apps from a backup arrive not turned on | open the agent and choose **Turn On** |
| `harbor` doesn't match the app you opened | more than one copy of Harbor running | keep one copy and open it by its full path; see [Two copies of Harbor running](#two-copies-of-harbor-running) |

## Grant ticked but `harbor list` is empty

**Symptom.** The GUI shows a credential ticked for DEMO-AGENT-2. `harbor doctor` connects, names the agent, and says it may use nothing. `harbor list` returns nothing. No denial is reported.

**One possible cause: competing app copies.** An old rollback copy can take over the shared socket while the current GUI shows newer grants. The CLI then asks the old instance, not the app you are inspecting. An older CLI that auto-launches by bundle ID may start a rollback copy registered with macOS.

**Check (read-only).**

```sh
pgrep -fl "Credential Harbor"             # inspect matches; confirm actual app instances
harbor --version                            # which CLI build answers
ls -l /Users/Shared/CredentialHarbor/       # socket owner and time
```

**Fix.**

1. Quit the extra, older Harbor process.
2. Quit and relaunch the current app by its full path, so it recreates the socket.
3. Point the `harbor` CLI at the current build.
4. Re-run `harbor doctor` and `harbor list` as the affected agent.
5. If old copies remain registered with Launch Services, confirm the correct unregister procedure for your macOS version before changing registrations. Files can stay on disk.

**Prevention.** Launch by path, never by bundle ID. Keep the CLI and the app on the same build. Do not treat an empty list alone as proof that Keychain access succeeded.

## Two copies of Harbor running

Running more than one copy of Credential Harbor at the same time can cause problems. Each copy installs its own `harbor` CLI when it starts, so the CLI and the app you are looking at can disagree.

Since 1.7, a second copy of 1.7 brings the running one forward and quits. An older copy can still take over; Harbor then shows a warning with **Quit Other Copies**.

1. Keep one copy of the app, in `~/Applications/Credential Harbor.app` (or `/Applications` if a package installed it). Delete older copies, or move them where they won't be opened.
2. Quit any extra copies. `pgrep -fl "Credential Harbor.app/Contents/MacOS"` should list one.
3. Open Harbor by its full path, for example `open "$HOME/Applications/Credential Harbor.app"`, not by its name.
4. Run `harbor doctor` to confirm the CLI reaches the copy you opened.

## Developer ID data loss (1.6.0 and 1.6.1)

In Developer ID builds, **Remove Old Copies** and **Add / Replace** of an unsynced credential could delete credentials. 1.6.2 fixes it. If you ran 1.6.0 or 1.6.1 with a Developer ID build, update and check your credential list. Free-account builds were not affected.

