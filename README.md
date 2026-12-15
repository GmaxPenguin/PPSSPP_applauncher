# PPSSPP Desktop Launcher

A Linux desktop app launcher built on top of **PPSSPP**, bringing the PlayStation Portable's iconic XrossMediaBar (XMB) interface to the desktop.

## Overview

The launcher uses PPSSPP's ability to boot into the XMB interface and uses the XMB as its primary navigation system.

Instead of being limited to PSP content, it aims to integrate with the host Linux system.

### Features

- **Application Launcher** – Browse and launch installed Linux applications directly from the XMB interface.
- **Music Player** – Browse and access your music collection.
- **Photo Viewer** – Browse and view images from your system.
- **Video Player** – Browse and play local video files.
- **PSP Interface** – Uses the ability of PPSSPP to boot into XMB.
- **Linux Integration** – Attempts to connects the PSP interface with native Linux applications and functionality.

## Project Goals

The objective is to repurpose PPSSPP into something more than an emulator.

The project aims to:
- Integrate native Linux applications into the PSP interface.
- Preserve the original PSP navigation experience.
- Provide a unified interface for applications and multimedia.
- Keep the underlying Linux desktop fully functional.

PPSSPP handles the interface, while Linux continues to handle actual desktop applications and system operations.

## Current Development

This project is currently under development.

Planned and ongoing work includes:

- Indexing installed Linux applications.
- Launching native applications through the XMB.
- Replacing PSP-specific functionality with Linux equivalents where appropriate.
- Improving multimedia library integration.
- Refining desktop-specific navigation and behavior.

## Requirements

- PPSSPP- From flatpak
- Linux – Ubuntu 26.04 supported, you may try on other distros.
- Python 3.xx

## Installation

- Refer to INSTRUCTIONS.md for installation instructions
- INSTRUCTIONS.md and xmb-launcher.zip can be found in releases.

## Please note
- Performance may vary according to the device and graphical settings used in ppsspp

**Status:** Work in Progress  
**Platform:** Linux  
**Base:** PPSSPP
