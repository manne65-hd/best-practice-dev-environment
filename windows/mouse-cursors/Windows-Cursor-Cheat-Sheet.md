# Windows Mouse Cursors & Schemes – Cheat Sheet
Created together with Gemini on 2026-12-06 | Manfred(Manne) Hoffmann | https://github.com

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

## 4. Order of the 15 Pointers in the Registry List
The comma-separated string in `Schemes` always follows this exact fixed order:
1. Normal Select (`Arrow`)
2. Help Select (`Help`)
3. Working in Background (`AppStarting`)
4. Busy (`Wait`)
5. Precision Select (`Crosshair`)
6. Text Select (`IBeam` – especially important for contrast on dark backgrounds / remote desktop tools like Splashtop)
7. Handwriting (`NWPen` – often empty/default if not included in the set)
8. Unavailable (`No`)
9. Vertical Resize (`SizeNS`)
10. Horizontal Resize (`SizeWE`)
11. Diagonal Resize 1 (`SizeNWSE`)
12. Diagonal Resize 2 (`SizeNESW`)
13. Move (`SizeAll`)
14. Alternate Select (`UpArrow`)
15. Link Select (`Hand`)
