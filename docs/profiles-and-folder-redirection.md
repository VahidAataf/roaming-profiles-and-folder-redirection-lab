# Roaming Profiles & GPO Folder Redirection

## 1. Roaming User Profile Configuration

In **Active Directory Users and Computers (`dsa.msc`)**, test user accounts (such as `a.mohammadi` under `AvaTech/Departments/Sales`) were configured with a centralized profile path:

* **User Properties > Profile > Profile path:**
  ```text
  \\ServerLab2026DC\Profiles$\%username%
