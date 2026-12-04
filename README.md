# Agentic AI for machine learning

Materials for the workshop: setup instructions, a hands-on notebook, the Agentomics skills and the slides.

**Before the workshop**, please follow the [setup](#setup): install Docker and the Agentomics app, and download the Agentomics Docker image.

## Setup

Agentomics runs its work inside Docker, so install Docker first and then the Agentomics app. The installers are for Apple-silicon Macs (M1 or newer), x64 Windows and x86-64 Linux.

### 1. Install Docker

**macOS**

1. Download Docker Desktop for Mac with Apple silicon from [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Open `Docker.dmg` and drag Docker to Applications.
3. Open Docker and accept the terms.

**Windows** (Windows 10 22H2 or Windows 11, x64, 8 GB RAM)

1. Open PowerShell as administrator, run the command below and restart the computer:

   ```powershell
   wsl --install
   ```

   If WSL is already installed, run `wsl --update` instead.
2. Download Docker Desktop for Windows from [docs.docker.com/get-docker](https://docs.docker.com/get-docker/) and install it with the default options.
3. Open Docker Desktop and accept the terms.

**Linux** (Ubuntu, Debian, Fedora and others)

1. Install Docker Engine:

   ```bash
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   ```

2. Allow your user to run Docker, then log out and back in:

   ```bash
   sudo usermod -aG docker $USER
   ```

**Check Docker** (all systems). With Docker running, this command prints "Hello from Docker!":

```bash
docker run hello-world
```

### 2. Install the Agentomics app

All installers are on the [Agentomics release page](https://github.com/BioGeMT/agentomics-ml/releases/latest).

**macOS**

1. Download [`Agentomics-mac-arm64.dmg`](https://github.com/BioGeMT/agentomics-ml/releases/latest/download/Agentomics-mac-arm64.dmg).
2. Open it and drag Agentomics to Applications.

**Windows**

1. Download and run [`Agentomics-windows-x64.exe`](https://github.com/BioGeMT/agentomics-ml/releases/latest/download/Agentomics-windows-x64.exe).
2. If Windows shows "Windows protected your PC", select **More info**, then **Run anyway**.

**Linux, Ubuntu or Debian**

```bash
curl -LO https://github.com/BioGeMT/agentomics-ml/releases/latest/download/Agentomics-linux-amd64.deb
sudo apt install ./Agentomics-linux-amd64.deb
```

Then open Agentomics from the applications menu.

**Linux, other distributions**

```bash
curl -LO https://github.com/BioGeMT/agentomics-ml/releases/latest/download/Agentomics-linux-x86_64.AppImage
chmod +x Agentomics-linux-x86_64.AppImage
./Agentomics-linux-x86_64.AppImage
```

The AppImage needs the FUSE 2 library (`libfuse2` on most distributions).

### 3. Download the Agentomics Docker image

Agentomics runs inside this Docker image. Please download it before the workshop: it is 5.2 GB on Windows and Linux and 0.8 GB on Apple-silicon Macs. Start Docker first, then run:

```bash
docker pull biogemt/agentomics:2.1.0
```

The image version must match the version of the app. If the [release page](https://github.com/BioGeMT/agentomics-ml/releases/latest) shows a version newer than 2.1.0, use that number instead.

## Hands-on: build your first agent

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dimostzim/norway-workshop/blob/main/notebooks/hands_on_first_agent.ipynb)

The [notebook](notebooks/hands_on_first_agent.ipynb) builds an agent step by step: an LLM, the context, a tool, the tool definition, a tool call and the agent loop. Open it in Colab, select **File → Save a copy in Drive**, and run the cells in order. You get the workshop key during the workshop; the notebook asks for it in step 1.

To run it locally instead, open it in Jupyter: its first cell installs the packages it needs.

## Agentomics skills

[`agentomics-skill/`](agentomics-skill/) holds agent skills that follow the Agentomics loop inside a coding agent such as Claude Code or Codex. We use them in the Part 3 demo. Its [README](agentomics-skill/README.md) explains how to install them and how they differ from the Agentomics app.

The folder is a copy of [BioGeMT/agentomics-skill](https://github.com/BioGeMT/agentomics-skill/tree/feature/agentomics-skill), branch `feature/agentomics-skill`, commit `580fb6a`.

## Slides

[`slides.html`](slides.html) holds all the workshop slides. Download the repository (**Code → Download ZIP**), unzip it and open `slides.html` in a browser; move between slides with the arrow keys.
