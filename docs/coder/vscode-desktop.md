---
layout: default
title: Opening a Workspace in VS Code Desktop
parent: Coder
nav_order: 3
description: ""
permalink: /coder/vscode-desktop
---

# Opening a Workspace in VS Code Desktop

Connect a locally installed copy of Visual Studio Code to a Coder workspace and work with files in that workspace.

## Prerequisites

- [Install Visual Studio Code](https://code.visualstudio.com/download){:target="_blank" rel="noopener noreferrer"} on your computer.
- Sign in to Coder and [create](/coder/create-workspace) or [start](/coder/start-workspace) a workspace that offers **VS Code Desktop**.
- The [Coder Remote extension](https://marketplace.visualstudio.com/items?itemName=coder.coder-remote){:target="_blank" rel="noopener noreferrer"} connects VS Code to Coder. Coder's desktop launch can install it automatically; if needed, install it from the Extensions view in VS Code.
- Install Microsoft's [Remote - SSH extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh){:target="_blank" rel="noopener noreferrer"} in local VS Code. Coder Remote uses it to connect to the workspace.

See [Coder's VS Code documentation](https://coder.com/docs/workspaces/workspace-access/vscode){:target="_blank" rel="noopener noreferrer"} for additional setup details. A separate manual CLI installation is not required for the dashboard launch described below.

## Open the workspace

1. On the running workspace's page, click **VS Code Desktop**. If your browser asks for permission to open VS Code, approve the prompt. Follow any prompts to install the extension or authenticate with Coder.

   ![VS Code Desktop button on a running workspace](/images/coder/vscode-desktop-1.png)

1. VS Code opens and begins connecting to the remote workspace.

   ![VS Code opening a remote connection](/images/coder/vscode-desktop-2.png)

1. Wait while VS Code downloads and starts its server in the workspace, if needed.

   ![VS Code Server downloading](/images/coder/vscode-desktop-3.png)

1. Once connected, click **Open Folder** in the Explorer.

   ![Open Folder button in the connected VS Code window](/images/coder/vscode-desktop-4.png)

1. Enter the path to the folder you want to open and click **OK**. For the example Jupyter workspace shown, the home folder is:

   ```text
   /home/jovyan/
   ```

   Other workspace images may use a different home folder.

   ![Remote folder path and OK button](/images/coder/vscode-desktop-5.png)

1. If VS Code asks whether you trust the folder, review the prompt. Select **Trust Folder & Continue** only if you trust the files and their authors; otherwise, remain in Restricted Mode.

   ![VS Code folder trust prompt](/images/coder/vscode-desktop-6.png)

1. The remote folder appears in the Explorer. You can open a terminal in VS Code to run commands in the workspace.

   ![Remote folder and terminal open in VS Code](/images/coder/vscode-desktop-7.png)
