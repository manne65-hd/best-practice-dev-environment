# Windows Mouse Cursors & Schemes – Cheat Sheet
Created together with Gemini on 2026-12-06 | Manfred (Manne) Hoffmann | https://github.com/manne65-hd

## 1. Direct Access to Classic Pointer Settings
* **Run (`Win + R`):** `control main.cpl,,1`
* **Desktop Shortcut:** `rundll32.exe shell32.dll,Control_RunDLL main.cpl,,1`
  * *Syntax breakdown:* `main.cpl` = Mouse/Keyboard applet | first comma = default applet (`@0` Mouse) | `1` = second tab ("Pointers").

---

## 2. Storage Locations in the Windows Registry
Windows merges two registry locations into the "Scheme" dropdown menu:

1. **System-wide schemes (all existing & new users):**
   `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Control Panel\Cursors\Schemes`
2. **User-specific schemes (current user only):**
   `HKEY_CURRENT_USER\Control Panel\Cursors\Schemes`
   *(Note: This subkey only exists once at least one custom scheme has been saved or installed via an HKCU `.inf` file).*
3. **Currently active pointers for the user:**
   `HKEY_CURRENT_USER\Control Panel\Cursors`
4. **Special profile cases:**
   * `HKEY_USERS\.DEFAULT` = System account (sign-in / lock screen), **not** the template for new users.
   * `C:\Users\Default\NTUSER.DAT` = Actual template for **newly created** user accounts (copied only upon first sign-in).

---

## 3. How an `.inf` Installation File Works
* **Installation:** Right-click the `.inf` file → **Install** (admin privileges are required for `HKLM`).
* **File name:** Freely selectable (e.g., `Install_HKLM.inf`), only the `.inf` extension matters.
* **Process:**
  1. `[DestinationDirs]` + `[Scheme.Cur]` copy the cursor files to `C:\Windows\Cursors\<FolderName>` (`%10%` resolves to `C:\Windows`).
  2. `[Scheme.Reg]` writes a comma-separated list of all 15 pointer roles into the registry.
  3. `[Strings]` defines the variables — the value set for `SCHEME_NAME` determines the name displayed later in the Windows dropdown.

---

## 4. Order of the Pointers in the Registry List (15 Classic vs. 17 Modern)
While modern **Windows 10 (1903+) and Windows 11** expose **17 pointer roles** in the Mouse Properties dialog (`main.cpl,,1`), the legacy `.inf` scheme format (`...\Control Panel\Cursors\Schemes`) only stores a comma-separated list of the **first 15 classic roles**:

| # | Windows Role Name | Registry Value Name (`HKCU\Control Panel\Cursors`) | Supported in `.inf` `Schemes`? |
| :--- | :--- | :--- | :--- |
| 1 | Normal Select | `Arrow` | Yes (Pos. 1) |
| 2 | Help Select | `Help` | Yes (Pos. 2) |
| 3 | Working in Background | `AppStarting` | Yes (Pos. 3) |
| 4 | Busy | `Wait` | Yes (Pos. 4) |
| 5 | Precision Select | `Crosshair` | Yes (Pos. 5) |
| 6 | Text Select | `IBeam` | Yes (Pos. 6) |
| 7 | Handwriting | `NWPen` | Yes (Pos. 7 — often left empty `,,` in custom sets) |
| 8 | Unavailable | `No` | Yes (Pos. 8) |
| 9 | Vertical Resize | `SizeNS` | Yes (Pos. 9) |
| 10 | Horizontal Resize | `SizeWE` | Yes (Pos. 10) |
| 11 | Diagonal Resize 1 | `SizeNWSE` | Yes (Pos. 11) |
| 12 | Diagonal Resize 2 | `SizeNESW` | Yes (Pos. 12) |
| 13 | Move | `SizeAll` | Yes (Pos. 13) |
| 14 | Alternate Select | `UpArrow` | Yes (Pos. 14) |
| 15 | Link Select | `Hand` | Yes (Pos. 15) |
| 16 | **Location Select** *(Windows 10 1903+)* | `Pin` | **No** (falls back to active/default system pointer) |
| 17 | **Person Select** *(Windows 10 1903+)* | `Person` | **No** (falls back to active/default system pointer) |

* **Why Roles 16 & 17 remain default:** Because Microsoft never extended the comma-separated `Schemes` string format beyond 15 entries, applying an `.inf`-installed scheme leaves **Location Select (`Pin`)** and **Person Select (`Person`)** untouched—Windows automatically keeps its built-in default pointers for those two slots (as well as any intentionally blank slot like #7 `NWPen`).

