# Arch-Installer

<p align="center">
  <strong>A personal Arch Linux installation project.</strong>
  <br>
  Automating the installation and initial configuration of Arch Linux.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OS-Arch%20Linux-1793D1?style=flat-square&logo=arch-linux&logoColor=white" alt="Arch Linux">
  <img src="https://img.shields.io/badge/Shell-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash">
  <img src="https://img.shields.io/badge/Platform-x86__64-blue?style=flat-square" alt="x86_64">
</p>

---

## Overview

**Arch-Installer** is my personal project for automating the installation and initial setup of Arch Linux.

The goal is to simplify the installation process, reduce repetitive manual configuration, and create a reproducible starting point for a customized Arch Linux system.

Instead of repeating installation commands and configuration steps every time, this project brings the process together into an organized installation workflow.

## Goals

- Simplify Arch Linux installation.
- Automate repetitive setup tasks.
- Keep the installation process organized.
- Reduce unnecessary manual configuration.
- Provide a consistent starting point for a personal Linux environment.
- Make future installations easier to reproduce.

## Installation

### 1. Download Arch Linux

Download the official Arch Linux ISO:

https://archlinux.org/download/

Create a bootable USB using your preferred tool and boot into the Arch Linux live environment.

### 2. Connect to the Internet

Verify your network connection:

```bash
ping -c 3 archlinux.org
```

### 3. Clone the repository

Install Git if necessary:

```bash
pacman -Sy --needed git
```

Clone the project:

```bash
git clone https://github.com/faustpx/Arch-Installer.git
cd Arch-Installer
```

### 4. Run the installer

Review the installation script before executing it.

```bash
ls -la
```

Run the appropriate installer entry point provided by the repository.

> **Important:** Installation can modify disk partitions, format filesystems, install packages, and change system configuration. Review the scripts and verify your target disk before proceeding.

## Project Structure

```text
Arch-Installer/
├── ...
└── README.md
```

See the repository files for the actual installer scripts and configuration structure.

## Requirements

- An x86_64-compatible computer.
- Official Arch Linux installation media.
- Working internet connection.
- A supported storage device.
- Basic familiarity with Linux and disk partitioning.

## Safety Notice

This project is provided as-is.

- Back up important data before installation.
- Verify the target disk carefully.
- Understand partitioning and formatting operations before proceeding.
- Review installation scripts before running them.
- Do not assume existing operating systems or partitions will be preserved.

**Use at your own risk.**

## Related Project

Looking for my desktop configuration?

Check out my [Dotfiles](https://github.com/faustpx/Dotfiles) repository.

It contains my personal Arch Linux desktop environment, Niri configuration, themes, application settings, and installation scripts.

## License

See the [LICENSE](LICENSE) file for licensing information.

---

<p align="center">
  <strong>Built and maintained by Faust.</strong>
  <br>
  <a href="https://github.com/faustpx">GitHub Profile</a>
</p>
