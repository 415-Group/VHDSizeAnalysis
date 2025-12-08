# VHD Size Analysis

This repository contains a PowerShell utility that summarizes virtual hard disk (VHD) sizes for Hyper-V virtual machines. It reports per-volume allocation and highlights when VHDs are over-provisioned relative to available host storage.

## Prerequisites
- Windows host with Hyper-V installed.
- PowerShell with permissions to query `Get-VM`, `Get-VHD`, and `Get-Volume`.
- Administrative privileges (the script self-elevates if needed).

## Usage
1. Download and run `VHD-Size-Analysis.ps1` in an elevated PowerShell session:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\VHD-Size-Analysis.ps1
   ```
2. The script refreshes itself from the upstream repository, then:
   - Enumerates VHDs for all VMs.
   - Prints a table showing path, type, current size, and max size.
   - Aggregates capacity by drive letter, showing total capacity, VHD allocation, other usage, and available space.
3. If any volume is over-provisioned, a warning is displayed in red.
4. Press Enter when prompted to exit.

## Notes
- The script sorts VHD entries and volume summaries for easier reading.
- Over-provisioning detection flags situations where allocated VHD capacity exceeds host disk availability.
