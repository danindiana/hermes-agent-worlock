# Worlock System Exploration Report - Index

**Generated**: 2026-06-12 16:50:14
**System**: worlock (Ryzen 9 5950X, RTX 3080/5080, 128GB RAM)
**Scope**: UEFI/Firmware, Storage, Thermal, IRQ, Kernel Performance, LLM Workloads

---

## Documents Created (Timestamped Folders)

### 1. UEFI & Firmware Analysis
**Folder**: `UEFI_DISK_ANALYSIS_20260612_161735/`
**Contents**: 
- UEFI configuration and boot entries
- Secure boot status
- EFI System Partitions (3x detected)
- TPM variables
- Platform language support
- NVRAM allocation

**Key Finding**: ASRock X570 Taichi motherboard with 9 boot entries (6 active), MOK-signed SHIMX64.EFI loader active

---

### 2. BIOS Hardware Details
**Folder**: `UEFI_BIOS_20260612_162755/`
**Contents**: 
- Motherboard vendor information
- BIOS version details
- Hardware platform specifics

**Key Finding**: ASRock X570 Taichi (late 2019 platform, release Oct/Nov 2019)

---

### 3. CPU Temperature Analysis
**File**: `CPU_TEMPERATURE_REPORT_20260612_162941.md`
**Contents**: 
- Per-core thermal zone readings
- Peak temperatures: 76.2°C CPU, 44-51°C NVMe
- GPU thermal: ~48°C
- Thermal zone topology

**Key Finding**: Temperatures within healthy range; good thermal margin

---

### 4. IRQ Assignment Analysis
**Folder**: `IRQ_ANALYSIS_20260612_163630/`
**File**: `IRQ_ASSIGNMENT_REPORT_20260612_163630.md`
**Contents**: 
- Complete IRQ to device mapping
- 99 PCI-MSIX handlers (primary scheme)
- Per-device IRQ assignments
- Network: enp9s0 on IRQs 67-71
- Storage: NVMe on IRQs 75-93
- IRQ balance status (disabled)

**Key Finding**: Modern PCI-MSIX scheme; no IRQ contention detected

---

### 5. CPU CCD Thermal Thrashing Research
**Folder**: `CPU_thermal_thrash_20260612_164440/`
**File**: `CPU_thermal_thrash.md`
**Contents**: 
- 7 root causes of CCD thermal thrashing
- BIOS settings affecting thermal behavior
- PPT/TDC/EDC power limit impact
- VRM thermal throttling mechanisms
- Individual CCD temperature sensors
- Troubleshooting guide
- Recommended BIOS settings

**Key Finding**: CCD1/CCD2 can throttle independently; PPT limits, undervolt, and thermal balancing algorithms are primary culprits

---

### 6. Comprehensive System Profile
**Folder**: `SYSTEM_PROFILE_20260612_164831/`
**File**: `SYSTEM_PROFILE.md`
**Contents**: 
- CPU/Memory/Storage/Network inventory
- PCI device layout
- Process top consumers (memory & CPU)
- Active services (Ollama, Neo4j, Chrome)
- Boot configuration details
- Virtualization setup (Docker, VirtualBox)
- System load metrics
- Recommendations

**Key Findings**:
- 128.5 GB RAM available (33.7% in use)
- 37.8 TB raw storage (10.9TB RAID0, 3x NVMe, 4x HDD)
- Ollama LLM consuming 500% CPU (12.5 cores)
- Dual GPUs: RTX 5080 (38W) + RTX 3080 (104W)

---

### 7. Kernel Performance & Tuning
**Folder**: `KERNEL_PERFORMANCE_20260612_164929/`
**File**: `KERNEL_PERFORMANCE.md`
**Contents**: 
- Boot kernel parameters (GRUB line analysis)
- CPU frequency scaling (acpi-cpufreq, schedutil governor)
- Process Stall Information (PSI) metrics
- GPU configuration (nvidia-smi output)
- Thermal tuning recommendations
- System pressure analysis
- Performance tuning maturity assessment

**Key Findings**:
- Kernel heavily tuned for performance/latency (mitigations=off)
- NVMe aggressive queuing: 16 write queues, 1023 queue depth
- PSI metrics: CPU 0.99%, I/O 0.04%, Memory 0% = Healthy
- GPU utilization: 5% (RTX 5080), 3% (RTX 3080)
- Risk: Security mitigations disabled (Spectre/Meltdown exploitable)

---

## System Architecture Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORLOCK SYSTEM OVERVIEW                      │
├─────────────────────────────────────────────────────────────────┤
│ CPU: Ryzen 9 5950X (32 threads, 2x CCD)                        │
│ RAM: 128.5 GB (NUMA node 0)                                    │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ STORAGE (37.8 TB)                                           │ │
│ ├─────────────────────────────────────────────────────────────┤ │
│ │ • RAID0 (sdd+sdf): 10.9 TB @ md0                           │ │
│ │ • NVMe SSDs: 4.8 TB (nvme0, nvme1, nvme2)                 │ │
│ │ • SATA SSDs: 1.9 TB (sda, sdb)                            │ │
│ │ • HDDs: 19.2 TB (sdc, sde, sdg)                           │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ GPUS (142W combined)                                        │ │
│ ├─────────────────────────────────────────────────────────────┤ │
│ │ • RTX 5080: 38W / 300W, 16.3 GB, 45°C                    │ │
│ │ • RTX 3080: 104W / 300W, 10.2 GB, 47°C                   │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ NETWORK                                                     │ │
│ ├─────────────────────────────────────────────────────────────┤ │
│ │ • Ethernet: Intel I211 (enp9s0, IRQs 67-71)              │ │
│ │ • WiFi: Intel AX200 (wlp7s0, IRQ 26)                     │ │
│ │ • Docker: 3 bridges, veth networking active               │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ Motherboard: ASRock X570 Taichi (Oct 2019)                    │
│ Bootloader: SHIMX64.EFI (Secure Boot active)                  │
│ Kernel: 6.8.12 PREEMPT_DYNAMIC                                │
│ Primary Workload: Ollama LLM (500% CPU, 12.3GB GPU)           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Key Metrics & Observations

### Performance Tuning Level: **AGGRESSIVE**
- Spectre/Meltdown mitigations: OFF
- PCIe power management: OFF
- NVMe power states: OFF
- IOMMU passthrough: ON (VM GPU passthrough capable)

### System Health: **EXCELLENT**
- CPU pressure: 0.99% (minimal)
- Memory pressure: 0% (abundant)
- I/O pressure: 0.04% (minimal)
- No thermal concerns (current temps)

### Thermal Risk Factors: **MONITORED**
- CCD can throttle independently (architecture-dependent)
- PPT limits affect both CCDs simultaneously
- Aggregate heat load: CPU (76°C) + GPUs (45-47°C) + storage (44-51°C) = balanced
- Recommendation: Monitor CCD1 vs CCD2 temp separation during sustained loads

### Workload Characteristics:
- **CPU**: Ollama LLM using 12.5 cores (500% load)
- **GPU**: Dual GPU inference (RTX 5080 @ 38W, RTX 3080 @ 104W)
- **Storage**: Active NVMe queuing, 42.8M I/O events
- **Network**: Dual NIC (Ethernet primary, WiFi secondary)

---

## Recommendations for Further Exploration

### 1. Thermal Stress Testing
```
Goal: Verify CCD thermal stability under sustained load
Steps:
  - Run Ollama with maximum batch size
  - Monitor CCD1 vs CCD2 temperature delta
  - Log any throttling events
  - Check BIOS Power Limit Override settings
```

### 2. Storage Performance Profiling
```
Goal: Validate RAID0 + NVMe optimization
Steps:
  - Baseline sequential read/write (fio)
  - Baseline random IOPS (fio)
  - Monitor IRQ distribution during I/O
  - Check NVMe queue saturation
```

### 3. Thermal CCD Balancing
```
Goal: Optimize BIOS settings to reduce CCD thermal variance
Steps:
  - Adjust PPT limits in BIOS (current: default)
  - Test with different thermal throttling policies
  - Monitor with HWInfo64 (if available on Linux)
  - Log results to document
```

### 4. Security Assessment
```
Goal: Evaluate risk of mitigations=off setting
Steps:
  - Audit threat model (local workstation? isolated network?)
  - Consider re-enabling Spectre/Meltdown mitigation if needed
  - Measure performance impact of re-enabling
  - Weigh security vs performance tradeoff
```

---

## File Organization

All diagnostic documents are organized with system-generated timestamps:
- YYYY-MM-DD format in filenames
- Each discovery creates a new dated folder
- Living documents can be updated in-place
- Multiple scans can be compared across dates

**Usage**: Cross-reference findings across folders to track system changes over time.

---

## Navigation Guide

| Category | Document | Key Info |
|----------|----------|----------|
| **Firmware** | UEFI_DISK_ANALYSIS | Boot entries, secure boot, NVRAM |
| **CPU Thermal** | CPU_thermal_thrash.md | CCD throttling causes, BIOS fixes |
| **IRQ/Hardware** | IRQ_ASSIGNMENT_REPORT | Device interrupt mapping, distribution |
| **System Specs** | SYSTEM_PROFILE.md | Complete hardware inventory, workloads |
| **Kernel Tuning** | KERNEL_PERFORMANCE.md | Boot params, PSI metrics, GPU config |

---

## Next Action: What to Explore?

Suggestions for continued investigation:
1. **Run thermal stability test** under Ollama max load
2. **Profile storage** performance (RAID0 vs individual disks)
3. **Analyze boot sequence** timing with/without mitigations
4. **Test BIOS settings** for thermal thrashing reduction
5. **Monitor PSI metrics** over time to detect patterns

---

*Exploration Report Created: 2026-06-12 16:50:14*
*System Uptime: 4h 28min*
*Model: Claude Haiku 4.5 (via GitHub Copilot)*
