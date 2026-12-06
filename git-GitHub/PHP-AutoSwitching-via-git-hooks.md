# Automated PHP Version Switching on Branch Checkout (Git Hook)

> **Use Case:** Our `main` branch runs on **PHP 8.4**. To test compatibility or deprecation warnings on a newer engine, we use a dedicated branch (e.g., `check-php-86`). When switching branches, Git automatically updates the local PHP version for the project.

---

## Workflow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as Git (post-checkout Hook)
    participant Herd as Laravel Herd
    Dev->>Git: git switch check-php-86
    Git->>Git: Reads ".php-version" file (content: 8.6)
    Git->>Herd: Executes "herd isolate 8.6"
    Herd-->>Dev: Project immediately runs on PHP 8.6
```

---

## Setup (Once per Local Clone)

1. **Add a `.php-version` file to the repository root:**
   * On `main`, the file contains a single line: `8.4`
   * On the `check-php-86` branch, it contains: `8.6`

2. **Create the local hook at `.git/hooks/post-checkout`:**
   *(Note: Files inside `.git/hooks/` are not tracked by Git. Each developer sets this up locally—or the team commits the hook to a `.githooks/` folder and activates it once via `git config core.hooksPath .githooks`.)*

   Content of `post-checkout`:
   ```bash
    #!/bin/sh
    if [ -f .php-version ]; then
        PHP_VER=$(cat .php-version | tr -d '[:space:]')
        if command -v herd >/dev/null 2>&1; then
            echo "🔄 Switching local project PHP version to $PHP_VER ..."
            herd isolate "$PHP_VER"
        fi
    fi
   ```

3. **Make the hook executable (macOS / Linux):**
   ```bash
   chmod +x .git/hooks/post-checkout
   ```
   *(On Windows, Git Bash executes this script automatically without `chmod`.)*
