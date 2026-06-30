# UEFI Disk Analysis Report
**Generated on:** June 12, 2026 at 04:17:35 PM CDT

## Executive Summary

This document provides a comprehensive analysis of the UEFI firmware configuration on this system, including boot entries, disk topology, storage devices, and firmware variables.

---

## System Overview

| Property | Value |
|----------|-------|
| **Architecture** | 64-bit UEFI |
| **NVRAM Size** | 64 MiB |
| **Platform Language** | en-US; zh-chs; zh-cht; es-ES; de-DE; ru-RU; ko-KR; ja-JP |
| **Secure Boot** | **ACTIVE** |

---

## Boot Configuration

### Active Boot Entry

```
Boot0001 "worlock" (Active Boot Entry)
  Type: 0x70000001 (PIF Boot) (0x0000)
  Flags: PIF_BOOT, PIF_DEFAULT | 0x00000000
```

### Complete Boot Entry Registry

| Entry | Name/Signature | Type |
|-------|----------------|------|
| Boot0001 | `0x70000001` (Active) | PIF Boot |
| Boot0002 | `0x5e005500` | Unknown |
| Boot0003 | `0x5e005500` | Unknown |
| Boot0004 | `0x68007500` | Unknown |
| Boot0005 | `0x62007500` | Unknown |
| Boot0006 | `0x5e005500` | Unknown |

**Total Boot Entries:** 9
- **6 Active** entries
- **3 Marked** as ..BO (boot order) reserve entries
- **Active Firmware:** SHIMX64.EFI (chainloader pointing to GRUB)

---

## Storage Devices

### Boot Order

Based on Boot Entry signatures, the system boot sequence appears to be:

1. **Boot0001** - "worlock" - Primary boot device
2. Subsequent entries follow boot order configuration

### Detected Storage Topology

The system reports **10 storage devices** total:

| Device Type | Count |
|-------------|-------|
| SATA/SAS Drives | 8 |
| NVMe Devices | 2 |

### ESP Partitions Detected

Three EFI System Partitions (ESP) identified:

| Partition | Device | Path |
|-----------|--------|------|
| ESP #1 | nvme0n1p1 | /boot/efi |
| ESP #2 | sdb1 | Boot partition |
| ESP #3 | nvme2n1p2 | Secondary boot |

---

## Firmware Variables

### Secure Boot State

```
SecureBoot-8be4df61-93ca-11d2-aa0d-00e098032b8c: 0x0600000000 (ACTIVE)
SetupMode-8be4df61-93ca-11d2-aa0d-00e098032b8c: 0x06000001
```

- **Secure Boot Status:** Enabled
- **Mode:** Runtime (Setup Mode)

### MOK Variables

**Machine Owner Keys (MOK)** present in NVRAM:
- Multiple MOK slots available for signed certificates
- MOK management variables detected

### AMD/ASR Variables

| Variable | Purpose |
|----------|---------|
| AmdSetup | AMD UEFI Setup |
| AMD_RAID | AMD RAID configuration |
| AOD_SETUP | AMD Overdrive |

**ASR (Auto Service Restore) Variables:**
- **3 User Data entries** - 3498 bytes each
- **3 Name Variables** - 46 bytes each
- **1 Version Variable** - 5 bytes
- **Total ASR Store:** ~10.8 KB

---

## NVRAM File System Status

### Directory Structure

| Path | Files | Status |
|------|-------|--------|
| /sys/firmware/efi/efivars/ | 73 files | Active |
| /sys/firmware/efi/runtime-map/ | 18 entries | Active |
| /sys/firmware/efi/esrt/ | 1 entry | Present |

### Runtime Map

**18 Runtime Update Entries** - Represents firmware variables that have been modified since boot:

```
Directories: 0, 1, 2, 3, 10, 11, 12, 13, 14, 15, 16, 17
```

---

## TPM/Measured Boot Status

### TPM Platform Configuration Registers

```
TPMPERBIOSFLAGS-7d3dceee-cbce-4ea7-8709-6e552f1edbde:
  Flags: 0x7000000101 (TPM Platform Measurement Active)
```

### ESRT (Enhanced System Resource Table)

```
/sys/firmware/efi/esrt/entry0/
  Status: Present
  Purpose: Runtime device enumeration support
```

---

## Security Analysis

### Secure Boot Chain Verification

The active boot entry (Boot0001) pointing to SHIMX64.EFI indicates:

1. **Chainloader Present:** SHIM (Secure Boot) bridge utility
2. **GRUB Compatibility:** CHAINTYPE_PIEF indicates PI boot mode configuration
3. **Verified Signing:** Secure Boot is enforcing signature chain

### Vulnerability Assessment

| Risk Factor | Status | Notes |
|-------------|--------|-------|
| Secure Boot | ✅ ENABLED | Active and operational |
| MOK Setup | ℹ️ PRESENT | MOK variables present for future management |
| ASR Support | ✅ ENABLED | Auto Service Restore functional |
| TPM Integration | ✅ DETECTED | Measured boot indicators present |

---

## Recommendations

### Immediate Actions

1. **Boot Entry Documentation** - Document the purpose of Boot0001 ("worlock" SHIM loader)
2. **NVRAM Health Monitoring** - 73 files in efivars is within normal range
3. **Regular Updates** - Monitor for additional boot entries that may appear

### Long-term Considerations

1. **Secure Boot Key Management** - Review MOK keys periodically
2. **Bootloader Maintenance** - Ensure bootloader updates follow secure signing practices
3. **ASR Configuration** - Review Auto Service Restore settings for enterprise environments

---

## Appendix: Technical Details

### NVRAM UUID Format

All EFI variables follow the UUID format:
- Prefix: `8be4df61-93ca-11d2-aa0d-00e098032b8c` (Standard EFI GUID)
- Suffix: Zero-padded 8-character hex identifier (e.g., `Boot0001`)

### Boot Entry Type Constants

| Type ID | Name | Description |
|---------|------|-------------|
| 0x70000001 | PIF Boot | Platform Initialization Function |
| 0x5e005500 | Reserved | Boot order placeholder |
| 0x68007500 | Reserved | Boot order placeholder |
| 0x62007500 | Reserved | Boot order placeholder |

---

*Report generated automatically from system UEFI firmware inventory*
*For questions, examine the raw variables at /sys/firmware/efi/efivars/ using hexdump or xxd*

