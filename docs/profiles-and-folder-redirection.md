# Roaming Profiles & GPO Folder Redirection

## 1. Roaming User Profile Configuration

In **Active Directory Users and Computers (`dsa.msc`)**, target accounts (such as `a.mohammadi` inside the `Departments` hierarchy) were configured with a roaming profile path:

* **User Properties > Profile > Profile path:**
  ```text
  \\ServerLab2026DC\Profiles$\%username%
  ```
* When the user signs out from a domain-joined Windows 10 client, Windows creates/updates `%username%.V6` under `C:\Profiles$` on `ServerLab2026DC` and loads profile settings when signing in on another workstation.

![Active Directory User Profile Path](../screenshots/04-ad-user-profile-path.png)

## 2. Folder Redirection GPO Configuration

A dedicated Group Policy Object (**`GPO-Folder-Redirection`**) was created in **Group Policy Management (`gpmc.msc`)** and linked to the target OU under `ServerLab.local/AvaTech/Departments`.

Under:

`User Configuration > Policies > Windows Settings > Folder Redirection`

The following folders were configured:

* **Target Folders:** `Documents` and `Desktop`
* **Setting:** `Basic - Redirect everyone's folder to the same location`
* **Target folder location:** `Create a folder for each user under the root path`
* **Root Path:** `\\ServerLab2026DC\UsersFolders$`
* **Settings Tab:** Configured content movement and user exclusive access options so existing local files move cleanly to the network share and remain isolated per user.

![GPO Folder Redirection Properties](../screenshots/05-gpo-folder-redirection.png)

## 3. Client Verification & Cross-Workstation Testing

1. **Apply Policy & Re-Logon:** Because Folder Redirection applies during user logon, `gpupdate /force` was run followed by a full **Sign out** and **Sign in** with `a.mohammadi` on the Windows 10 client.
2. **Verify Folder Location on Client:** Opened **Properties > Location** on `Documents` (and `Desktop`) to confirm the path points to `\\ServerLab2026DC\UsersFolders$\a.mohammadi\Documents`.
3. **Verify Server-Side Creation & Cross-Client Access:** Confirmed `a.mohammadi` subdirectories (`Documents`, `Desktop`) and roaming profile folder (`a.mohammadi.V6`) were created on `ServerLab2026DC`, and tested creating/reading files across Windows 10 workstations (`Windows 10 x64` / `Windows 10 Child1`).
4. **RSoP Report & Host Transfer:** Generated an RSoP HTML report on the client using:
   ```cmd
   gpresult /h C:\fr_report.html
   ```
   and copied the report to the physical host via VMware Workstation **Shared Folders** (`\\vmware-host\Shared Folders`) for review and documentation.

![Redirected Documents Location on Windows 10](../screenshots/02-client-folder-location.png)

![Server-Side Redirected User Folders](../screenshots/06-server-user-folders.png)

![Client RSoP Report Verification](../docs/gpu_result-report.html) 
![Client RSoP Report Verification](../screenshots/07-client-gpresult-report.png)

## 4. Troubleshooting Notes

* **UNC Root Path Typo (`UserFolders$` vs. `UsersFolders$`):** Initially, the GPO root path was entered as `\\ServerLab2026DC\UserFolders$` instead of `\\ServerLab2026DC\UsersFolders$`, preventing folder creation on the server. Fixing the share name in the GPO root path resolved the issue immediately after re-logon.
* **Background Refresh vs. Logon Processing:** Running `gpupdate /force` alone without signing out and back in did not immediately redirect user shell folders (`Documents` / `Desktop`). Performing a full **Sign out** and **Sign in** triggered folder redirection properly and allowed `gpresult /h` to reflect the applied user policy.
