# WSL2 Docker Engine installation

On 2 December 2026 at 07:55 Shanghai time, the requested Docker runtime setup passed the toolkit's Order 7 checks and a disposable container test on the current Ubuntu-24.04 distribution.

## Installation

The distribution ran Ubuntu 24.04.5 LTS on x86-64 with kernel `6.18.58.1-microsoft-standard-WSL2` and systemd as PID 1. Docker Engine and containerd were initially absent.

The WSL launcher ran [the installer](../scripts/install-docker.sh) as Linux root. The installer used [the toolkit pins](../config/versions.env) and Docker's signed Ubuntu package repository. APT installed 11 new packages. It upgraded and removed zero packages.

| Installed component | Verified version or location |
| --- | --- |
| Docker Engine and CLI | 29.9.3 |
| containerd | 2.4.2 |
| runc | 1.5.2 |
| APT repository and key | `/etc/apt/sources.list.d/docker.sources` and `/etc/apt/keyrings/docker.asc` |
| Local daemon | `/var/run/docker.sock` |
| Test image | `hello-world@sha256:1e4c05b897a751332ce85c7e9449da2d93514ea2dea6dbb0e2753c9e949b2bfa` |

## Verification and use

Both `docker.service` and `containerd.service` reported active and enabled. The Docker client connected to the server. The daemon pulled the amd64 hello-world image and the container printed “Hello from Docker!” and exited successfully. The test used automatic container removal.

Run these commands from any directory in the Ubuntu WSL shell to repeat the checks:

```bash
systemctl is-active docker containerd
sudo docker version
sudo docker run --rm hello-world
```

This host uses sudo for daemon access. Buildx, Compose, GPU integration, and Basic Memory deployment are separate toolkit operations. The November deployment records describe another installation.
