# Ryzen CCD Thermal Thrashing: BIOS Settings Analysis

## System Information
- **CPU**: AMD Ryzen 9 5950X (32 cores)
- **Architecture**: Zen 3 (CCD-based design)
- **Date**: 2026-06-12 16:44:40

---

## Executive Summary

CCD (Core Complex Die) thermal thrashing occurs when individual CCDs on Ryzen processors hit their temperature limits and throttle independently, causing performance degradation and uneven load distribution. This document compiles findings on BIOS settings that contribute to this phenomenon.

---

## Root Causes of CCD Thermal Thrashing

### 1. Individual CCD Temperature Sensors
Each CCD has its own temperature sensor that triggers independent throttling when thresholds are reached. This means:
- CCD1 can throttle independently of CCD2
- Thermal balancing algorithms may become confused by uneven temperatures
- Workload imbalances can cause one CCD to overheat while the other remains cool

### 2. PPT/TDC/EDC Power Limits (BIOS Settings)

**Power Phase Transient Current (TDC) Limit:**
Exceeding TDC limits causes rapid, aggressive throttling as the motherboard's VRM cannot supply required current. This is particularly problematic in multi-CPU configurations.

**Total Power Budget (PPT) Limit:**
When PPT limits are set too aggressively in BIOS, both CCDs are forced to reduce frequency simultaneously, even if one CCD has thermal headroom.

**Current Design Power (EDC) Limit:**
Related to TDC, sets the peak current per power phase.

---

### 3. Thermal Throttling Thresholds in BIOS

BIOS settings that directly affect thermal behavior:

| Setting | Impact on CCD Thermal Behavior |
|---------|--------------------------------|
| **Hardware Throttling** | When enabled, CPU will throttle aggressively when thermal limits are reached |
| **Fan Curve Settings** | Aggressive fan curves can help reduce thermal headroom loss during transients |
| **Power Limit Profiles** | Custom PPT/TDC/EDC profiles can be more or less restrictive than defaults |
| **Turbo Boost Settings** | Aggressive turbo settings increase peak power demands |
| **Core Voltage Settings** | Higher cores cause increased heat generation |

---

### 4. BIOS Power Curve Settings

Modern motherboards allow customization of voltage-frequency curves (V-F tables). Issues include:

- **Over-boosting**: Pushing cores beyond their intended voltage curves
- **Undervolting**: Can cause instability requiring compensation elsewhere in the system
- **Aggressive power curves**: Higher performance at the cost of thermal headroom

---

### 5. Thermal Balancing Algorithms

Motherboard firmware implements power distribution algorithms that can:

- Distribute load unevenly across CCDs
- Prioritize one CCD over another based on thermal conditions
- Fail to account for individual CCD thermal limits in multi-CCD designs

---

### 6. VRM Thermal Throttling

Many Ryzen 9000X3D and Ryzen 5000 series motherboards implement VRM thermal throttling:

- When VRMs heat up, they reduce power delivery to protect hardware
- This can cause CPU throttling even when the CPU itself has thermal headroom
- Often not visible in standard monitoring tools

---

### 7. Motherboard Firmware Power Management

Some motherboards have additional power management features:

| Setting | Description | CCD Impact |
|---------|-------------|------------|
| **CPU Core Load Balancing** | Distributes workloads across cores | Can cause uneven thermal distribution |
| **Package Temperature Monitoring** | Some use package temp vs. CCD temp | May not show individual CCD temps |
| **ASRK/UEFI Power Policies** | Platform-specific power policies | Affects overall power envelope |

---

## Recommended BIOS Settings

### For Preventing CCD Thermal Thrashing

1. **Power Limits**
   - Set PPT limits slightly below maximum rated values (e.g., 167W for 5950X)
   - Monitor temperature impact before pushing limits
   - Enable "Advanced Power Control" if available

2. **Voltage Settings**
   - Use conservative core voltage settings
   - Avoid extreme undervolting that may cause instability
   - Consider all-core undervolt over individual core settings

3. **Fan and Cooling**
   - Ensure adequate cooling headroom (20-25°C below thermal limits)
   - Use aggressive fan curves for high-load scenarios
   - Monitor intake and exhaust temperatures

4. **Monitoring and Diagnostics**
   - Use HWInfo64 to monitor individual CCD temperatures
   - Check PPT/TDC/EDC limits in BIOS
   - Monitor package vs. CCD temperature differences

---

## Diagnostic Commands

### Check Thermal Zones
```bash
ls /sys/class/thermal/
cat /sys/class/thermal/thermal_zone*/temp
```

### Monitor CCD Temperature (if supported by motherboard driver)
```bash
sensors | grep -i amd
k10temp -v  # if installed
```

### PPT/TDC/EDC Monitoring
```bash
# Check power limits
cat /sys/class/powercap/intel-rapl/intel-rapl:*  # x86 specific
# Or use third party tools:
hwinfo | grep -i power
```

---

## Troubleshooting Steps

1. **Verify CCD Temperature Separation**
   - Use HWInfo64 to check if CCD1 and CCD2 temperatures differ significantly
   - If difference > 10°C, thermal thrashing is likely occurring

2. **Check Load Distribution**
   - Use `top` or `htop` to see if one CCD is under heavier load
   - Uneven loads can cause thermal imbalance

3. **BIOS Update Check**
   - Update to latest BIOS version (often includes power management improvements)
   - Check motherboard vendor forums for known issues

4. **Power Supply Check**
   - Ensure adequate wattage (at least 850W for 5950X)
   - Check 12V rail stability under load

---

## Conclusion

CCD thermal thrashing is primarily caused by:
1. Individual CCD temperature sensor thresholds
2. BIOS power limit settings (PPT/TDC/EDC)
3. Thermal throttling threshold configurations
4. VRM thermal throttling
5. Uneven load distribution from power management algorithms

**Key recommendations:**
- Keep PPT limits moderate (167-180W for 5950X)
- Monitor CCD temperatures with HWInfo64
- Use conservative voltage settings
- Update motherboard BIOS regularly
- Ensure adequate cooling headroom

---

## References
- AMD Ryzen 5000/5000X3D/9000X3D Technical Documentation
- Motherboard Vendor BIOS Release Notes
- HWInfo64 Monitoring Guidelines

*Document created: 2026-06-12 16:44:40*
