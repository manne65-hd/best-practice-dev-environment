# macOS Development Setup (PHP 8.4 / Laravel / Vue)

> **Goal:** A reproducible, resource-friendly development environment (well-suited for both Intel and Apple Silicon MacBook Pros) powered by **Homebrew** and **Laravel Herd**—avoiding Docker overhead while keeping PHP version switching effortless.

---

## 1. Architecture Overview

```mermaid
flowchart LR
    A[Homebrew brew] --> B[Git & Node.js LTS]
    A --> C[Cask: Laravel Herd]
    C --> D[Nginx + PHP 8.4 + Composer]
    D --> E[Local App: project.test]
    C -.->|herd isolate 8.6| F[PHP 8.6 Test Engine]
```

---

## 2. Base Installation (Terminal)

### Step 1: Install Homebrew (if not already installed)
```bash
/bin/bash -c "$(curl -fsSL https://githubusercontent.com)"
```
*(Note for Intel Macs: Follow the post-install instructions to add `brew` to your `~/.zprofile` PATH if prompted.)*

### Step 2: Install Core Dev Tools & Laravel Herd via Homebrew
```bash
# CLI base tools
brew install git node

# Laravel Herd (installs Nginx, PHP 8.4, Composer & Laravel Installer natively)
brew install --cask herd
```

---

## 3. Alternative: Pure Homebrew PHP (Without Herd)
If you prefer managing PHP directly via Homebrew formulas:
```bash
# Install PHP 8.4 and Composer
brew install php@8.4 composer

# Later: Install PHP 8.6 side-by-side and switch CLI version
brew install php@8.6
brew unlink php@8.4 && brew link --force --overwrite php@8.6
```
*(For daily development, **Laravel Herd** is generally more convenient since it automatically manages Nginx and `.test` local domains.)*

---

## 4. Switching PHP Versions (e.g., PHP 8.6 Compatibility Check)

Run inside your project directory:
```bash
# Isolate this project to PHP 8.6
herd isolate 8.6

# Switch back to PHP 8.4
herd isolate 8.4

# Remove isolation
herd unisolate
```
