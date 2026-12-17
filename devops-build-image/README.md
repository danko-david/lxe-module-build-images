# devops-build-image

> Don't waste time finding the perfect build image for every single task… waste a few gigabytes
> of disk on this one instead, and have a wide range of solutions at hand.

One Debian image with the tools of a whole workbench: troubleshoot a network, look around a
system, debug a program, build and run the main programming languages, administer machines over
SSH, deploy with Ansible, Terraform, kubectl and Helm, or run it as a full systemd machine with
its own Docker. Use it as the image of GitLab CI/CD jobs, or start a shell in it wherever you
need these tools and don't want to install them.

It is part of the [ecorp ecosystem](https://www.linuxengineering.eu/resources/project/ecorp/) of
Linuxengineering, where the pipelines of the infrastructure run in it; the documentation is there.

```
docker run --rm -it lxeu/devops-build-image bash
```

## What is in it

Debian stable (`debian:latest`), rebuilt every week with its fixes: the tags are the version
(`1.2.0`), the weekly builds of it (`1.2.0-26w51`, ISO week 51 of 2026) and `latest`.

| For | Commands |
| --- | --- |
| **Network troubleshooting** | `ping`, `ip`, `ss` (iproute2), `tcpdump`, `traceroute`, `mtr`, `nmap`, `nc` (netcat), `socat`, `ifconfig`, `netstat`, `route` (net-tools), `dig`, `nslookup`, `host` (dnsutils), `curl`, `wget`, `iftop`, `nethogs`, `bwm-ng`, `mail` (mailutils), `ssh` |
| **Looking around a system** | `htop`, `iotop`, `lsof`, `tree`, `stress`, `tmux`, `screen`, `mc`, `nano`, `vim`, `less`, `hexedit`, `links2` (a browser in the terminal), `apt-file` (which package has a file) |
| **Debugging** | `gdb`, `strace`, `lsof`, `hexedit`, `tcpdump` |
| **Building and running code** | C and C++ (`gcc`, `g++`, `make`, `cmake`), Go (`go`), Rust (`rustc`, `cargo`), Java 21 (`java`, `javac`, `mvn`), JavaScript (`node`, `npm`), Python 3 (`python3`, `pip3`) |
| **Administration** | `ssh`, `scp`, `sshpass`, `sshfs`, `rsync`, `git`, `sudo`, `gpg`, `openssl`, `zip`, `unzip`, `tar`, `xz` |
| **DevOps** | `ansible`, `ansible-playbook` (with the `community.general` collection), `terraform`, `kubectl`, `helm`, `docker` with `docker compose` and `buildx` |
| **Templates and data** | `jq`, `yq` (jq for YAML), `envsubst`, `jinja2` and `jinja` (Jinja templates on the command line) |

## In a GitLab pipeline

```yaml
deploy:
  image: lxeu/devops-build-image:1.2.0
  script:
    - ansible-playbook -i inventory site.yml
    - helm upgrade --install app ./chart
```

A job that builds images needs a Docker daemon: give it the socket of the host
(`-v /var/run/docker.sock:/var/run/docker.sock`, as a runner's `volumes`), or a privileged job
runs its own (`service docker start`).

## As a systemd machine

systemd is in the image, so it can boot as a whole machine with services, Docker among them:

```
docker run -d --name workbench --privileged --cgroupns=host \
  -v /sys/fs/cgroup:/sys/fs/cgroup:rw lxeu/devops-build-image /lib/systemd/systemd
docker exec -it workbench bash
```

Inside, `systemctl` manages the services, and `systemctl start docker` gives the machine a Docker
of its own. `--privileged` gives the container full access to the host: use it on machines and
for work you trust.

## Source

Built by [lxe-module-build-images](https://github.com/danko-david/lxe-module-build-images): its
`devops-build-image/Dockerfile` is the list above.
