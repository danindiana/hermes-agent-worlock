# System Profile & Diagnostics

**Hostname**: worlock
**Date**: 2026-06-12 16:48:31
**Uptime**: 4h 28min (since 2026-06-12 12:18:48 CDT)

---

## Processor

**CPU**: AMD Ryzen 9 5950X 16-Core Processor
- **Total Cores**: 16 physical cores
- **Total Threads**: 32 logical threads (SMT enabled)
- **Architecture**: Zen 3, 7nm
- **Stepping**: 2
- **Codename**: "Matisse"
- **CCDs**: 2 CCD (Core Complex Dies)

**CPU Flags Summary**:
- Virtualization: svm, vmcb_clean, v_vmsave_vmload, lbrv, npt
- Security: rdrand, aes, sha_ni, ibrs, ibpb, stibp
- Advanced Extensions: avx2, fma, bmi1, bmi2, adx
- Performance Monitoring: perfctr_core, perfctr_nb, perfctr_llc
- AMD-specific: skinit, wdt, tce, topoext

---

## Memory

**Total RAM**: 128.5 GB (131,629,256 kB)
- **Free**: 83.3 GB (not yet allocated)
- **Available**: 121.3 GB (including cached)
- **Used**: ~43.3 GB

**Memory Breakdown**:
- Active: 23.7 GB
- Inactive: 20.2 GB
- Cached: 35.4 GB
- Buffers: 1.2 GB
- Swap: None (0 kB total)

**NUMA**: Single node (node 0)
- All 32 CPUs on same NUMA node
- Latency: 10 (local access)

---

## Storage

### Disks Overview

| Device | Size | Model | Type | Partitions |
|--------|------|-------|------|------------|
| sda | 465.8 GB | Samsung SSD 870 EVO 500GB | SSD | 1 |
| sdb | 931.5 GB | WDC WDS100T2B0A | SSD | 2 (ESP + data) |
| sdc | 931.5 GB | WDC WD10EURX | HDD | 1 |
| sdd | 10.9 TB | Seagate ST12000VN0008 | HDD | 2 (RAID0 member) |
| sde | 1.8 TB | Hitachi HUA723020ALA640 | HDD | 1 |
| sdf | 10.9 TB | Seagate ST12000VN0008 | HDD | 2 (RAID0 member) |
| sdg | 3.6 TB | WDC WD4005FZBX | HDD | 1 |
| nvme0n1 | 465.8 GB | WDS500G2X0C | NVMe | 2 (ESP + root) |
| nvme1n1 | 3.6 TB | Crucial CT4000P3PSSD8 | NVMe | 2 |
| nvme2n1 | 953.9 GB | Intel SSDPEKNW010T8 | NVMe | 2 (ESP + data) |

**Total Raw Capacity**: ~37.8 TB

### RAID Configuration

- **md0**: RAID 0 spanning 10.9 TB (sdd + sdf)
- **Status**: Active (raid0)

### Boot/ESP Partitions

3 EFI System Partitions detected:
1. nvme0n1p1 (512 MB)
2. sdb1 (512 MB)
3. nvme2n1p2 (99 MB)

Active boot entry: Boot0001 "worlock" → SHIMX64.EFI

---

## Network

### Interfaces

| Name | Status | MTU | IP Type | MAC |
|------|--------|-----|---------|-----|
| lo | UP | 65536 | Loopback | 00:00:00:00:00:00 |
| enp9s0 | UP | 1500 | Ethernet (Intel I211) | 9c:6b:00:13:78:79 |
| wlp7s0 | UP | 1500 | WiFi (Intel AX200) | f0:9e:4a:4a:ad:df |
| br-73ea469612fa | UP | 1500 | Docker Bridge | 52:da:b5:80:d6:7f |
| docker0 | DOWN | 1500 | Docker Bridge | 22:bc:57:da:6a:f2 |
| br-13c044b77bd3 | DOWN | 1500 | Docker Bridge | f6:97:65:4f:53:59 |
| veth4c49735 | UP | 1500 | veth (Docker) | d6:63:33:b0:e3:ef |

### Network Drivers

- **Ethernet (enp9s0)**: 
  - Driver: igb (Intel Gigabit Driver)
  - Firmware: 0.4-1
  - IRQs: PCI-MSIX (67-71) with high traffic

- **WiFi (wlp7s0)**:
  - Driver: iwlwifi (Intel WiFi 6 AX200)
  - IRQ: 26 (ACPI Event)

---

## PCI Devices

### Major Components

**GPUs**:
- 0f:00.0 - NVIDIA GPU (Device 2c02) rev a1
- 10:00.0 - NVIDIA GeForce RTX 3080 (GA102) rev a1

**Storage Controllers**:
- 03:00.0 - NVMe: SanDisk WD Black SN750/SN720
- 0c:00.0 - SATA AHCI Controller (AMD FCH)
- 0d:00.0 - SATA AHCI Controller (AMD FCH)

**Network**:
- 09:00.0 - Ethernet: Intel I211 Gigabit
- 07:00.0 - WiFi: Intel AX200 (Wi-Fi 6)

**Audio**:
- 12:00.4 - HD Audio Controller (AMD Starship/Matisse)

**Chipset**:
- 00:00.0 - Host Bridge (AMD Starship/Matisse Root)
- Multiple PCIe Bridges (IRQs 27-30, 32)

---

## System Information

**Kernel**: Linux 6.8.12 #1 SMP PREEMPT_DYNAMIC Wed Nov 19 15:18:18 CST 2025
**Hostname**: worlock
**Architecture**: x86_64

**Loaded Kernel Modules** (selection):
- vboxdrv (VirtualBox driver)
- iwlwifi (Intel WiFi)
- iwlmvm (Intel WiFi MVM)
- mac80211 (WiFi stack)
- snd_hda_codec_realtek (Audio)
- bridge (Linux bridge)
- overlay (Docker overlay fs)
- sunrpc (NFS)
- ccm (Crypto)

---

## Processes (Top CPU/Memory)

### Top by Memory Usage

| PID | User | %MEM | RSS (MB) | Command |
|-----|------|------|----------|---------|
| 90499 | ollama | 4.6% | 5,856 | ollama runner |
| 7773 | 7474 | 0.7% | 901 | Neo4j (Java) |
| 21244 | jeb | 0.5% | 643 | Chrome (main) |
| 22225 | jeb | 0.4% | 595 | Chrome (renderer) |

### Top by CPU Usage

| PID | User | %CPU | Command |
|-----|------|------|---------|
| 90499 | ollama | 507% | ollama runner (12 cores active) |
| 44044 | jeb | 15.0% | agy (Hermes agent CLI) |
| 22225 | jeb | 11.2% | Chrome renderer |
| 56414 | jeb | 10.0% | Chrome renderer |

**Active Heavy Services**:
- Ollama (LLM serving): 4.6% RAM, ~500% CPU (12 cores)
- Neo4j (Graph DB): 0.7% RAM
- Open WebUI (Python/uvicorn): running on port 3000
- Chrome (multiple tabs/renderers)
- Hermes Agent CLI: currently running

---

## Thermal & Power (from Previous Scans)

**CPU Temps** (peaks):
- Core: 76.2°C
- NVMe: 44-51°C
- GPU: ~48°C

**Thermal Zones**: 4 active zones managed by kernel

**Power Supply**: None detected (desktop system)

---

## Boot & Firmware

**UEFI**: 64-bit
- NVRAM: 64 MB
- Boot Entries: 9 total (6 active, 3 disabled)
- Secure Boot: Active
- Active Boot: Boot0001 "worlock" → EFI\shimx64.efi

**Motherboard**: ASRock X570 Taichi (identified from previous scans)
- PCIe lanes available
- Multiple SATA/NVMe controllers
- Premium VRM for stability

---

## Virtualization & Containers

**VirtualBox**: Installed (vboxdrv module loaded)
- vboxnetadp: Bridged networking adapter
- vboxnetflt: Filtering driver

**Docker**: Active
- Multiple bridges configured (br-73ea469612fa, docker0, br-13c044b77bd3)
- veth networking active

---

## System Load & Resources (Current)

- **Load Average**: Not captured in this scan
- **CPU Cores Used**: 32 available, ollama using ~12 cores
- **Memory Utilization**: 43.3 / 128.5 GB (33.7%)
- **Disk I/O**: Active NVMe traffic (nvme0, nvme1, nvme2 all in use)

---

## Recommendations

1. **Thermal Management**:
   - Monitor CCD temperatures for thermal thrashing (see CPU_thermal_thrash.md)
   - Current temps reasonable (76°C peak)
   - Ensure adequate cooling for sustained loads

2. **Storage Optimization**:
   - 10.9TB RAID0 increases throughput but no redundancy
   - Critical data should be backed up to remaining disks
   - Consider RAID1/10 for high-availability workloads

3. **Memory**:
   - 128.5 GB abundant; no constraints visible
   - No swap needed (no high memory pressure observed)

4. **Network**:
   - Dual NICs (Ethernet + WiFi) provides good connectivity
   - PCI-MSIX IRQs well-distributed
   - Docker bridges allow multi-container networking

5. **Heavy Workloads**:
   - Ollama LLM is primary CPU consumer (500% = 12.5 cores)
   - Monitor for thermal throttling during sustained inference
   - Consider adjusting worker threads for thermal balance

---

## Document Status

This is a **living document**. Re-run diagnostic scans periodically to track:
- Thermal stability under load
- Storage usage trends
- Network performance
- BIOS setting impacts on boot/power

*Generated: 2026-06-12 16:48:31*
