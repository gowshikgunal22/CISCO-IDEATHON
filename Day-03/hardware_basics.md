# Day 3 – Computer Hardware Basics (Verified on HP Victus)

| Field | Details |
| :--- | :--- |
| **Challenge** | BIT Open Hiring Challenge – Cisco Ideathon 2026 (ID: 48) |
| **Domain** | Domain 3 – Emerging Technologies |
| **Week / Day** | Week 1 – Day 3 |
| **Verified Device** | Victus by HP Gaming Laptop `15-fb3xxx` |
| **Verification Method** | Read-only PowerShell (`Get-CimInstance`, `Get-PhysicalDisk`, `Get-Volume`, `nvidia-smi`) |
| **Observation Date** | 2026-12-28 *(point-in-time snapshot; dynamic values such as free disk space may change over time)* |

> All hardware details below were verified directly on this Windows 11 laptop. No specifications were estimated or invented.

---

## 1. Central Processing Unit (CPU)

The **CPU** fetches, decodes, and executes instructions using the Arithmetic Logic Unit (ALU), Control Unit, and high-speed caches.

- **Installed CPU:** `AMD Ryzen 7 7445HS w/ Radeon 740M Graphics`
- **Manufacturer:** `AuthenticAMD`
- **Physical Cores:** `6`
- **Logical Processors (Threads):** `12`
- **Base / Reported Max Clock:** `3201 MHz` (~3.2 GHz)

*Concept:* Multiple cores and threads allow concurrent task execution (e.g., running VS Code, browser tabs, background services, and terminals smoothly).

## 2. Random Access Memory (RAM)

**RAM** is fast, *volatile* primary memory holding currently executing programs and active data. Its contents clear when powered off.

- **Total Usable Physical Memory:** `~15.23 GiB` (`16,357,158,912` bytes; remainder reserved by firmware/integrated graphics)
- **Installed Module:** `16 GB` (`17,179,869,184` bytes), `5600 MT/s`
- **Memory Manufacturer:** `Micron Technology`
- **Module Type (`SMBIOSMemoryType: 34`):** DDR5

*Concept:* More RAM reduces disk paging ("swapping"), keeping multitasking responsive.

## 3. Storage (NVMe SSD)

**Secondary storage** is *non-volatile* — it retains the OS, apps, and files when powered off.

- **Physical Drive:** `SK hynix BC901 HFS512GEJ9X108N`
- **Media / Bus Type:** `NVMe SSD` (~`512 GB` / `512,110,190,592` bytes)
- **Health Status:** `Healthy`

### Logical Partitions (`NTFS`)

| Drive | Label | File System | Total Size | Free Space (at check) | Health |
| :---: | :--- | :---: | :---: | :---: | :---: |
| `C:` | `Windows` | `NTFS` | `319.90 GiB` | `63.06 GiB` | Healthy |
| `D:` | `New Volume` | `NTFS` | `28.00 GiB` | `13.81 GiB` | Healthy |
| `E:` | `New Volume` | `NTFS` | `128.00 GiB` | `70.44 GiB` | Healthy |

*SSD vs. HDD:* NVMe SSDs use flash memory over PCIe with no moving parts — dramatically faster boot times, file access, and shock resistance compared to spinning mechanical HDDs.

## 4. Motherboard (Baseboard)

The **motherboard** connects and provides communication pathways (buses, PCIe lanes, power delivery, firmware) between CPU, RAM, storage, GPU, network adapters, and I/O ports.

- **Manufacturer:** `HP`
- **Product / Board ID:** `8DD0`

## 5. Graphics Processing Units (GPUs)

This laptop uses a dual-GPU (hybrid graphics) configuration:

| GPU | Type | Dedicated VRAM | Driver Version |
| :--- | :--- | :--- | :--- |
| **AMD Radeon 740M Graphics** | Integrated (iGPU) | `512 MiB` (system-shared available) | `32.0.32031.5009` |
| **NVIDIA GeForce RTX 4050 Laptop GPU** | Discrete (dGPU) | `6141 MiB` (~6 GB, verified via `nvidia-smi`) | `610.91` |

*Note on accuracy:* Windows WMI (`Win32_VideoController.AdapterRAM`) uses a 32-bit integer that caps reported VRAM around 4 GB. Running `nvidia-smi` confirmed the true dedicated VRAM of **6141 MiB**.

*Concept:* The integrated GPU handles lightweight desktop rendering to save battery, while the discrete RTX GPU accelerates heavy 3D graphics, CUDA, and AI/ML workloads.

## 6. Input / Output Devices & Peripherals

| Category | Verified Device(s) |
| :--- | :--- |
| **Keyboard (Input)** | Standard PS/2 Keyboard (built-in laptop keyboard) |
| **Pointing Device (Input)** | ELAN Input Device (precision touchpad) |
| **Display (Output)** | Built-in `Generic PnP Monitor` (`1920 × 1080` Full HD) |
| **Audio (Input/Output)** | Realtek High Definition Audio, AMD Audio / USB Audio / High Definition Audio, NVIDIA High Definition Audio, NVIDIA Broadcast, VB-Audio Voicemeeter VAIO |
| **Wireless Networking** | Realtek `8852BE-VT` Wireless LAN Wi-Fi 6 PCI-E NIC (Active, `286.5 Mbps` link speed at check) |
| **Wired Networking** | Realtek Gaming GbE Family Controller (Ethernet, Disconnected) |
| **Virtual / Other Adapters** | VMware Virtual Ethernet Adapters (`VMnet1`, `VMnet8`), Bluetooth PAN, OpenVPN virtual adapters |

## 7. Ports & Common Peripherals Concept

Standard laptop ports connect external peripherals safely:
- **USB-A / USB-C:** Data transfer, peripherals (mouse, keyboard, flash drives), external SSDs.
- **HDMI:** External monitor or projector video/audio output.
- **RJ-45 (Ethernet):** Wired local network connection (lower latency and higher stability than Wi-Fi).
- **3.5 mm Audio Jack:** Wired headphones/headsets.
- **Power Barrel / Charging Port:** Dedicated regulated DC power input.

*(Verify exact physical port labels on your HP Victus 15-fb3xxx chassis when photographing/taking notes.)*

---

## Practical Verification Commands Used

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed
Get-CimInstance Win32_PhysicalMemory | Select-Object Capacity, Speed, Manufacturer
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, BusType, Size, HealthStatus
Get-Volume | Where-Object { $_.DriveLetter } | Select-Object DriveLetter, FileSystem, SizeRemaining, Size
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv,noheader
```

## Screenshot Evidence Checkpoint

- `Evidences/Day-03-Hardware-Information.png` — Captured & verified screenshot from **Task Manager → Performance** (`Ryzen 7 7445HS`, `16 GB DDR5`, `NVMe SSD`, `RTX 4050` / `Radeon 740M`).
