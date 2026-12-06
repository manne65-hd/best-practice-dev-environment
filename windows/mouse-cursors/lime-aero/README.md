# Windows Mouse-Cursor-Set 'Lime Aero'

![Lime Aero Preview](LimeAero-PREVIEW.png)

* **Original Author:** Negri
* **Source:** [Lime Aero Cursors on RealWorld Designer](https://www.rw-designer.com/cursor-set/lime-aero)
* **Cursor Graphics License:** [Creative Commons NonCommercial (`CC-NC`)](https://www.rw-designer.com/licenses) (as specified by the original author; see also `readme.txt` inside the folder).

## Why this Cursor Set Exists
When working in dark themes or across remote desktop sessions (such as **Splashtop**), the default thin Windows I-Beam (`Text Select`) cursor often disappears against dark backgrounds.

---

## Included Cursor Assets (14 Files)
The `.inf` installers automatically map all 14 cursor files from this folder to their corresponding Windows pointer roles:

| File | Type | Windows Pointer Role |
| :--- | :--- | :--- |
| `1.cur` | Static | Normal Select (`Arrow`) |
| `2.cur` | Static | Help Select (`Help`) |
| `3.ani` | Animated | Busy (`Wait`) |
| `4.cur` | Static | Precision Select (`Crosshair`) |
| `5.cur` | Static | Text Select (`IBeam`) |
| `6.cur` | Static | Unavailable (`No`) |
| `7.cur` | Static | Vertical Resize (`SizeNS`) |
| `8.cur` | Static | Horizontal Resize (`SizeWE`) |
| `9.cur` | Static | Diagonal Resize 1 (`SizeNWSE`) |
| `10.cur` | Static | Diagonal Resize 2 (`SizeNESW`) |
| `11.cur` | Static | Move (`SizeAll`) |
| `12.cur` | Static | Alternate Select (`UpArrow`) |
| `g.cur` | Static | Link Select (`Hand`) & Handwriting (`NWPen`) |
| `bg.ani` | Animated | Working in Background (`AppStarting`) |

---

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
* **Custom `.inf` Installers & Documentation:** Dedicated to the public domain under [CC0 1.0 Universal (Public Domain Dedication)](https://creativecommons.org/publicdomain/zero/1.0/) by Manne Hoffmann (see also the `LICENSE` file in the root of this repository).
* **Cursor Assets (`*.cur`, `*.ani`, `LimeAero-PREVIEW.png`):** Excluded from CC0 — these remain under the original author's [Creative Commons NonCommercial (`CC-NC`)](https://www.rw-designer.com/licenses) terms.
