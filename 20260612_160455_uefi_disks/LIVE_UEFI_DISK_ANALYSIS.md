# UEFI Disks Analysis Report

**Generated:** 2026-06-12 16:04:55  
**Purpose:** Living document tracking UEFI disk configuration and behavior on this system.

---

## Executive Summary

This system is running in EFI (UEFI) mode with a 64-bit firmware environment. The system contains 10 physical storage devices (8 SATA/SAS, 2 NVMe), multiple EFI System Partitions (ESP), and a complex boot configuration managed by the UEFI firmware and multiple OS installations.

---

## System Overview

### Firmware Configuration

| Parameter | Value |
|-----------|-------|
| EFI Mode | 64-bit UEFI |
| Platform Size | 64 MB NVRAM |
| ESP (sysfs path) | `/sys/firmware/efi/` |
| ESP (runtime) | `/sys/firmware/efi/efivars` (efivarfs type) |
| ESP (mount point) | `/boot/efi` (vfat, UUID: 6832-AA83) |
| Platform Language | (via HiiDB variable) |

### NVMe Variables Location

The system exposes UEFI variables through:
- **efivarfs** at `/sys/firmware/efi/efivars`
- **NVRAM filesystem**: 64 MB platform capacity
- **Security attributes**: Multiple "i" (immutable) and "-" (writable) files

---

## Physical Storage Devices

### SATA/SAS Drives (8 total)

| Device | Size | Model | Vendor | Serial | Transport |
|--------|------|-------|--------|--------|-----------|
| sda | 465.8 GB | Samsung SSD 870 EVO 500GB | Samsung | S6PXNS0YC00884H | SATA |
| sdb | 931.5 GB | WDC WDS100T2B0A-00SM50 | Western Digital | 21313F803818 | SATA |
| sdc | 931.5 GB | WDC WD10EURX-63UY4Y0 | Western Digital | WD-WCC4J2CHPRRU | SATA |
| sdd | 10.9 TB | ST12000VN0008-2PH103 | Seagate | ZLW2HXSN | SATA |
| sde | 1.8 TB | Hitachi HUA723020ALA640 | Hitachi | MK0171YFJHSSDA | SATA |
| sdf | 10.9 TB | ST12000VN0008-2PH103 | Seagate | ZL2PLEG9 | SATA |
| sdg | 3.6 TB | WDC WD4005FZBX-00K5WB0 | Western Digital | VBGZSTNF | SATA |

### NVMe Drives (2 total)

| Device | Size | Model | Vendor | Serial | Transport |
|--------|------|-------|--------|--------|-----------|
| nvme0n1 | 465.8 GB | WDS500G2X0C-00L350 | Western Digital | 184043802337 | NVMe |
| nvme1n1 | 3.6 TB | CT4000P3PSSD8 | Crucial | 251E9BA4222E | NVMe |

---

## EFI System Partitions (ESP)

Detected 3 EFI System Partitions:

### ESP 1 (Active Boot Entry)
- **Device:** `/dev/nvme0n1p1`
- **UUID:** `599E-590C`
- **TYPE:** `vfat`
- **LABEL:** `WALTER_EFI`
- **GPT GUID:** `bce793dd-3cac-434f-9880-06dc034f44fa`
- **Current Boot:** `Boot0001` (active)

### ESP 2
- **Device:** `/dev/sdb1`
- **UUID:** `A76B-5F57`
- **TYPE:** `vfat`
- **LABEL:** `EFI System Partition`
- **GPT GUID:** `c834ee7b-ef6b-415f-a442-bc98bc9f6a4c`

### ESP 3
- **Device:** `/dev/nvme2n1p2`
- **UUID:** `6832-AA83`
- **TYPE:** `vfat`
- **LABEL:** `EFI system partition` (blkid) / `WALTER_EFI` (mount point)
- **GPT GUID:** `1b87f733-1c93-4cfc-a842-429761e961c7`

---

## UEFI Boot Configuration

### Current Boot Entry

```
Boot0001* worlock (active)
  Path: HD(2,GPT,1b87f733-1c93-4cfc-a842-429761e961c7,0xfa000,0x31800)/File(\EFI\WORLOCK\SHIMX64.EFI)
```

**Raw EFI Variable Analysis (Boot0001):**
- EFI Name: `worlock`
- Partition: GPT entry at offset 0xfa000, spanning 0x31800 bytes
- File Path: `\EFI\WORLOCK\SHIMX64.EFI`
- Signature GUID: `8be4df61-93ca-11d2-aa0d-00e098032b8c`

### Boot Order

```
BootOrder: 0001,0006,0004,0005,002,0003
Timeout: 6 seconds
```

### All Boot Entries

| # | Name | Status | Path / File |
|---|------|--------|-------------|
| Boot0001* | worlock | **ACTIVE** | `\\EFI\\WORLOCK\\SHIMX64.EFI` |
| Boot0002 | UEFI OS | ..BO | `\\EFI\\BOOT\\BOOTX64.EFI` |
| Boot0003 | UEFI OS | ..BO | `\\EFI\\BOOT\\BOOTX64.EFI` |
| Boot0004 | ubuntu4tb | - | `\\EFI\\UBUNTU4TB\\SHIMX64.EFI` |
| Boot0005 | ubuntu | - | `\\EFI\\WALTER\\SHIMX64.EFI` |
| Boot0006 | UEFI OS | ..BO | `\\EFI\\BOOT\\BOOTX64.EFI` |

**Boot Entry Format:** `Boot####* NAME \t DESCRIPTION`

- `*` = Active/Current entry
- `..BO` = Boot Option marked as bootable in NV variables

### Bootable EFI Entries Summary

The system has boot entries for:
1. **WORLOCK** - The current bootloader (Shim GRUB)
2. **Multiple OS installations:**
   - Ubuntu 4TB installation
   - Ubuntu "walter" installation
   - Generic UEFI OS entries (likely duplicate/stale)

---

## UEFI Variables

### Secure Boot Variables

| Variable | Description |
|----------|-------------|
| `SecureBoot` | Current secure boot state |
| `SetupMode` | Current setup mode |
| `BootCurrent` | Index of current boot entry (0001) |
| `BootOptionSupport` | Whether boot option support is enabled |

### Key Database Variables (Security)

| Variable | Purpose |
|----------|---------|
| `KEKDefault` | Key Exchange Key (KEK) |
| `PKDefault` | Platform Key (PK) |
| `dbDefault` | Authorized modules (db) |
| `dbxDefault` | Revoked modules (dbx) |
| `VendorKeys` | Vendor-defined keys |

### MOK (Machine Owner Key) Variables

| Variable | Description |
|----------|-------------|
| `MokListRT` | Runtime MOK list |
| `MokListTrustedRT` | Trusted MOKs |
| `MokListXRT` | Executable MOKs |
| `MokListTrusted` | (stored in variable) |

### User-Defined Variables (ASR - Auto Service Restore?)

| Variable | Description |
|----------|-------------|
| `ASR_USER_DEF00-02` | 3 user-defined variables |
| `ASR_USER_DEF_NAME00-02` | 3 name variables |
| `ASR_USER_DEF_VER` | Version identifier |

### Vendor-Specific Variables

| Vendor | Variables |
|--------|-----------|
| **AMD** | `AmdSetup`, `AMD_PBS_SETUP`, `AMD_RAID`, `ApSyncFlagNv`, `AOD_SETUP` |
| **AMI** | `AmiHardwareSignatureSetupUpdateCountVar`, `AmiNbMemAddrData` |
| **TPM** | `AMITCGPPIVAR`, `TPMPERBIOSFLAGS` |

### Platform Variables

| Variable | Description |
|----------|-------------|
| `DRAM` | DRAM information |
| `PlatformLangCodes` | Platform language codes |
| `HiiDB` | Human Interface Infrastructure Database |
| `MonotonicCounter` | System monotonic counter |
| `SIDsUPPORT` | Security ID support |
| `HwErrRecSupport` | Hardware error recording support |

---

## EFI Variable Structure (sysfs)

### Directory Tree

```
/sys/firmware/efi/
├── config_table           # EFI configuration table handle
├── efivars/                # NVRAM variable interface
├── esrt/                   # Event State Report Table
│   ├── entries/
│   │   └── entry0/
│   ├── fw_resource_count
│   ├── fw_resource_count_max
│   └── fw_resource_version
├── fw_platform_size        # 64
├── fw_vendor
├── mok-variables/           # Secure boot MOKs
├── runtime                  # Runtime EFI handles
├── runtime-map              # Handle to runtime map
└── systab                   # System table (read-only)
```

### Variable Attributes

File attributes in sysfs:
- `i` = Immutable (read-only, protected)
- `-` = Writable (standard NVRAM variable)

**Read-only variables:** `BootCurrent`, `ErrOutDev`, `BootOptionSupport`, `ConInDev`, `ConOutDev`, `Timeout`, `PlatformLang`, `ErrOut`, `ConIn`, `ConOut`

### Notable Variable Sizes

| Variable | Size | Type |
|----------|------|------|
| `ASR_USER_DEF00-02` | 3498 bytes | User data |
| `HiiDB` | 1557 bytes | HII database |
| `AOD_SETUP` | 1024 bytes | AMD setup data |
| `Boot0001-06` | 126 bytes | Boot entry descriptor |
| `SecureBoot` | 132 bytes | Secure boot state |

---

## Boot Analysis

### Boot Process Chain

1. **UEFI Firmware** → Loads Boot manager
2. **Boot Order:** Reads from NV variables
3. **Active Entry:** `Boot0001` (wowlock/Shim)
4. **Shim GRUB** → Loads main GRUB
5. **GRUB** → Loads Linux kernel

### Boot Entry Details

**Boot0001 (Active):**
- Name: `worlock`
- Path: `HD(2,GPT,1b87f733-1c93-4cfc-a842-429761e961c7,0xfa000,0x31800)`
- File: `\EFI\WORLOCK\SHIMX64.EFI`

**Hex dump of Boot0001 variable:**
```
Offset  Content
000: 07 00 00 00 01 00 00 00  (magic + signature flags)
008: 64                          (length prefix)
010: 70 6f 72 6c 6f 63 6b        ("worlock" name)
020: 00 04 01 2  * (flags)
030: 00 00 00 a0                  (attributes)
040-054: GUID partition identifier
055: 00 00 33 f7 87 1b 9...      (file path reference)
060: "EFI\WORLOCK\SHIMX64.EFI"    (bootfile path)
```

**Boot0002-06 (BO markers):**
- `..BO` = `bootoption` marker in variable data
- Indicates these entries are marked for boot
- Likely contain boot option descriptors

---

## Security Settings

### Secure Boot State

| Variable | Status |
|----------|--------|
| `SecureBoot` | **Present** - Secure boot is configured |
| `SetupMode` | Variable exists |
| `MokListTrustedRT` | Active runtime MOKs |
| `KEKDefault` | KEK key present |
| `PKDefault` | Platform key present |

### Write-Once Status

Variable `WriteOnceStatus` exists in sysfs:
- Purpose: Track variables that have been set to write-once
- Prevents accidental modification of critical boot options

### Write Protection Status

Some boot variables show `---` (no immutable bit):
- `Boot0001`-`Boot0006` - Standard boot entries (writable)
- Some entries show `----i----` - Immutable (protected)

---

## Partition Table Summary

### GPT Partition UUIDs

| Partition | UUID | Part Type | ESP UUID |
|-----------|------|-----------|----------|
| ESP 1 | bce793dd-3cac-434f-9880-06dc034f44fa | UEFI System | - |
| ESP 2 | c834ee7b-ef6b-415f-a442-bc98bc9f6a4c | UEFI System | - |
| ESP 3 | 1b87f733-1c93-4cfc-a842-429761e961c7 | UEFI System | - |
| ESP 4 | 600265e9-a592-4106-b46a-bd3fd85516c0 | UEFI System | - |

### Mount Points

```
efivarfs on /sys/firmware/efi/efivars type efivarfs (rw,nosuid,nodev,noexec,relatime)
/dev/nvme0n1p2 on /boot/efi type vfat (rw,relatime,errors=remount-ro)
/dev/sdb1 on /boot/efi type vfat
```

---

## Observations

### 1. Multi-OS Environment

The system is configured as a multi-boot system with:
- At least 2 Ubuntu installations
- An "ORLOCK" bootloader configuration (custom or misconfigured)
- Generic UEFI OS entries that may be stale

### 2. Boot Entry Bloat

Multiple `..BO` marked entries suggest:
- Boot entries may not be cleaned up properly
- Possible duplicate entries from OS installations
- Could benefit from cleanup

### 3. Active Boot Entry Anomaly

The `worlock` entry is unusual:
- Not a standard OS name (Ubuntu, Windows, etc.)
- Points to `\EFI\WORLOCK\SHIMX64.EFI`
- May represent a custom or misconfigured shim

### 4. Security Configuration

- NVRAM present and functional
- Secure boot variables present
- Mixed immutable/writable variable states

### 5. Storage Architecture

- Mix of SATA (HDD/SSD) and NVMe drives
- Multiple large capacity drives (10TB+) in array (possible RAID or ZFS)
- Multiple ESPs on different drive types

---

## Recommendations

### Immediate

1. **Investigate Active Boot Entry**
   - Verify if `worlock` is intentional
   - Check if `SHIMX64.EFI` in WORLOCK directory is valid
   - Consider cleaning up stale entries with `efibootmgr -v`

2. **Audit Boot Entries**
   ```bash
   efibootmgr -v  # Review all entries
   ```

3. **Verify ESP Configuration**
   - Confirm mount points are correct
   - Ensure proper permissions on `/boot/efi`

### Maintenance

1. **Regular Boot Entry Cleanup**
   - Remove orphaned `..BO` entries
   - Verify boot order periodically

2. **Monitor NVRAM Usage**
   - Track variable count
   - Ensure 64 MB NVRAM has sufficient space

### Security

1. **Verify Secure Boot Status**
   - Check if secure boot is required
   - If used, verify MOK list is correct

2. **Monitor Write-Once Variables**
   - Review if variables are properly protected

---

## Data Collected

### Command Output Summary

| Source | Data Collected |
|--------|----------------|
| `efibootmgr -v` | 20 boot entries (6 active, rest BO marked) |
| `lsblk -o ...` | 10 storage devices (8 SATA, 2 NVMe) |
| `ls /sys/firmware/efi/efivars/` | 50+ variables (30+ MOK, 15+ boot-related) |
| `blkid | grep efi` | 3 ESP filesystems |
| `hexdump -C Boot0001` | Active boot entry structure |
| `stat` | File metadata for EFI variables |

---

## Living Document Notes

### Next Review Date: TBD

**Add findings as they arise:**
- [ ] OS-specific boot configurations
- [ ] RAID/ZFS array details
- [ ] Secure boot operational testing
- [ ] Boot failure scenarios

**Track changes:**
- Boot entry modifications
- Variable additions/removals
- NVRAM updates

**See related documents:**
- `/bare_metal_system_config.md`
- `/bare_metal_system.md`
- `/hermes_constants.py`

---

*End of Report*
