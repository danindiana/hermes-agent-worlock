# Kernel Tuning & Performance Configuration

**Date**: 2026-06-12 16:49:29
**Kernel Version**: 6.8.12 #1 SMP PREEMPT_DYNAMIC
**System**: worlock (Ryzen 9 5950X + RTX 3080 + RTX 5080)

---

## Kernel Boot Parameters

**Current Boot Command Line**:
```
BOOT_IMAGE=/boot/vmlinuz-6.8.12
root=UUID=2bd8e49f-7ea3-4755-8999-7b78f4223812
ro quiet splash

PERFORMANCE TUNING:
- mitigations=off                          # Disable Spectre/Meltdown mitigations (RISKY)
- amd_iommu=on                            # Enable AMD IOMMU for IO virtualization
- iommu=pt                                # Passthrough mode (bare metal)
- pcie_aspm=off                           # Disable PCIe power management
- pcie_port_pm=off                        # Disable PCIe port PM
- nvme_core.default_ps_max_latency_us=0   # Disable NVMe power states (max latency)
- nvme.write_queues=16                    # Multi-queue write optimization
- nvme.io_queue_depth=1023                # Maximum queue depth

OTHER:
- apparmor=0                              # AppArmor security disabled
- nvidia-drm.modeset=1                    # NVIDIA modeset enabled for wayland
- transparent_hugepage=never              # THP disabled
- pci=realloc=on,nocrs                    # PCI resource allocation
- crashkernel=512M-:192M                  # Kdump crash kernel
- vt.handoff=7                            # VT handoff to kernel
```

**Analysis**:
- Boot line is **heavily tuned for performance** and **gaming/ML workloads**
- Spectre/Meltdown mitigations are OFF (significant security/performance tradeoff)
- PCIe power management disabled (devices stay at full power)
- NVMe aggressive queuing (good for high-throughput workloads)
- IOMMU + passthrough = VM passthrough support for GPUs

---

## CPU Frequency Scaling

**Scaling Driver**: acpi-cpufreq
**Current Frequency (CPU 0-3)**:
- CPU0: 3.4 GHz current, 3.4-2.2 GHz range
- CPU1: 3.4 GHz current, 3.4-2.2 GHz range
- CPU2: 3.4 GHz current, 3.4-2.2 GHz range
- CPU3: 3.4 GHz current, 3.4-2.2 GHz range

**Available Governors**:
- conservative (clock based on load + edge detect)
- ondemand (dynamic based on CPU load) 
- userspace (manual control)
- powersave (minimum frequency)
- performance (maximum frequency)
- schedutil (scheduler-based, modern default)

**Current Governor** (all CPUs): schedutil
- Allows scheduler to drive frequency decisions
- Good balance between performance and power
- Responds to task priority and load

---

## System Pressure (PSI - Process Stall Information)

### CPU Pressure

```
some avg10=0.99 avg60=0.75 avg300=0.39 total=71156371
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

- **Some**: 0.99% (last 10s) = Some CPU cores are waiting
- **Full**: 0% = No core stalls (good - no CPU overload)
- **Trend**: Decreasing (0.99 → 0.75 → 0.39) = Load decreasing

### Memory Pressure

```
some avg10=0.00 avg60=0.00 avg300=0.00 total=4593
full avg10=0.00 avg60=0.00 avg300=0.00 total=4484
```

- **Some**: 0% = No memory pressure
- **Full**: 0% = No memory stalls
- **Total events**: Only 4,593 over uptime (negligible)
- **Status**: Memory abundant, no swapping

### I/O Pressure

```
some avg10=0.00 avg60=0.04 avg300=0.45 total=42804374
full avg10=0.00 avg60=0.04 avg300=0.45 total=41391691
```

- **Some**: 0% (10s), 0.04% (60s), 0.45% (300s)
- **Full**: 0% (10s), 0.04% (60s), 0.45% (300s)
- **Total**: 42.8M I/O events (normal for workstation)
- **Status**: I/O contention minimal, minimal stalling

**Interpretation**: System is healthy - CPU slightly busy, IO/memory fine.

---

## CPU Frequency Details

### Per-CPU Frequencies (Scaling Info)

All CPUs report similar scaling info:
- Min: 2.2 GHz (Pstate 3?)
- Max: 3.4 GHz (Pstate 0?)
- Current: 3.4 GHz (running at max due to CPU load)

**Boost/Turbo**: Present but depends on thermal/power limits

---

## GPU Configuration

### NVIDIA GPUs

**GPU 0: RTX 5080**
- Bus: 0000:0F:00.0
- Status: Persistence enabled
- Power: 38W / 300W cap
- Memory: 9,451 / 16,303 MiB (58% used)
- Temp: 45°C (P1 performance state)
- Utilization: 5% GPU, compute enabled
- Processes: Xorg (4 MiB), Ollama (9.4 GiB)

**GPU 1: RTX 3080**
- Bus: 0000:10:00.0
- Status: Persistence enabled
- Power: 104W / 300W cap
- Memory: 5,108 / 10,240 MiB (50% used)
- Temp: 47°C (P2 performance state)
- Utilization: 3% GPU, compute enabled
- Processes: Xorg (300 MiB), Chrome/GPU (101 MiB), Ollama (4.6 GiB)

**Load Distribution**: Ollama is primary consumer
- RTX 5080: 7.9 GiB inference model
- RTX 3080: 4.4 GiB inference model
- Total: ~12.3 GiB model memory across GPUs

---

## Display System

**X11 Configuration**: Multiple backup files indicate config evolution
- xorg.conf.bak (current)
- xorg.conf.backupv2
- xorg.conf.dual-gpu-broken
- xorg.conf.bak-2025-10-18
- xorg.conf.broken-xinerama

**Display Manager**: Installed (likely LightDM or similar)

**GPU Rendering**: Both GPUs active in rendering
- GPU 0 (RTX 5080): Idle most of the time (5% util)
- GPU 1 (RTX 3080): Light rendering load (3% util)

---

## Advanced Kernel Features

### Process Stall Information (PSI)
- ✓ Enabled - Can track CPU/IO/memory contention
- Shows negligible stalling (system not overloaded)

### Scheduler Features
- **PREEMPT_DYNAMIC**: Kernel supports dynamic preemption
- Can switch between low-latency and throughput modes at runtime

### Memory Management
- **THP (Transparent HugePages)**: Disabled (via boot param)
  - Reduces page table overhead
  - Better for latency-sensitive workloads
- **Swap**: 0 kB (not needed with 128 GB RAM)

### I/O Optimization
- **NVMe Aggressive Settings**:
  - write_queues=16: Multi-queue for parallelism
  - io_queue_depth=1023: Deep queue for burst handling
  - power_saving disabled (latency priority)

---

## Performance Impact Analysis

### Boot Parameters Impact on CCD Thermal Thrashing

| Parameter | Effect | Impact on Thermal |
|-----------|--------|------------------|
| mitigations=off | Disables CPU stalls for security checks | ↓ Lower latency, less CPU stalling |
| pcie_aspm=off | PCIe stays at full power | ↑ Slightly more heat, more device power |
| nvme power states off | NVMe always at full speed | ↑ More continuous load on CPUs |
| Aggressive NVMe queues | More I/O parallelism | Balanced (better throughput, more CPU work) |

**Overall**: Configuration favors **latency and throughput** over **power efficiency**.
Expected result: Higher sustained heat generation, but less thermal jitter.

---

## Recommendations for Thermal Stability

### 1. Monitor CCD Temperature Separation

Current setup with NVMe aggressive tuning + mitigations=off means:
- Less CPU stalling → higher sustained clock
- PCIe devices active → more system heat
- Result: Potentially higher CCD temps, but more predictable

**Action**: Monitor CCD1 vs CCD2 temps during:
- NVMe reads/writes
- GPU inference (Ollama)
- Combined workloads

### 2. Consider Conservative Thermal Tuning

If CCD thermal thrashing observed:
```bash
# Reduce NVMe queue depth (trades latency for stability)
echo "128" | sudo tee /sys/module/nvme/parameters/io_queue_depth

# Enable lightweight turbo limit
echo "15" | sudo tee /sys/devices/system/cpu/cpufreq/boost
```

### 3. GPU Temperature Monitoring

Both GPUs running cool (45-47°C):
- RTX 5080: 38W (idle-ish)
- RTX 3080: 104W (moderate load)
- Combined: 142W (well below 600W supply headroom)

**Status**: Thermal headroom abundant.

### 4. I/O Pressure

I/O stalling minimal (0.04% avg60), despite aggressive NVMe settings.
- NVMe queues not saturated
- Storage not bottleneck
- Current settings appropriate

---

## System Tuning Maturity

This system appears to be **aggressively tuned** for:
1. **Gaming** (GPU persistence, dual GPU setup)
2. **ML/Inference** (NVMe aggressive, Ollama model loading)
3. **Low-latency** (mitigations disabled, ASPM off)
4. **Virtualization** (IOMMU, passthrough setup)

**Risk Level**: Medium
- Security mitigations disabled (Spectre/Meltdown exploitable)
- Good for trusted environments / local workstations
- NOT recommended for internet-facing servers

---

## Performance Metrics Summary

| Metric | Value | Status |
|--------|-------|--------|
| CPU Pressure | 0.99% | Good (slight load) |
| Memory Pressure | 0% | Excellent (abundant) |
| I/O Pressure | 0.04% | Excellent (minimal) |
| GPU Power | 142W / 600W | Good (lots of headroom) |
| GPU Memory | 14.5 / 26.5 GB | Good (55% used) |
| System Load | Moderate | Ollama is main consumer |
| Thermal | Healthy | 45-47°C GPUs, 76°C peak CPU |

---

## Next Steps

1. **Monitor thermal behavior** during intensive Ollama inference runs
2. **Test CCD temperature separation** with loaded workloads
3. **Consider BIOS tweaks** if CCD throttling observed:
   - Adjust power limits (PPT/TDC)
   - Tweak fan curves
   - Monitor VRM temperatures
4. **Profile performance** with and without aggressive NVMe tuning

*Document generated: 2026-06-12 16:49:29*
