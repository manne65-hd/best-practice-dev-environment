# Configure the Default Integrated Terminal in VS Code

By default, VS Code opens **PowerShell** on Windows, **zsh** on macOS, and **bash** on Linux whenever you toggle the terminal panel (`Ctrl + Ö` / `Ctrl + ~` on Windows/Linux, `Ctrl + ~` on macOS). To set your preferred shell (e.g., **Git Bash** on Windows) as the permanent default:

## Option A: Via the Command Palette (All Platforms)
1. Open the Command Palette (`Ctrl + Shift + P` on Windows/Linux, `Cmd + Shift + P` on macOS).
2. Type and select: **`Terminal: Select Default Profile`**
3. Choose your preferred shell from the dropdown list (e.g., **`Git Bash`** on Windows, **`zsh`** or **`bash`** on macOS/Linux).

*(From now on, every new terminal—and every newly opened terminal panel—will start directly in your chosen shell.)*

## Option B: Via `settings.json` (Great for Team & Dotfile Sync)
Open your user settings (`Ctrl + ,` / `Cmd + ,` -> click the *Open Settings (JSON)* icon in the top-right corner) and configure the OS-specific key:

```json
{
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "terminal.integrated.defaultProfile.osx": "zsh",
  "terminal.integrated.defaultProfile.linux": "bash"
}
```

## Quick Tip: Opening an Ad-Hoc Shell Without Changing the Default
* Click the **down-arrow (`v`)** next to the **`+`** icon in the top-right corner of the terminal panel and select any available shell on the fly.
