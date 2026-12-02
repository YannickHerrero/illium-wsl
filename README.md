# Illium WSL

Everything for [Illium](https://github.com/YannickHerrero/illium) that needs WSL to run. Illium itself and the [applet collection](https://github.com/YannickHerrero/illium-applet-collection) work on Windows alone; install what is here only when you use WSL. This repository does not modify or vendor the Illium engine.

Each applet is installed from inside the WSL distribution it reads, with Python 3.11+ (standard library). The installers back up `bar.toml` and refuse to overwrite an existing installation.

## Terminal

The bundled `illium-terminal.exe` opens PowerShell by default. To open WSL instead, set in `%USERPROFILE%\.config\illium\terminal.toml`:

```toml
command = ["wsl.exe", "--distribution", "Debian", "--cd", "~"]
```

## Keeping WSL running

Windows stops a distribution once no Windows process uses it, systemd services included. To keep one up without a terminal open, for a server or the notification relay of an applet here, have Illium start a hidden `wsl.exe` with the session, in `%USERPROFILE%\.config\illium\illium.toml`:

```toml
startup = ["wsl.exe -d Debian --exec /bin/sleep infinity"]
```

Nothing is started unless you add this line. The distribution then runs until `wsl --shutdown` or the end of the Windows session.

## Herdr

[`herdr/`](herdr/README.md) shows the [herdr](https://herdr.dev) servers running in WSL and the agents inside them: which one needs an answer, which one finished unseen, which ones are working. Read-only: no session is focused, stopped or deleted from the popup. A bash script in WSL joins `herdr session list` and one `api snapshot` per server; Illium runs it through `wsl.exe`. Requires bash 5 and jq.

```sh
python3 -B herdr/install.py --windows-home /mnt/c/Users/<WindowsUser>
```

## Agent Orchestrator

[`agent-orchestrator/`](agent-orchestrator/README.md) lists every coding agent visible from WSL in one popup: the agents in [herdr](https://herdr.dev) panes and the [Multica](https://multica.ai) agents currently working, with filter tabs by state and a bar badge for the agents that need you or are working. Read-only, after [agent-orchestr](https://github.com/meviusisback/agent-orchestr) for Omarchy. A Python collector in WSL reads the herdr sockets and the local Multica server's REST API; Illium runs it through `wsl.exe`.

```sh
python3 -B agent-orchestrator/install.py --windows-home /mnt/c/Users/<WindowsUser>
```

## Development

```sh
python3 -B -m unittest discover -s herdr/tests
python3 -B -m unittest discover -s agent-orchestrator/tests
```

Backups and applet state stay under `~/.local/state/illium-applet-collection/`, the name these applets were first published under.
