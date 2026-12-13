# Cross-Platform External Drive Setup

A personal IT support project documenting how I prepared an uninitialized 2 TB WD My Passport external drive and verified file access across macOS, Windows, and iPadOS.

## Project goal

Troubleshoot an external drive that was not initialized for use, choose a filesystem suitable for the devices in this project, and confirm that the drive could be accessed on multiple platforms.

## Devices and tools

- WD My Passport 2 TB external drive
- macOS Disk Utility
- Windows computer
- iPadOS device
- exFAT filesystem
- GUID Partition Map (GPT)

## What I did

1. Checked the drive in Disk Utility and found that it was uninitialized.
2. Used Disk Utility to create an exFAT volume with a GUID Partition Map.
3. Connected the prepared drive to macOS, Windows, and iPadOS and verified file access on each.

> **Data warning:** Formatting a drive erases its contents. Back up any files you need before formatting. This project began with a drive reported as uninitialized; do not assume another drive has no data.

## Result

The drive was formatted as exFAT with a GUID Partition Map, and file access was verified on macOS, Windows, and iPadOS.

## Skills practiced

- Checking drive and partition status
- Using Disk Utility to initialize and format external storage
- Selecting a cross-platform filesystem
- Verifying access across multiple operating systems
- Documenting troubleshooting steps and results

## Scope and limitations

This project documents drive initialization, formatting, and compatibility checks. It does not claim to repair a physically damaged drive or recover lost data.

## Evidence to add

Add a screenshot of Disk Utility showing the drive format and partition scheme, plus a sanitized example of the drive appearing on the other platforms. Hide serial numbers, usernames, personal filenames, and other identifying details before posting screenshots publicly.
