# Kernel Pressure

**Expose. Explore. Explain.**

Kernel Pressure is a read-only Linux Pressure Stall Information (PSI) inspector for CPU, memory, I/O and IRQ pressure where exposed.

Current release: **0.0.7**

Repository: <https://github.com/linspectacles/kernel-pressure>

<p align="center">
  <a href="https://github.com/linspectacles/linspectacles/blob/main/screenshots/applets/kernel-pressure.png">
    <img
      src="https://raw.githubusercontent.com/linspectacles/linspectacles/main/screenshots/applets/kernel-pressure.png"
      alt="Kernel Pressure screenshot"
      width="900"
    >
  </a>
</p>

## Overview

Kernel Pressure answers a focused question: **what CPU, memory, I/O and IRQ pressure values is the running kernel reporting through PSI?**

The applet reports information available from its documented Linux sources. Data that is unavailable, restricted, or not reported by those sources remains explicitly unavailable rather than being inferred.

## Highlights

- CPU pressure from `/proc/pressure/cpu`.
- Memory pressure from `/proc/pressure/memory`.
- I/O pressure from `/proc/pressure/io`.
- IRQ pressure from `/proc/pressure/irq`, when exposed by the running kernel.
- Preserves kernel-reported `some` / `full` scopes where exposed.
- Shows `avg10`, `avg60`, `avg300` and cumulative `total` stalled time as reported.

## Data sources and acquisition

- `/proc/pressure/cpu`.
- `/proc/pressure/memory`.
- `/proc/pressure/io`.
- `/proc/pressure/irq` (when available). Its absence is reported separately.

## Interface

Kernel Pressure follows the LinSpectacles inventory + **Metadata Details** pattern where applicable: an acquired inventory remains separate from the details for the selected record, and search/filter controls operate on the data the applet has actually collected.

**Options** provides **Appearance**, **Sources**, **Export**, and **About**.

## Read-only and scope boundaries

Kernel Pressure reports PSI values without assigning arbitrary good/bad thresholds or inferring overall system health. It reads the four procfs PSI interfaces where available and does not alter scheduler, memory, I/O or IRQ behaviour.

## Useful keyboard shortcuts

| Command | Shortcut |
| --- | --- |
| Show / hide Metadata Details | `F3` |
| Toggle Horizontal / Vertical details | `Ctrl+L` |
| Refresh inventory | `Shift+F5` |
| Options | `Ctrl+/` |

## Running from source

The supplied source is directly runnable on Linux. The Python-side requirements are:

- Python 3.
- PyQt6 for the graphical interface.

Create a local virtual environment if you do not already have the required Python packages in the environment you want to use:

The standalone launcher imports the `linspectacles_kernel_pressure` package. If your extracted source folder has a different name (for example, `kernel-pressure-main` after downloading from GitHub), rename it to `linspectacles_kernel_pressure` first. Run the following commands from its parent directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install PyQt6
python3 linspectacles_kernel_pressure/standalone.py
```

## LinSpectacles Hub

This applet can run independently, but it can also be installed and used inside **[LinSpectacles Hub](https://github.com/linspectacles/linspectacles-hub)**.

LinSpectacles Hub is the optional workbench for the LinSpectacles applet family. It provides shared applet discovery, navigation and management while each inspector remains independently runnable.

To install a portable or user applet through the Hub, open **Configuration... → Applets** and add the applet ZIP. Once discovered, the applet can be enabled and opened from the Hub navigation.

System-installed applets are discovered by the Hub from its system applet store and remain managed by the system package manager.

## Source layout and LinSpectacles integration

The applet source is contained in:

```text
linspectacles_kernel_pressure/
├── __init__.py
├── applet.json
├── LICENSE
├── README.md
├── standalone.py
└── kernel_pressure/
    ├── __init__.py
    ├── _support.py
    ├── applet.py
    └── icon.png
```

`applet.json` defines the applet's LinSpectacles identity and integration metadata. `standalone.py` provides direct standalone launching, while the applet entrypoint allows the same inspector to run inside LinSpectacles Hub.

## Configuration

The applet saves Metadata Details layout and Metadata Details visibility.

Persisted UI state does not grant the applet permission to modify the inspected Linux subsystem.

## License

GNU General Public License v3.0 or later. See [`LICENSE`](LICENSE).

## Links

- LinSpectacles organisation: <https://github.com/linspectacles/>
- LinSpectacles Hub: <https://github.com/linspectacles/linspectacles-hub>
- LinSpectacles Fedora COPR: <https://copr.fedorainfracloud.org/coprs/brunonlinespace/linspectacles/>
- Repository: <https://github.com/linspectacles/kernel-pressure>
- Issues: <https://github.com/linspectacles/kernel-pressure/issues>

<p align="center">
  <a href="https://github.com/linspectacles/kernel-pressure">
    <img
      src="kernel_pressure/icon.png"
      alt="Kernel Pressure"
      width="256"
    >
  </a>
</p>
