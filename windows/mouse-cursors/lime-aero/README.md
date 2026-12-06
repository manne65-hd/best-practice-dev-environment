# Windows Mouse-Cursor-Set 'Lime Aero'
* **Original Author:** Negri
* **Source:** [Lime Aero Cursors on RealWorld Designer](http://rw-designer.com)
* **Cursor Graphics License:** [Creative Commons NonCommercial (`CC-NC`)](http://rw-designer.com) (as specified by the original author; see also `readme.txt` inside the folder).

## Why this Cursor Set Exists
When working in dark themes or across remote desktop sessions (such as **Splashtop**), the default thin Windows I-Beam (`Text Select`) cursor often disappears against dark backgrounds. 

## Quick Installation (Windows 10 / 11)
1. **Fastest way (no cloning required):** Open the pre-packaged **[`lime-aero.zip`](lime-aero.zip)** directly from this folder, click **Download raw file** on GitHub, and extract the archive into a local folder. *(Alternatively, you can clone the entire repository).*
2. Choose your preferred installation scope inside the extracted folder:
   * **`LimeAero--InstallForCurrentUser-HKCU.inf`** — Installs the scheme for your current Windows user profile only (no admin rights required).
   * **`LimeAero--InstallForAllUsers-HKLM(asAdmin).inf`** — Installs the scheme system-wide for all existing and future users on the machine (requires administrator privileges).
3. **Right-click** the chosen `.inf` file and select **Install** *(in Windows 11 without classic context menu: Show more options → Install)*.
4. Open the classic Mouse Properties directly via `Win + R`:
   ```text
   control main.cpl,,1
   ```
5. Select **Lime Aero** from the **Scheme** dropdown menu and click **OK**.

---

## Technical Documentation
For a deeper look into Windows registry paths (`HKCU` vs. `HKLM`), the `.inf` file structure, and the exact order of the 15 Windows pointer roles, see:
* **[Windows Mouse Cursors & Schemes – Cheat Sheet](../Windows-Cursor-Cheat-Sheet.md)**

---

## License
* **Custom `.inf` Installers & Documentation:** Dedicated to the public domain under [CC0 1.0 Universal (Public Domain Dedication)](https://creativecommons.org) by Manne Hoffmann (see also the `LICENSE` file in the root of this repository).
* **Cursor Assets (`*.cur`, `*.ani`):** Excluded from CC0 — these remain under the original author's [Creative Commons NonCommercial (`CC-NC`)](http://rw-designer.com) terms.
299 Wörter
·
2 Min. Lesezeit
·
~398 Tokens
