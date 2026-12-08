# Server Storage, SMB Shares, and NTFS Permissions

## Storage Architecture (`ServerLab2026DC`)

Two hidden SMB shares were provisioned on `ServerLab2026DC` under **Server Manager > File and Storage Services > Shares** to separate Roaming User Profile directories from redirected user folders:

| Local Path | SMB Share Name | Purpose |
| :--- | :--- | :--- |
| `C:\Profiles$` | `Profiles$` | Stores Roaming User Profile directories (`%username%.V6`) |
| `C:\UsersFolders$` | `UsersFolders$` | Root path for GPO-redirected user folders (`Documents`, `Desktop`) |

![Centralized Profile and Redirection Shares](../screenshots/01-server-shares-overview.png)

## Share & NTFS Permission Design

To prevent unauthorized cross-user access while allowing Windows to create each user's personal folder automatically:

* **SMB Share Permissions:** Configured `Authenticated Users` with `Change` (or `Full Control` at the SMB share level) while enforcing strict isolation at the NTFS filesystem layer.
* **NTFS Root Permissions (`C:\UsersFolders$` and `C:\Profiles$`):**
  * `SYSTEM` — `Full control` (*This folder, subfolders and files*)
  * `Administrators` — `Full control` (*This folder, subfolders and files*)
  * `Authenticated Users` — Scoped to **This folder only** (`Create folder / append data`, `List folder / read data`, `Traverse folder / execute file`), avoiding broad `Full control` across subfolders and files so users cannot browse or alter other employees' redirected folders.
  * `CREATOR OWNER` — Grants full control over newly created subfolders and files exclusively to the creator (`Subfolders and files only`).

![NTFS Root Permissions for UsersFolders$](../screenshots/03-ntfs-root-permissions.png)
