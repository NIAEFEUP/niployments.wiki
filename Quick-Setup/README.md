# Quick Setup

## Table of Contents

- [Pre-requisites](#pre-requisites)

  - [Vagrant](#vagrant)
  - [Ansible](#ansible)
  - [Docker](#docker)
  - [Kubectl](#kubectl)
  - [Kubectx and Kubens (optional, but recommended)](#kubectx-and-kubens-optional-but-recommended)
  - [K9s (optional, but recommended)](#k9s-optional-but-recommended)
  - [Helm](#helm)
  - [Kind](#kind)
  - [Cillium](#cillium)
  - [Node.js](#nodejs)

## Pre-requisites

In order to develop niployments, you will need to install a few tools.
Below you will find instructions on how to install them.

> [!CAUTION]
>
> Windows support for developing niployments is non-existent at the moment.
> As such, if you're on Windows, it is heavily recommended that you either use WSL or dual-boot your computer with a Linux distribution.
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

# Fedora/CentOS
dnf search vagrant
## Fedora/CentOS has a packaged version :)
sudo dnf install vagrant
```

If a packaged version is not available, you should follow the instructions in the [Official Vagrant documentation](https://developer.hashicorp.com/vagrant/install).

#### Vagrant for Windows (WSL)

On WSL, you should follow the [instructions for Linux](#vagrant-for-linux).

Then, you need to follow the instructions available in the [Vagrant documentation](https://developer.hashicorp.com/vagrant/docs/other/wsl#windows-access) for usage on WSL.

#### Vagrant for MacOS

You should follow the instructions in the [Official Vagrant documentation](https://developer.hashicorp.com/vagrant/install).

### Vagrant Providers

Vagrant Providers are plugins that allow Vagrant to interact with different virtualization providers.

You can either use VirtualBox (available on all platforms) or libvirt (available on Linux only).

#### VirtualBox

To install VirtualBox, you should follow the instructions available in the [VirtualBox documentation](https://www.virtualbox.org/wiki/Downloads).

#### libvirt

To install libvirt, you should check the installation instructions relevant to your distribution.

[](./quick-setup/ubuntu.md#ola)

### Ansible

### Docker

### Kubectl

### Kubectx and Kubens (optional, but recommended)

### K9s (optional, but recommended)

### Helm

### Kind

### Cillium

### Node.js

