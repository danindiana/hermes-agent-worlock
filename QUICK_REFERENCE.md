# WORLOCK QUICK REFERENCE

## System At A Glance
- CPU: Ryzen 9 5950X (32T)  
- RAM: 128.5 GB  
- GPU: RTX 5080 (16GB) + RTX 3080 (10GB)  
- Storage: 37.8 TB  
- Board: ASRock X570 Taichi  
- Kernel: 6.8.12 PREEMPT_DYNAMIC  

## Current Status
✓ Thermal: 76°C peak (healthy)  
✓ Memory: 33.7% in use  
✓ PSI Metrics: CPU 0.99%, I/O 0.04%, Mem 0%  
✓ Workload: Ollama LLM (12.5 cores, 12.3GB GPU)  

## Performance Tuning
- Boot: `mitigations=off` (Spectre disabled)
- NVMe: 16 write queues, 1023 queue depth  
- PCIe: ASPM off, power mgmt off  
- Freq: acpi-cpufreq, schedutil governor  
- Range: 2.2-3.4 GHz  

## Thermal Risks (CCD)
- CCD1/CCD2 throttle independently  
- Causes: PPT/TDC limits, thermal balancing, VRM throttling  
- Mitigation: Monitor temp delta, adjust BIOS PPT  

## Storage Layout
- 10.9 TB RAID0 (sdd+sdf) — no redundancy
- 4.8 TB NVMe (3x drives)  
- 1.9 TB SATA SSD (sda, sdb)  
- 19.2 TB HDD (sdc, sde, sdg)  

## Network
- Eth: Intel I211 (enp9s0, IRQ 67-71)  
- WiFi: Intel AX200 (wlp7s0, IRQ 26)  
- Status: Both active, Docker bridges configured  

## Living Documents Location
1. WORLOCK_EXPLORATION_INDEX.md — START HERE
2. SYSTEM_PROFILE_20260612_164831/ — Hardware details  
3. KERNEL_PERFORMANCE_20260612_164929/ — Boot/tuning  
4. CPU_thermal_thrash_20260612_164440/ — Thermal research  
5. IRQ_ANALYSIS_20260612_163630/ — Interrupt mapping  

## Critical Findings
⚠ RAID0 has no redundancy — back up critical data  
⚠ Security mitigations disabled — OK for trusted env only  
✓ Performance tuning optimal for ML/gaming workload  
✓ Thermal headroom substantial (76°C peak)  
✓ I/O not saturated (0.04% PSI)  

## Next Actions
1. Monitor CCD temp delta under heavy Ollama load  
2. Profile RAID0 performance  
3. Test BIOS PPT/TDC settings for thermal balance  
4. Assess Spectre mitigation re-enable impact  

---
Generated: 2026-06-12 16:50 UTC  
Model: Claude Haiku 4.5
