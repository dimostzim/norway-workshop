# Agentic AI for machine learning

Slides, setup instructions and hands-on notebooks for the workshop. Please install Docker and the Agentomics app, and download its Docker image, before the workshop.

| Material | Topic | Open |
| --- | --- | --- |
| [Setup](#setup) | Install Docker and the Agentomics app, and download its Docker image | [Instructions](#setup) |
| [Hands-on 1](notebooks/hands_on_first_agent.ipynb) | Build your first agent: LLM, context, tools, tool calls and the agent loop | [Colab](https://colab.research.google.com/github/dimostzim/norway-workshop/blob/main/notebooks/hands_on_first_agent.ipynb) |
| [Agentomics skills](skills/) | Agent skills that follow the Agentomics loop, used in the Part 3 demo | [Install](skills/README.md) |
| [Slides](slides.html) | All workshop slides | Download the file and open it in a browser |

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

## Hands-on notebooks

Open a notebook in Colab, select **File → Save a copy in Drive**, and run the cells in order. You get the workshop key during the workshop; the notebook asks for it in its first steps. Colab links open the version on GitHub's `main` branch.

To run a notebook locally instead, open it in Jupyter: its first cell installs the packages it needs.
