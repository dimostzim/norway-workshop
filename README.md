# Agentic AI for machine learning

Materials for the workshop: setup instructions, a hands-on notebook, the Agentomics skills and the slides.

**Before the workshop**, please follow the [setup](#setup): install Docker and the Agentomics app, and download the Agentomics Docker image.

## Setup

Agentomics runs inside Docker, so you need three things: Docker, the Agentomics app and the Agentomics Docker image. Follow the section for your computer:

- [macOS](#macos), for Macs with Apple silicon (M1 or newer)
- [Windows](#windows), for Windows 10 22H2 or Windows 11 (x64, 8 GB RAM)
- [Linux](#linux), for x86-64 computers (Ubuntu, Debian, Fedora and others)

The app and the Docker image must have the same version. The commands below use 2.1.0, the latest release; if the [release page](https://github.com/BioGeMT/agentomics-ml/releases/latest) shows a newer version, use that number instead.

### macOS

The Agentomics app needs a Mac with Apple silicon. To check, open the Apple menu, select **About This Mac** and look for **Chip: Apple M1** or newer. There is no Agentomics app for Intel Macs.

1. **Install Docker.** Download [Docker Desktop for Apple silicon](https://desktop.docker.com/mac/main/arm64/Docker.dmg), open `Docker.dmg` and drag Docker to Applications.
2. **Start Docker.** Open Docker from Applications and accept the terms. If it asks you to sign in, you can skip this.
3. **Check Docker.** Open Terminal (Applications → Utilities → Terminal) and run the command below. It prints "Hello from Docker!".

   ```bash
   docker run hello-world
   ```

4. **Install the Agentomics app.** Download [`Agentomics-mac-arm64.dmg`](https://github.com/BioGeMT/agentomics-ml/releases/latest/download/Agentomics-mac-arm64.dmg), open it and drag Agentomics to Applications.
5. **Download the Agentomics Docker image** (0.8 GB). In Terminal, run:

   ```bash
   docker pull biogemt/agentomics:2.1.0
   ```

### Windows

1. **Install WSL.** Open PowerShell as administrator (right-click the Start button and select **Terminal (Admin)** or **Windows PowerShell (Admin)**), run the command below and restart the computer. If WSL is already installed, run `wsl --update` instead.

   ```powershell
   wsl --install
   ```

2. **Install Docker.** Download [Docker Desktop for Windows](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe), run it and keep the default options.
3. **Start Docker.** Open Docker Desktop and accept the terms. If it asks you to sign in, you can skip this.
4. **Check Docker.** Open PowerShell and run the command below. It prints "Hello from Docker!".

   ```powershell
   docker run hello-world
   ```

5. **Install the Agentomics app.** Download and run [`Agentomics-windows-x64.exe`](https://github.com/BioGeMT/agentomics-ml/releases/latest/download/Agentomics-windows-x64.exe). If Windows shows "Windows protected your PC", select **More info**, then **Run anyway**.
6. **Download the Agentomics Docker image** (5.2 GB). In PowerShell, run:

   ```powershell
   docker pull biogemt/agentomics:2.1.0
   ```

### Linux

1. **Install Docker.** Open a terminal and run:

   ```bash
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   ```

2. **Allow your user to run Docker.** Run the command below, then log out and back in:

   ```bash
   sudo usermod -aG docker $USER
   ```

3. **Check Docker.** Run the command below. It prints "Hello from Docker!".

   ```bash
   docker run hello-world
   ```

4. **Install the Agentomics app.** On Ubuntu or Debian, run the commands below, then open Agentomics from the applications menu:

   ```bash
   curl -LO https://github.com/BioGeMT/agentomics-ml/releases/latest/download/Agentomics-linux-amd64.deb
   sudo apt install ./Agentomics-linux-amd64.deb
   ```

   On other distributions, run the commands below. The AppImage needs the FUSE 2 library (`libfuse2` on most distributions).

   ```bash
   curl -LO https://github.com/BioGeMT/agentomics-ml/releases/latest/download/Agentomics-linux-x86_64.AppImage
   chmod +x Agentomics-linux-x86_64.AppImage
   ./Agentomics-linux-x86_64.AppImage
   ```

5. **Download the Agentomics Docker image** (5.2 GB):

   ```bash
   docker pull biogemt/agentomics:2.1.0
   ```

## Hands-on: build your first agent

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dimostzim/norway-workshop/blob/main/notebooks/hands_on_first_agent.ipynb)

The [notebook](notebooks/hands_on_first_agent.ipynb) builds an agent step by step: an LLM, the context, a tool, the tool definition, a tool call and the agent loop. Open it in Colab, select **File → Save a copy in Drive**, and run the cells in order. You get the workshop key during the workshop; the notebook asks for it in step 1.

To run it locally instead, open it in Jupyter: its first cell installs the packages it needs.

## Agentomics skills

[`agentomics-skill/`](agentomics-skill/) holds agent skills that follow the Agentomics loop inside a coding agent such as Claude Code or Codex. We use them in the Part 3 demo. Its [README](agentomics-skill/README.md) explains how to install them and how they differ from the Agentomics app.

The folder is a copy of [BioGeMT/agentomics-skill](https://github.com/BioGeMT/agentomics-skill/tree/feature/agentomics-skill), branch `feature/agentomics-skill`, commit `580fb6a`.

## Slides

[`slides.html`](slides.html) holds all the workshop slides. Download the repository (**Code → Download ZIP**), unzip it and open `slides.html` in a browser; move between slides with the arrow keys.

[`agentomics-talk.html`](agentomics-talk.html) holds the slides of the Agentomics talk; open it the same way.
