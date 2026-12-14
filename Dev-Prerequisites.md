# Dev Prerequisites & Tools

## Table of Contents

- [Dev Prerequisites & Tools](#dev-prerequisites--tools)
  - [Table of Contents](#table-of-contents)
  - [Pre-requisites](#pre-requisites)
    - [Vagrant](#vagrant)
      - [Vagrant for Linux](#vagrant-for-linux)
      - [Vagrant for Windows (WSL)](#vagrant-for-windows-wsl)
      - [Vagrant for MacOS](#vagrant-for-macos)
    - [Vagrant Providers](#vagrant-providers)
      - [VirtualBox](#virtualbox)
      - [libvirt](#libvirt)
    - [Ansible](#ansible)
      - [Ansible for Linux](#ansible-for-linux)
      - [Ansible for Windows (WSL)](#ansible-for-windows-wsl)
      - [Ansible for MacOS](#ansible-for-macos)
      - [Ansible with Python 3](#ansible-with-python-3)
    - [Docker](#docker)
      - [Docker for Linux](#docker-for-linux)
      - [Docker for Windows (WSL)](#docker-for-windows-wsl)
      - [Docker for MacOS](#docker-for-macos)
    - [Kubectl](#kubectl)
      - [Kubectl for Linux](#kubectl-for-linux)
      - [Kubectl for Windows (WSL) and MacOS](#kubectl-for-windows-wsl-and-macos)
    - [Helm](#helm)
      - [Helm for Linux](#helm-for-linux)
      - [Helm for Windows (WSL)](#helm-for-windows-wsl)
      - [Helm for MacOS](#helm-for-macos)
    - [Kind](#kind)
      - [Kind for Linux](#kind-for-linux)
      - [Kind for Windows (WSL)](#kind-for-windows-wsl)
      - [Kind for MacOS](#kind-for-macos)
    - [Cilium](#cilium)
      - [Cilium for Linux and MacOS](#cilium-for-linux-and-macos)
      - [Cilium for Windows (WSL)](#cilium-for-windows-wsl)
    - [Node.js](#nodejs)
      - [Node.js for Linux and Windows (WSL)](#nodejs-for-linux-and-windows-wsl)
      - [Node.js for MacOS](#nodejs-for-macos)


## Pre-requisites

In order to develop niployments, you will need to install a few tools.
Below you will find instructions on how to install them.

> [!CAUTION]
>
> **Windows users**
>
> Windows support for developing niployments is non-existent, now and in the future. Some of the tools ([Ansible](https://docs.ansible.com/ansible/latest/os_guide/windows_faq.html#windows-faq-ansible), for instance) mentioned below do not support Windows nor WSL.
>
> As such, if you're on Windows, it is heavily recommended that you dual-boot your computer with a Linux distribution. If this is not realistic, you can try using WSL.
>
> **MacOS users**
>
> MacOS support for developing niployments is untested, but it should work.

### Vagrant

Vagrant is a tool that allows you to create and manage virtual machines.

#### Vagrant for Linux

If you're on Linux, you should check if `vagrant` is packaged for your distribution and, if it is, install the packaged version.

```bash
# Ubuntu/Debian
apt search vagrant
## There is no packaged version for Ubuntu/Debian :(

# Fedora
dnf search vagrant
## Fedora has a packaged version :)
sudo dnf install vagrant
```

If a packaged version is not available, you should follow the instructions in the [Official Vagrant documentation](https://developer.hashicorp.com/vagrant/install).

#### Vagrant for Windows (WSL)

On WSL, you should follow the [instructions for Linux](#vagrant-for-linux).

Then, you need to follow the instructions available in the [Vagrant documentation](https://developer.hashicorp.com/vagrant/docs/other/wsl#windows-access) for usage on WSL.

> [!NOTE]
> You can ignore the "Using Docker" section of the documentation.

#### Vagrant for MacOS

You should follow the instructions in the [Official Vagrant documentation](https://developer.hashicorp.com/vagrant/install).

### Vagrant Providers

Vagrant Providers are plugins that allow Vagrant to interact with different virtualization providers.

You can either use VirtualBox (available on all platforms) or libvirt (available on Linux only).

#### VirtualBox

To install VirtualBox, you should follow the instructions available in the [VirtualBox documentation](https://www.virtualbox.org/wiki/Downloads).
On Fedora, you should install the `VirtualBox` akmod package, made available by [RPM Fusion](https://rpmfusion.org/Howto/VirtualBox).

#### libvirt

To install libvirt, you should check the installation instructions relevant to your distribution.

Here are examples for some distributions:

- [Ubuntu](https://ubuntu.com/server/docs/libvirt)
- [Fedora](https://docs.fedoraproject.org/en-US/quick-docs/virtualization-getting-started/)
- [Arch](https://wiki.archlinux.org/title/KVM)

After installing libvirt, you need to add the `vagrant-libvirt` plugin:

- Ubuntu/Debian

  - You should follow the instructions available in the [Vagrant Libvirt Documentation](https://vagrant-libvirt.github.io/vagrant-libvirt/installation.html#ubuntu--debian).

  ```bash
  vagrant plugin install vagrant-libvirt
  ```

- Fedora

  ```bash
  sudo dnf install vagrant-libvirt
  ```

- Arch

  - You should follow the instructions available in the [Arch Wiki](https://wiki.archlinux.org/title/Vagrant).

### Ansible

Ansible is a tool that allows you to automate tasks on your infrastructure.

#### Ansible for Linux

You can find specific instructions for installing Ansible on your distribution in the [Ansible documentation](https://docs.ansible.com/ansible/latest/installation_guide/installation_distros.html).

If the installation instructions do not work, you can try [installing Ansible with Python 3](#ansible-with-python-3).

#### Ansible for Windows (WSL)

You should follow the instructions in [Ansible for Linux](#ansible-for-linux).

#### Ansible for MacOS

To install Ansible on MacOS, you can run the following commands:

```bash
brew update
brew install ansible
```

If the installation instructions do not work, you can try [installing Ansible with Python 3](#ansible-with-python-3).

#### Ansible with Python 3

If any of the above installation methods do not work, you can try installing Ansible with Python 3.

```bash
python3 -m pip install --user ansible
```

### Docker

Docker is a containerization platform that allows you to run applications in isolated environments.

#### Docker for Linux

In Linux, you have two options: Docker Engine and Docker Desktop.
Docker Engine has been tested and is known to work with niployments.
Docker Desktop provides stronger isolation and is not tested, but it *might* work. It is recommended to use Docker Engine.

**Docker Engine**

To install Docker Engine, you should follow the instructions available in the [Docker Engine documentation](https://docs.docker.com/engine/install/).

> [!IMPORTANT]
> After finishing the installation, don't forget to follow the instructions in the [Manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) section.

**Docker Desktop**

To install Docker Desktop, you should follow the instructions available in the [Docker Desktop documentation](https://docs.docker.com/desktop/install/linux/).

#### Docker for Windows (WSL)

To install Docker on Windows, you should follow the instructions available in the [Docker documentation](https://docs.docker.com/desktop/install/windows-install/).

#### Docker for MacOS

To install Docker on MacOS, you should follow the instructions available in the [Docker documentation](https://docs.docker.com/desktop/install/mac-install/).

### Kubectl

Kubectl is a tool that allows you to interact with Kubernetes clusters.

#### Kubectl for Linux

To install `kubectl` on Linux, you should follow the instructions available in the [Kubectl documentation](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-using-other-package-management).

#### Kubectl for Windows (WSL) and MacOS

`kubectl` is automatically installed with Docker Desktop for Windows and MacOS. As such, you don't need to install it separately.

### Helm

Helm is a "package manager" for Kubernetes. It allows you to install and manage applications on your Kubernetes cluster.

#### Helm for Linux

To install Helm on Linux, you should follow the instructions available in the [Helm documentation](https://helm.sh/docs/intro/install). If you're on Fedora or Debian/Ubuntu, you should follow [these instructions](https://helm.sh/docs/intro/install/#from-apt-debianubuntu) instead.

#### Helm for Windows (WSL)

To install Helm on WSL, follow the instructions in [Helm for Linux](#helm-for-linux), according to your WSL distribution.

#### Helm for MacOS

To install Helm on MacOS, you should execute the following commands:

```bash
brew update
brew install helm
```

### Kind

Kind is a tool that allows you to run and develop with Kubernetes clusters locally.

#### Kind for Linux

To install Kind on Linux, you should follow the instructions available in the [Kind documentation](https://kind.sigs.k8s.io/docs/user/quick-start/#installing-from-release-binaries).

#### Kind for Windows (WSL)

Kind on WSL is [not very well supported](https://kind.sigs.k8s.io/docs/user/known-issues/#failure-to-create-cluster-on-wsl2). However, you can try it either way.

To install Kind on WSL, you should follow the instructions in [Kind for Linux](#kind-for-linux).
After the installation, you should follow the instructions in the [Settings for Docker Desktop](https://kind.sigs.k8s.io/docs/user/quick-start/#settings-for-docker-desktop) section.

#### Kind for MacOS

To install Kind on MacOS, you should execute the following commands:

```bash
brew update
brew install kind
```

After the installation, you should follow the instructions in the [Settings for Docker Desktop](https://kind.sigs.k8s.io/docs/user/quick-start/#settings-for-docker-desktop) section.

### Cilium

Cilium is a networking tool that allows you to create, manage and monitor network policies.

#### Cilium for Linux and MacOS

To install Cilium on Linux and MacOS, you should follow the instructions available in the [Cilium documentation](https://docs.cilium.io/en/stable/gettingstarted/k8s-install-default/#install-the-cilium-cli).

#### Cilium for Windows (WSL)

To install Cilium on WSL, you should follow the instructions in [Cilium for Linux and MacOS](#cilium-for-linux-and-macos).

### Node.js

Node.js is a JavaScript runtime that allows you to run JavaScript code on your computer.

#### Node.js for Linux and Windows (WSL)

To install Node.js on Linux and on WSL, you should execute the following commands:

```bash
# installs nvm (Node Version Manager)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
# download and install Node.js (you may need to restart the terminal)
nvm install 20
# enable PNPM
corepack enable
```

#### Node.js for MacOS

To install Node.js on MacOS, you should execute the following commands:

```bash
brew update
brew install node@20
```
