# Windows Development Setup (PHP 8.4 / Laravel / Vue)

> **Goal:** A lightweight, native development environment without Docker overhead for a small developer team. It mirrors our staging and production stack (**Nginx + PHP 8.4 + Database**) locally and allows instant switching to newer PHP versions (e.g., for PHP 8.6 compatibility checks).

---

## 1. Architecture Overview

```mermaid
flowchart LR
    A[winget Package Manager] --> B[Git & Node.js LTS]
    C[Laravel Herd Windows] --> D[Nginx + PHP 8.4 + Composer]
    D --> E[Local App: project.test]
    C -.->|1 Click / CLI| F[PHP 8.6 Test Engine]
```

---

## 2. Base Installation (via PowerShell / Windows Terminal)

Open **Windows Terminal** (or PowerShell) and install the core tools using the built-in `winget` package manager:

```powershell
# Install Git (if not already installed)
winget install --id Git.Git -e --source winget

# Install Node.js LTS (for Vue.js / Vite / npm)
winget install --id OpenJS.NodeJS.LTS -e --source winget

# Install Laravel Herd (includes Nginx, PHP 8.4 & Composer)
winget install --id BeyondCode.Herd -e --source winget
```

*(Note: **Laragon** is a solid alternative on Windows, though Laravel Herd offers the exact same CLI workflow across both Windows and macOS.)*

---

## 3. Setup & Running a Project

1. **Start Laravel Herd:** Click the Herd icon in the system tray (bottom right) and verify that **PHP 8.4** is active.
2. **Link your project folder:**
   * Either clone your repository into the default `C:\Users\<YOUR_USER>\Herd\` directory, **or**
   * navigate to your existing project directory and run `herd park` (on the parent folder) or `herd link` (inside the project folder).
3. **Open in browser:** Your application is immediately available at `http://<folder-name>.test`.

---

## 4. Switching PHP Versions (e.g., PHP 8.6 Compatibility Check)

### Option A: Per-Project Isolation (Recommended)
Run the following commands inside your project directory:
```powershell
# Switch this project to PHP 8.6
herd isolate 8.6

# Switch back to the team baseline (PHP 8.4)
herd isolate 8.4

# Remove project isolation (revert to global Herd version)
herd unisolate
```

### Option B: Global Switch
* Right-click the **Herd icon** in the system tray -> **PHP** -> select the desired version.
