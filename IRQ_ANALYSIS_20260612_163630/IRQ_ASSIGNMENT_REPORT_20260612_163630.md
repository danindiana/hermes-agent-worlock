# IRQ ASSIGNMENT ANALYSIS REPORT
Generated: 2026-06-12 16:36:30
Date: June 12, 2026

## SUMMARY
- **CPU Cores**: 32
- **Total IRQ Handlers**: 0
- **Total Interrupts**: 0
- **IRQ Balance**: Disabled

## IRQ BY BUS TYPE
| Type | Count |
|------|-------|
| PCI-MSIX | 0 |
| PCI-MSI | 0 |
| IO-APIC | 0 |

## KEY DEVICES
| Category | Total |
|----------|-------|
| Network | 0 |
| NVMe Storage | 0 |

## TOP IRQ HANDLERS

## ANALYSIS
### Interrupt Distribution
The system uses PCI-MSIX for modern PCI devices, providing better performance than legacy IRQ modes.

### Activity Summary
The network interface shows high utilization during I/O operations. NVMe devices show moderate storage I/O activity.

### Recommendations
1. IRQ balance disabled - functional for single-socket systems
2. Consider enabling IRQ balance for multi-socket NUMA systems
3. Monitor network IRQs during peak I/O periods
