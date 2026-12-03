# ServiceNow Lux Lab for VS Code

This boilerplate is intended for use with the **ServiceNow Lux Lab for VS Code** extension.

## Prerequisites

The extension currently requires the following toolchain versions:

| Tool | Minimum version |
| --- | --- |
| Node.js | >= 24 |
| pnpm | >= 10 |
| now-sdk | >= 4.14 |

> [!IMPORTANT]
> Windows commands are provided as **PowerShell** snippets. On **macOS / Linux**, use the "macOS / Linux" versions of each block.

## 1. Check your current versions

Run the checks below first. Only install anything that is missing or below the required version.

### Windows (PowerShell)

```powershell
node --version;
pnpm --version;
now-sdk --version
```

### macOS / Linux (Bash / Zsh)

```bash
node --version \
  && pnpm --version \
  && now-sdk --version
```

## 2. Install missing tools

Run only the commands for tools that failed the version check above.

### Windows (PowerShell)

```powershell
# Node 24 (LTS)
winget install --id OpenJS.NodeJS.LTS --exact --accept-source-agreements --accept-package-agreements

# pnpm 10+
npm install -g pnpm@latest
# alternative: corepack enable; corepack prepare pnpm@latest --activate

# ServiceNow SDK -> installs the `now-sdk` CLI (4.14.x)
npm install -g @servicenow/sdk@latest
```

### macOS / Linux (Bash / Zsh)

```bash
# Node 24 (LTS) - via Homebrew
brew install node@24

# pnpm 10+
npm install -g pnpm@latest
# alternative: corepack enable && corepack prepare pnpm@latest --activate

# ServiceNow SDK -> installs the `now-sdk` CLI (4.14.x)
npm install -g @servicenow/sdk@latest
```

## 3. If npm needs to be set up (NVM)

Use a version manager to switch to Node 24 if the system Node version cannot be changed directly.

### Windows (PowerShell)

```powershell
winget install --id CoreyButler.NVMforWindows --exact
nvm install 24
nvm use 24
```

### macOS / Linux (Bash / Zsh)

```bash
# Install nvm (if not already installed)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

nvm install 24
nvm use 24
```

## 4. Verify the installation

Re-run the version checks from [step 1](#1-check-your-current-versions) to confirm all three tools meet the minimum versions before using the extension.
