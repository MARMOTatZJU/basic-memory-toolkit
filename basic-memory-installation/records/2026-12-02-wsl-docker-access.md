# Docker image listing denied in Ubuntu-24.04 WSL2

On 2 December 2026, `docker images` from the normal `ydxu_` account returned `permission denied while trying to connect to the docker API at unix:///var/run/docker.sock`. The Docker service was active and the CLI selected the default context. The socket had mode `0660` and owner `root:docker`. Group `docker` existed with GID 989 and no members. Both `id -nG` and `id -nG ydxu_` showed that the user lacked group access.

## Repair procedure

In Ubuntu WSL Bash, `sudo docker images` lists images with per-command elevation. For persistent access, an administrator can append the account to the existing group with `sudo usermod -aG docker ydxu_`. Membership gives the account root-equivalent control through the daemon.

Open a fresh WSL session, or enter `newgrp docker` in the existing terminal. Run `id -nG` and `docker images` in that shell. The group list should include `docker` and the image listing should succeed. This procedure needs no daemon restart.

## Decision and verified outcome

On 2 December 2026, the user explicitly chose “Approve root-equivalent Docker group access for ydxu_” for the `Ubuntu-24.04` WSL distribution. This approval covered persistent membership for that account. The first automatic review requested explicit acknowledgment of the privilege. After the user confirmed, the following command completed with exit code 0:

```powershell
wsl.exe --distribution Ubuntu-24.04 --user root --exec /usr/sbin/usermod -aG docker ydxu_
```

A fresh WSL process under UID 1000 reported `989(docker)` alongside all previous groups. The group database returned `docker:x:989:ydxu_`. From that process, `docker images` succeeded without sudo and listed six images, including `local/basic-memory-complete:1.0.0`. The socket still had mode `0660` and owner `root:docker`. Both Basic Memory and Ollama reported healthy.

For a shell opened before the change, run `newgrp docker` once, then `docker images`. New WSL sessions pick up the membership automatically.
