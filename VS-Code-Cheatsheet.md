# VS Code Cheatsheet

## Windows shortcuts to open projects

Ref: [Open a remote folder or workspace](https://code.visualstudio.com/docs/remote/wsl#_open-a-remote-folder-or-workspace)

Shortcuts make it convenient to pick up a project right where you left off.  Here's how to launch VS Code and open projects in various environments.

### Local (Windows)

`code C:\Path\To\Project`

### Remote (WSL)

Use `wsl+<distro_name>`. In PowerShell, run `wsl -l` to list distros.

`code --remote wsl+Ubuntu-20.04 /home/me/git/project`

### Remote (SSH)

Use `ssh-remote+<remote_ip>`.

`code --remote ssh-remote+192.168.10.10 /home/me/git/project`

## Dev Containers

[Dev Container CLI](https://code.visualstudio.com/docs/remote/devcontainer-cli)

- can open devcontainer from command line (or shortcut icon)
- can automate/run devcontainer tasks from command line