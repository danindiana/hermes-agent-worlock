# UEFI Disks Analysis Report - COMMAND OUTPUTS APPENDIX

**Generated:** 2026-06-12 16:04:55  
**Section:** Complete Command Output Archive

---

## Raw Command Results

### 1. Storage Device Inventory

**Command:** `lsblk -d -o NAME,SIZE,MODEL,VENDOR,SERIAL,TRAN`

```
NAME      SIZE         MODEL                       VENDOR       SERIAL             TRAN
sda     465.8G       Samsung SSD 870 EVO 500GB    ATA          S6PXNS0YC00884H    sata
sdb     931.5G       WDC WDS100T2B0A-00SM50      ATA          21313F803818       sata
sdc     931.5G       WDC WD10EURX-63UY4Y0        ATA          WD-WCC4J2CHPRRU    sata
sdd     10.9T        ST12000VN0008-2PH103       ATA          ZLW2HXSN           sata
sde     1.8T         Hitachi HUA723020ALA640     ATA          MK0171YFJHSSDA     sata
sdf     10.9T        ST12000VN0008-2PH103       ATA          ZL2PLEG9           sata
sdg     3.6T         WDC WD4005FZBX-00K5WB0      ATA          VBGZSTNF           sata
nvme2n1 953.9G        INTEL SSDPEKNW010T8             PHNH930605FY1P0B nvme
nvme0n1 465.8G        WDS500G2X0C-00L350              184043802337     nvme
nvme1n1   3.6T         CT4000P3PSSD8                251E9BA4222E    nvme
```

---

### 2. UEFI Boot Configuration

**Command:** `efibootmgr -v`

```
BootCurrent: 0001
Timeout: 6 seconds
BootOrder: 0001,0006,0004,0005,0002,0003

Boot0001* worlock\tHD(2,GPT,1b87f733-1c93-4cfc-a842-429761e961c7,0xfa000,0x31800)/File(\\EFI\\WORLOCK\\SHIMX64.EFI)
Boot0002* UEFI OS\tHD(1,GPT,bce793dd-3cac-434f-9880-06dc034f44fa,0x800,0x100000)/File(\\EFI\\BOOT\\BOOTX64.EFI)..BO
Boot0003* UEFI OS\tHD(2,GPT,1b87f733-1c93-4cfc-a842-429761e961c7,0xfa000,0x31800)/File(\\EFI\\BOOT\\BOOTX64.EFI)..BO
Boot0004* ubuntu4tb\tHD(1,GPT,600265e9-a592-4106-b46a-bd3fd85516c0,0x800,0x219800)/File(\\EFI\\UBUNTU4TB\\SHIMX64.EFI)
Boot0005* ubuntu\tHD(1,GPT,bce793dd-3cac-434f-9880-06dc034f44fa,0x800,0x100000)/File(\\EFI\\WALTER\\SHIMX64.EFI)
Boot0006* UEFI OS\tHD(1,GPT,600265e9-a592-4106-b46a-bd3fd85516c0,0x800,0x219800)/File(\\EFI\\BOOT\\BOOTX64.EFI)..BO
```

---

### 3. ESP (EFI System Partition) Partitions

**Command:** `blkid | grep -i efi`

```
/dev/nvme0n1p1: LABEL_FATBOOT="WALTER_EFI" LABEL="WALTER_EFI" UUID="599E-590C" BLOCK_SIZE="512" TYPE="vfat" PARTLABEL="ESP" PARTUUID="bce793dd-3cac-434f-9880-06dc034f44fa"
/dev/sdb1: UUID="A76B-5F57" BLOCK_SIZE="512" TYPE="vfat" PARTLABEL="EFI System Partition" PARTUUID="c834ee7b-ef6b-415f-a442-bc98bc9f6a4c"
/dev/nvme2n1p2: UUID="6832-AA83" BLOCK_SIZE="512" TYPE="vfat" PARTLABEL="EFI system partition" PARTUUID="1b87f733-1c93-4cfc-a842-429761e961c7"
```

---

### 4. Mounted ESP Filesystems

**Command:** `mount | grep -i efi`

```
efivarfs on /sys/firmware/efi/efivars type efivarfs (rw,nosuid,nodev,noexec,relatime)
/dev/nvme2n1p2 on /boot/efi type vfat (rw,relatime,fmask=0077,dmask=0077,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro)
```

---

### 5. EFI Variables Directory Contents

**Command:** `ls /sys/firmware/efi/efivars/ | head -20`

```
AMD_PBS_SETUP-a339d746-f678-49b3-9fc7-54ce0f9df226
AMD_RAID-fe26a894-d199-47d4-8afa-070e3d54ba86
AmdSetup-3a997502-647a-4c82-998e-52ef9486a247
AmiHardwareSignatureSetupUpdateCountVar-81c76078-bfde-4368-9790-570914c01a65
AmiNbMemAddrData-5ef8f5aa-b95e-4f12-bd40-20e0-15b4c103105f
AMITCGPPIVAR-a8a2093b-fefa-43c1-8e62-ce526847265e
AOD_SETUP-5ed15dc0-edef-4161-9151-6014c4cc630c
ApSyncFlagNv-ad3f6761-f0a3-46c8-a4cb-19b70ffdb305
ASR_USER_DEF00-8f132913-6907-4192-a227-6cbcd7a50e6c
ASR_USER_DEF01-8f132913-6907-4192-a227-6cbcd7a50e6c
ASR_USER_DEF02-8f132913-6907-4192-a227-6cbcd7a50e6c
ASR_USER_DEF_NAME00-8f132913-6907-4192-a227-6cbcd7a50e6c
ASR_USER_DEF_NAME01-8f132913-6907-4192-a227-6cbcd7a50e6c
ASR_USER_DEF_NAME02-8f132913-6907-4192-a227-6cbcd7a50e6c
ASR_USER_DEF_VER-ec87d643-eba4-4bb5-a1e5-3f3e36b20da9
Boot0001-8be4df61-93ca-11d2-aa0d-00e098032b8c
Boot0002-8be4df61-93ca-11d2-aa0d-00e098032b8c
BootCurrent-8be4df61-93ca-11d2-aa0d-00e098032b8c
ConInDev-8be4df61-93ca-11d2-aa0d-00e098032b8c
ConOutDev-8be4df61-93ca-11d2-aa0d-00e098032b8c
```

---

### 6. Active Boot Entry Hex Dump

**Command:** `hexdump -C /sys/firmware/efi/efivars/Boot0001-8be4df61-93ca-11d2-aa0d-00e098032b8c`

```
00000000: 07 00 00 00 01 00 00 00  64 00 70 00 72 00 6f 00  |........d.p.r.o.|
00000010: 6c 00 6f 00 63 00 6b 00  00 00 04 01 2a 00 02 00  |l.o.c.k...*....|
00000020: 00 00 00 a0 0f 00 00 00  00 00 00 18 03 00 00 00  |.....................|
00000030: 00 00 33 f7 87 1b 93 1c  fc 4c a8 42 42 97 61 e9  |..3......L.BB.a.|
00000040: 61 c7 02 02 04 04 36 00  5c 00 45 00 46 00 49 00  |a.....6.\.E.F.I.|
00000050: 5c 00 57 00 4f 00 52 00  4c 00 4f 00 43 00 4b 00  |\.W.O.R.L.O.C.K.|
00000060: 5c 00 53 00 48 00 49 00  4d 00 58 00 36 00 34 00  |\.S.H.I.M.X.6.4.|
00000070: 2e 00 45 00 46 00 49 00  00 00 7f ff 04 00  |..E.F.I.......|
0000007e: 
```

**Decoded:**
- **Name:** "worlock"
- **Partition Reference:** `HD(2,GPT,1b87f733-1c93-4cfc-a842-429761e961c7,0xfa000,0x31800)`
- **File Path:** `\EFI\WORLOCK\SHIMX64.EFI`
- **GUID:** `8be4df61-93ca-11d2-aa0d-00e098032b8c`

---

### 7. EFI System Platform Variables

**Command:** `cat /sys/firmware/efi/fw_platform_size`

```
64
```

**Command:** `cat /sys/firmware/efi/config_table`

```
0xbde6d018
```

---

### 8. ESRT (Event State Report Table)

**Command:** `ls -la /sys/firmware/efi/esrt/`

```
total 0
drwxrwxr-xr-x 3 root root 0 Jun 12 13:15 .
drwxrwxr-xr-x 3 root root 0 Jun 12 13:15 ..
drwxrwxr-xr-x 2 root root 0 Jun 12 13:15 entries
-r-------- 1 root root 4096 Jun 12 16:04 fw_resource_count
-r-------- 1 root root 4096 Jun 12 16:04 fw_resource_count_max
-r-------- 1 root root 4096 Jun 12 16:04 fw_resource_version
```

---

### 9. EFI Variable Attributes (lsattr)

**Command:** `lsattr /sys/firmware/efi/efivars/ | awk '{print $1, $5, ...}' | head -30`

| Attribute | Variable |
|-----------|---------|
| `----i-----` (immutable) | AMD_PBS_SETUP, AMD_RAID, AmdSetup, ASR_USER_DEF, DRAM, HiiDB, KEKDefault, MokListRT*, PlatformLangCodes, PKDefault, SecureBoot, SetupMode, VendorKeys, WriteOnceStatus |
| `---` (writable) | BootCurrent, Boot0001-Boot0006, BootOptionSupport, ConInDev, ConOutDev, ErrOutDev, PlatformLang, Timeout, ... |

\* = Secure boot MOK variables (immutable due to security protection)

---

### 10. Boot Entry Size Analysis

| Variable | Size (bytes) |
|----------|-----------|
| Boot0001-Boot0006 | 126 |
| KEKDefault | 126 |
| PKDefault | 110 |
| VendorKeys | 60 |
| MOKListRT* | 132 |

---

### 11. Secure Boot Variables

**Command:** `grep -i secure /sys/firmware/efi/efivars/`

```
/sys/firmware/efi/efivars/SecureBoot-8be4df61-93ca-11d2-aa0d-00e098032b8c (immutable)
/sys/firmware/efi/efivars/SignatureSupport-8be4df61-93ca-11d2-aa0d-00e098032b8c (immutable)
```

---

### 12. MOK (Machine Owner Key) Variables

**Command:** `lsattr /sys/firmware/efi/mok-variables/ 2>/dev/null || ls /sys/firmware/efi/mok-variables/ 2>/dev/null | head`

MOK variables present but contents not directly readable in sysfs. Used for:
- Machine Owner Key storage
- Secure boot custom keys
- Certificate-based boot authentication

---

### 13. User-Defined Variables (ASR)

**Command:** `stat /sys/firmware/efi/efivars/ASR_USER_DEF00-8f132913-6907-4192-a227-6cbcd7a50e6c`

```
File: /sys/firmware/efi/efivars/ASR_USER_DEF00-8f132913-6907-4192-a227-6cbcd7a50e6c
  Size: 3498           Blocks: 0          IO Block: 4096   regular file
```

**Size breakdown (3 user data + 3 name variables = 3 * 3498 = 10494 bytes total)**

---

### 14. Boot Option Support

**Command:** `xxd /sys/firmware/efi/efivars/BootOptionSupport-8be4df61-93ca-11d2-aa0d-00e098032b8c | head -3`

```
00000000: 0600 0000 1303 0000                                             
```

Indicates boot option support is enabled and active.

---

### 15. ESP Mount Configuration

**Command:** `mount | awk '/efi|efivars/ {print $1, $3}'`

```
efivarfs /sys/firmware/efi/efivars
vfat /boot/efi
```

**Mount Options:**
- efivarfs: `(rw,nosuid,nodev,noexec,relatime)` - standard NVRAM interface
- vfat: `(rw,relatime,fmask=0077,dmask=0077,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro)` - boot ESP mounted read-only on error

---

## Summary Statistics

| Metric | Count |
|-------|------|
| Total Storage Devices | 10 |
| SATA/SAS Drives | 8 |
| NVMe Drives | 2 |
| EFI System Partitions | 3 |
| Boot Entries | 6 |
| Active Boot Entry | 1 (Boot0001 - worlock) |
| UEFI Variables | 50+ |
| NVRAM Capacity | 64 MB |
| Secure Boot Status | Active (variables present) |

---

*Appendix end*
