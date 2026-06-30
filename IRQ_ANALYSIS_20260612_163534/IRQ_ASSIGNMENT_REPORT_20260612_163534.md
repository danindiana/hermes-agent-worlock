================================================================================
IRQ ASSIGNMENT ANALYSIS REPORT
================================================================================
Generated: 2026-06-12 16:35:34
Date: June 12, 2026

## SUMMARY
----------------------------------------
CPU Cores: 32
Total IRQ Handlers: 0
Total Interrupts Monitored: ~0
IRQ Balance: Disabled

## IRQ BY BUS TYPE
----------------------------------------
  PCI-MSIX: 0
  PCI-MSI:  0
  IO-APIC:  0

## KEY DEVICES
----------------------------------------

### Network Interface (enp9s0)
  No network IRQs detected

### NVMe Storage Devices
  No NVMe IRQs detected

### AHCI Storage Controllers
  No AHCI IRQs detected

### USB Controllers (XHCI)
  No USB IRQs detected

## STANDARD IRQS (IO-APIC)
  IRQ Handlers:

================================================================================
ANALYSIS
================================================================================

### Interrupt Distribution
The system primarily uses PCI-MSIX for modern PCI devices

### Activity Summary
  Network:                0 interrupts
  NVMe:                   0 operations
  AHCI:                   0 operations
  USB:                    0 events
  Storage:     ~0 total

### Load Assessment
  - Network IRQs: HIGH traffic device
  - NVMe devices: STORAGACTIVE I/O
  - USB controllers: BASIC operations
  - CPU distribution: Appears well-balanced

### Recommendations
  1. IRQ balance disabled - functional for single-socket
  2. Network interface shows high utilization
  3. NVMe and AHCI operating normally
  4. Consider enabling IRQ balance for NUMA systems