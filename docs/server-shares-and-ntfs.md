# Server Storage, SMB Shares, and NTFS Permissions

## Storage Architecture (`ServerLab2026DC`)

Two dedicated hidden shares were provisioned on `ServerLab2026DC` via **Server Manager > File and Storage Services > Shares** to separate user profile metadata from redirected user documents:

| Local Path | SMB Share Name | Purpose |
| :--- | :--- | :--- |
| `C:\Profiles$` | `Profiles$` | Stores Roaming User Profile directories (`%username%.V6`) |
| `C:\UsersFolders$` | `UsersFolders$` | Root repository for GPO-redirected user folders (`Documents`, `Desktop`) |

## Share & NTFS Permission Design

To follow least-privilege best practices and prevent users from browsing or modifying each other's personal directories:

* **SMB Share Permissions:** Granted `Authenticated Users` **Change** (or **Full Control** at the SMB layer) while enforcing strict isolation at the NTFS filesystem layer.
* **Root NTFS Permissions (`C:\UsersFolders$` and `C:\Profiles$`):**
  * `SYSTEM` — `Full control` (*This folder, subfolders and files*)
  * `Administrators` — `Full control` (*This folder, subfolders and files*)
  * `Authenticated Users` — Scoped to **This folder only** with `Create folder / append data` (plus `List folder / read data` and `Traverse folder / execute file`), allowing Windows to automatically generate each user's `%username%` directory on first logon while `CREATOR OWNER` grants full ownership exclusively to that user on their own folder.

![NTFS Root Permissions for UsersFolders$](../screenshots/03-ntfs-root-permissions.png)
