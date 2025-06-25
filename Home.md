# PCILeech Firmware Generator — Wiki Home

A one-command tool that clones a *real* PCIe device and spits out a fully-functional DMA FPGA bitstream for security research. No guesswork, no copy-pastas—just donor hardware in, firmware out.

---

## 🚀 Quick Navigation
| **Start Here** | **Deep Dives** | **How-Tos** | **Community** |
|:---|:---|:---|:---|
| [[Installation Guide]] | [[Architecture]] | [[Supported Boards]] | [[Discussions]] |
| [[Quick Start]] | [[DMA Background]] | [[Troubleshooting]] | [[Issues]] |

---

## What Is It?
PCILeech FW Generator extracts a donor card’s PCIe configuration and automatically builds an FPGA “twin” with matching IDs, BAR layout, MSI-X table, and behaviour quirks—perfect for red-team ops, driver testing, or low-level hardware hacking.

### Key Capabilities
* Real-device **configuration capture** (full 4 kB config space + BARs)  
* Exact **MSI-X table** and interrupt behaviour replication  
* Deterministic **variance seeding** tied to donor serials  
* **Behavioural profiling** to mimic device-specific quirks  
* Auto-generated **SystemVerilog** PCIe endpoint core  
* **Containerised build** pipeline (Podman/Vivado)  
* Guided **TUI** for first-time users

---

## Entry Points
| Interface | Command | Best For |
|-----------|---------|----------|
| **TUI** | `pcileech-tui` | Guided workflows |
| **CLI** | `pcileech-generate` | Scripting / CI |
| **Builder** | `pcileech-build` | Batch synthesis |
| **Legacy** | `generate.py` | Dev only |

---

## Requirements
### Software
* Linux (primary target)  * Vivado 2022.2+  
* Podman (rootless)    * Python ≥ 3.9  
* VFIO / IOMMU enabled

### Hardware
* **Donor PCIe card** (cheap NIC etc.)  
* **DMA board**: 75t484_x1, 35t325_x4, 100t484_x1  
* **USB-JTAG dongle** for flashing

---

## ⚠️ Safety First
* **Security** – firmware embeds real IDs; treat it like credentials.  
* **Stability** – VFIO can wedge the host; be ready to hard-reboot.  
* **Isolation** – build on a separate box, never on the attack target.

---

## Use Cases
* Red-team DMA implants & detection-evasion tests  
* Hardware security research & driver fuzzing  
* FPGA PCIe learning sandbox

---

## Documentation Map
* **Guides & Tutorials** – step-by-step workflows  
* **Reference** – CLI/TUI, API, SystemVerilog output  
* **Advanced Topics** – in-depth customisation and board support  
* **Troubleshooting** – common failures & fixes

---

## Community
* **Repo**: <https://github.com/ramseymcgrath/PCILeechFWGenerator>  
* **Issues / PRs**: help squash bugs or add features  
* **Discussions**: ask questions, share builds

---

[![Get Started](https://img.shields.io/badge/-Installation%20Guide-blue?style=for-the-badge)](Installation-Guide)
