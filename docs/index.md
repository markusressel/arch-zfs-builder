# arch-zfs-builder

<div class="hero" markdown>

![](assets/icon.svg)

<div markdown>

arch-zfs-builder builds `zfs-linux` and `zfs-utils` packages for the Arch Linux kernels and serves them as a pacman
repository. It runs in a Kubernetes cluster, or on a single machine with Docker. A web UI shows which kernels have
packages, which builds ran and why one failed.

[Get started](getting-started/kubernetes.md){ .md-button .md-button--primary }
[Try the demo](https://markusressel.github.io/arch-zfs-builder/demo/){ .md-button }

</div>

</div>

![The dashboard: the kernels of Arch Linux next to the packages of the repository, and the package catalog](screenshots/dashboard.png)

## Why

`zfs-linux` is a kernel module, built for one exact kernel version. The package depends on that version
(`linux=7.2.14.arch1-1`), so pacman cannot update the kernel until a `zfs-linux` for the new kernel exists. The AUR
package has to be rebuilt by hand after every kernel update, and `zfs-dkms` builds the module on every machine
during the upgrade. When that build fails, the new kernel is installed without a ZFS module.

This project builds the module once, on a server, as soon as Arch Linux publishes a new kernel. The machines that
use the repository get the kernel and the matching module in the same `pacman -Syu`. When the module cannot be built,
the machines keep the kernel they have and update everything else.

## How it works

1. The server asks `archlinux.org` every 6 hours for the newest `linux` and `linux-lts` packages.
2. When the repository has no `zfs-linux` for a new kernel, the server starts a build: a Kubernetes Job, or a Docker
   container. The build installs the kernel and its headers in an `archlinux:base-devel` container, builds `zfs-utils`
   and `zfs-linux` from the AUR with `makepkg` and adds them to the pacman database.
3. Clients list the repository in `/etc/pacman.conf` and install `zfs-linux` and `zfs-utils` from it.

A client needs one section in `/etc/pacman.conf`:

```ini
[zfslocal]
SigLevel = Optional TrustAll
Server = https://zfs.example.com/$repo/$arch
```

`zfslocal` is the name of the repository, and `zfs.example.com` your server. After that, one command installs ZFS,
and every later `sudo pacman -Syu` updates the kernel and `zfs-linux` together:

```bash
sudo pacman -Syu zfs-linux zfs-utils
```

[Set up a client](getting-started/clients.md) explains the lines, signed packages and `linux-lts`.

OpenZFS supports each Linux version only after a release declares it (`Linux-Maximum` in its `META` file). The server
reads that, warns before a build that will probably fail, and pauses automatic builds for a kernel that OpenZFS
refused. See [New kernels and OpenZFS support](guides/new-kernels.md).

## Features

- Builds `zfs-linux` and `zfs-utils` as soon as Arch Linux publishes a new `linux` or `linux-lts`.
- Serves them as a pacman repository, signed if you give it a key.
- Knows which kernels OpenZFS supports, and warns before a build that will probably fail.
- Rebuilds the module when it no longer matches the OpenZFS version of `zfs-utils`.
- Runs the builds as Kubernetes Jobs, or as Docker containers on a single machine.
- Prometheus metrics, for alerts on failed builds and on kernels that are held back.

## The web UI

The web UI runs on the server, next to the repository. The [demo](https://markusressel.github.io/arch-zfs-builder/demo/)
shows it with made-up data.

=== "Dashboard"

    Each kernel of Arch Linux next to the newest kernel with packages here, OpenZFS support, the last failed build
    with its cause, and the package catalog: the screenshot at the top of this page.

=== "Install"

    The `pacman.conf` section and the install command for the chosen kernel, with the address of your server filled in.

    ![The Install page with the pacman.conf section and the install command](screenshots/install.png)

=== "Builds"

    A form to build any kernel and OpenZFS version, and the build jobs with their logs: highlighted, with collapsible
    sections, search, copy and download.

    ![The Builds page with the build form and the build jobs](screenshots/builds.png)

=== "Analytics"

    Failing kernels, success rates, build durations and a filterable list of builds.

    ![The Analytics page: health per kernel, the last 30 days, build durations and the list of builds](screenshots/analytics.png)

A Settings page changes the check interval and the build node while the server runs.

## Where to go next

- [Deploy in Kubernetes](getting-started/kubernetes.md) or [run it with Docker](getting-started/docker.md).
- [Set up a client](getting-started/clients.md).
- [Update a machine while ZFS is held back](guides/held-back-updates.md).
- Looking for a setting? [Configuration](reference/configuration.md) lists them all, with their defaults.
- A build failed? [Failed builds](guides/failed-builds.md) explains the causes.
- Want to know how it works inside? The [development pages](development/index.md) describe the architecture and the
  builder.
