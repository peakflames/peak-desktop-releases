# Peak Desktop releases

[![Latest release](https://img.shields.io/github/v/release/peakflames/peak-desktop-releases)](https://github.com/peakflames/peak-desktop-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/peakflames/peak-desktop-releases/total)](https://github.com/peakflames/peak-desktop-releases/releases)
![Platforms](https://img.shields.io/badge/platforms-Windows%2011%20%7C%20macOS%20(Apple%20silicon)%20%7C%20Linux%20(Debian)-blue)
[![Discord](https://img.shields.io/badge/Discord-Join%20the%20server-5865F2?logo=discord&logoColor=white)](https://discord.gg/rXzph4Y5B)
[![Discussions](https://img.shields.io/github/discussions/peakflames/peak-desktop-releases)](https://github.com/peakflames/peak-desktop-releases/discussions)

Peak Desktop is a small desktop app that shows where a peak-workflow project stands (its epics, their status and when
each was done) and what a peak-workflow autopilot run is doing (its queue, current step, spend and what is waiting for
you). It also has a terminal in the project's folder, in tabs and split panes, where you run your own shell and any
coding agent.

This repository holds the releases only. The latest is on
[Releases](https://github.com/peakflames/peak-desktop-releases/releases/latest).

## Screenshots

**Overview**: every epic on a timeline, by phase, with what autopilot is doing now.

![The Overview screen: the epics of a sample project on a timeline, by phase](screenshots/overview.png)

**Board**: one card per epic, by status, with the outcome of the current autopilot run.

![The Board screen: one card per epic in five status columns](screenshots/board.png)

**Terminal**: your own shell in the project's folder, here running Claude Code's `/peak-workflow:status`.

![The Terminal screen running Claude Code, showing a project status report](screenshots/terminal.png)

**Features**: every requirement with its state, the epic that built it and the tests that name it.

![The Features page: one feature read as a document, each requirement with its state, epic and tests](screenshots/0.14.0/features.png)

**Product vision**: the vision as a page, each section with a count of the requirements that trace to it.

![The Product vision page: each section with a count of the requirements that trace to it](screenshots/0.14.0/pv.png)

**Concept of operations**: each scenario step with its count; a step no requirement covers is marked.

![The Concept of operations page: each step with its count, and one marked Not covered](screenshots/0.14.0/conops.png)

**Tracing**: a graph from a section, step, requirement or test file, down to the tests that check it.

![The Tracing graph from a vision section: its requirements, folded under their feature, and the tests that name them](screenshots/0.14.0/tracing.png)

**Git graph**: your commits with their branches, tags and uncommitted changes, and what a sync would pull and push.

![The Git graph: a project's commits with their branches, a tag, a merge, and rows for uncommitted, outgoing and incoming changes](screenshots/0.15.0/git-graph.png)

## Install from a terminal (recommended)

Peak Desktop is not signed yet, so a file downloaded with a browser makes Windows SmartScreen or macOS Gatekeeper warn
you (Linux does not). A file downloaded from a terminal is not marked as coming from the internet, so neither warning appears. Each
command below downloads the latest release and installs it; run it again later to update. Nothing else is needed: no
account, no extra tools.

**Windows 11** (PowerShell): downloads the installer and runs it. No administrator rights are needed.

```powershell
$ProgressPreference='SilentlyContinue'; $a=(irm https://api.github.com/repos/peakflames/peak-desktop-releases/releases/latest).assets | ? name -like '*.exe'; $f="$env:TEMP\$($a.name)"; iwr $a.browser_download_url -OutFile $f; & $f
```

**macOS** (Apple silicon, Terminal): copies `peak-desktop.app` into `/Applications`, removes an older
`Peak Desktop.app` if there is one, and opens it.

```bash
u=$(curl -fsSL https://api.github.com/repos/peakflames/peak-desktop-releases/releases/latest | grep -o 'https://[^"]*\.dmg' | head -1) && d=$(mktemp -d) && curl -fL --progress-bar -o "$d/PeakDesktop.dmg" "$u" && m=$(hdiutil attach -nobrowse "$d/PeakDesktop.dmg" | awk -F'\t' '/\/Volumes\//{print $NF}') && ditto "$m/peak-desktop.app" "$d/peak-desktop.app" && hdiutil detach "$m" && rm -rf "/Applications/Peak Desktop.app" "/Applications/peak-desktop.app" && ditto "$d/peak-desktop.app" "/Applications/peak-desktop.app" && rm -rf "$d" && open "/Applications/peak-desktop.app"
```

**Linux** (Debian family, x86-64: Ubuntu 24.04 or later, Mint 22 or later, Debian 13): downloads the `.deb` and
installs it with `apt`, which asks for your password. Then open Peak Desktop from the app menu.

```bash
u=$(curl -fsSL https://api.github.com/repos/peakflames/peak-desktop-releases/releases/latest | grep -o 'https://[^"]*_amd64\.deb' | head -1) && d=$(mktemp -d) && curl -fL --progress-bar -o "$d/peak-desktop.deb" "$u" && sudo apt install -y "$d/peak-desktop.deb"
```

## Install from a browser

Download the `.exe` (Windows), `.dmg` (macOS) or `.deb` (Linux) from
[the latest release](https://github.com/peakflames/peak-desktop-releases/releases/latest), then:

- **Windows 11:** run `Peak-Desktop-Setup-<version>.exe`. If Windows shows "Windows protected your PC", select
  **More info**, then **Run anyway**.
- **macOS (Apple silicon):** open the `.dmg`, drag Peak Desktop to Applications and open it. When macOS refuses, go to
  System Settings > **Privacy & Security** and select **Open Anyway**.
- **Linux:** in the download's folder run `sudo apt install ./peak-desktop_<version>_amd64.deb`, then open Peak Desktop
  from the app menu. Linux does not warn.

## Updating

There are no automatic updates. Install a newer release over the one you have (the terminal commands above do this);
your settings are kept.

## Problems and questions

Ask a question or chat on [Discord](https://discord.gg/rXzph4Y5B).

To report a problem, open an issue in this repository's [Issues](https://github.com/peakflames/peak-desktop-releases/issues), with the
version (shown in Settings ▸ About) and your system.
