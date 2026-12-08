# Active Directory Roaming User Profiles & Folder Redirection Lab (`ServerLab.local`)

A hands-on Windows Server Active Directory lab extending the **AvaTech** (`ServerLab.local`) infrastructure to centralize user workspaces and settings across domain-joined Windows 10 clients using **Roaming User Profiles** and **GPO Folder Redirection**.

## Lab Environment

* **Hypervisor:** VMware Workstation
* **Domain:** `ServerLab.local`
* **Domain Controller / File Server:** Windows Server 2019 (`ServerLab2026DC`)
* **Domain Clients:** Windows 10 Enterprise/Pro workstations (`Windows 10 Child1`, `Windows 10 Child2`)
* **Tools Used:** Server Manager (`File and Storage Services > Shares`), Active Directory Users and Computers (`dsa.msc`), Group Policy Management (`gpmc.msc`), `gpupdate /force`, `gpresult /h`, and Windows Event Viewer

## Key Objectives Implemented

1. **Centralized Storage & Access Isolation:** Created hidden SMB shares (`Profiles$` and `UsersFolders$`) on `ServerLab2026DC` with scoped NTFS permissions so users can create and own their personal subdirectories without accessing other employees' data.
2. **Roaming User Profiles:** Configured user profile paths (`\\ServerLab2026DC\Profiles$\%username%`) in Active Directory to preserve user environment settings across workstations.
3. **GPO Folder Redirection:** Deployed a dedicated Group Policy Object (`GPO-Folder-Redirection`) redirecting `Documents` and `Desktop` to `\\ServerLab2026DC\UsersFolders$\%username%` to keep user data off local disks and simplify centralized backups.
4. **Validation & Troubleshooting:** Diagnosed UNC root path typos (`UserFolders$` vs. `UsersFolders$`), validated RSoP application via `gpresult /h` on Windows 10 clients, and verified cross-workstation synchronization.

## Repository Structure

* [`docs/server-shares-and-ntfs.md`](docs/server-shares-and-ntfs.md) — Server-side directory structure, SMB share configuration, and NTFS root permission design.
* [`docs/profiles-and-folder-redirection.md`](docs/profiles-and-folder-redirection.md) — Roaming profile setup, Folder Redirection GPO configuration, client verification, and troubleshooting notes.
* `screenshots/` — Visual evidence of SMB shares, NTFS permissions, GPO policies, client folder locations, and RSoP reports.

## Server Storage Overview

![Centralized Profile and Redirection Shares](screenshots/01-server-shares-overview.png)

## Client Verification

![Redirected Documents Location on Windows 10](screenshots/02-client-folder-location.png)
