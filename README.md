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

> [!NOTE]
> If the checks still report old versions or "command not found" after installing, **close and re-open VS Code**. The terminal and extension host need to reload their `PATH` before newly installed tools are detected.

## 5. Install the VS Code extensions

### ServiceNow Lux Lab for VS Code

Open the **Extensions** view (`Ctrl+Shift+X` / `Cmd+Shift+X`), search for **ServiceNow Lux Lab for VS Code**, and click **Install**.

![Installing ServiceNow Lux Lab for VS Code](images/Install_Lux_Lab_for_VS_Code.png)

### ServiceNow Fluent Language

In the same **Extensions** view, search for **ServiceNow Fluent Language** and click **Install**.

![Installing ServiceNow Fluent Language](images/Install_ServiceNow_Fluent_Language.png)

> [!NOTE]
> You may need to **relaunch VS Code** after installing the extensions for them to fully activate.

## 6. Connect to a ServiceNow instance

1. Go to the ServiceNow icon below Extensions in the activity bar, then click **Connect to ServiceNow**.

   ![ServiceNow Lux Lab icon and Connect to ServiceNow button](images/ServiceNow_Icon_Connect_to_ServiceNow.png)

2. In the popup, enter your ServiceNow instance URL and press Enter.

   ![ServiceNow instance URL prompt](images/add_servicenow_instance.png)

3. Choose an authentication method: **Basic** (enter your username and password) or **OAuth**. In most cases, **OAuth** is what you want.

4. Give the instance a friendly name (alias) and press Enter.

   ![Instance alias prompt](images/instance_alias.png)

5. A browser window opens for the OAuth login. Sign in and click **Allow** to grant permission.

   ![Allow access in the browser](images/OAuth_Permission.png)

6. The browser shows an OAuth code to copy. Click **Copy**.

   ![OAuth code in the browser](images/OAuth_Code.png)

7. Paste that code back into VS Code when prompted and press Enter.

   ![Paste the OAuth code into VS Code](images/vs_oauth_code_paste.png)

## 7. Create a Lux Lab project

1. Go back to the ServiceNow icon and click **Create Lux Lab Project**.

   ![Create Lux Lab Project button](images/ServiceNow_Icon_Connect_to_ServiceNow.png)

2. Select the instance you just set up in the prompt.

   ![Select the ServiceNow instance for the project](images/select_instance_for_lux_project.png)

3. Choose the parent folder where the project should be created. The extension creates a new folder inside it with your project name.

4. Choose whether to make a **standalone** app or **extend an existing** app. For this demonstration, choose **Standalone App**.

   ![Standalone or extend an existing app](images/standalone_or_extend_selection.png)

5. Give your project a name.

   ![Project name prompt](images/project_name.png)

6. Choose whether to add the project to the **current workspace** or open it in a **new workspace**.

   ![Current or new workspace prompt](images/current_or_new_workspace.png)

7. Sit back for a bit while the extension sets up the project scaffolding.
