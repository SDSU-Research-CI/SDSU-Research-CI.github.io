---
layout: default
title: Installing the Coder CLI
parent: Coder
nav_order: 7
description: ""
permalink: /coder/install-cli
---

# Installing the Coder CLI

This guide uses a Unix shell to install the Coder command-line interface and connect it to SDSU Coder. macOS and Linux users can follow the commands in their terminal; the screenshots show macOS.

Windows users are encouraged to install [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install){:target="_blank" rel="noopener noreferrer"} and a compatible Linux distribution such as Ubuntu. Once installed, open the Linux distribution's terminal and follow the steps below.

1. Open your account menu and select **Install CLI**.

   ![Install CLI menu item](/images/coder/install-cli-1.png)

1. Copy the installation command displayed by Coder.

   ![Coder CLI installation command](/images/coder/install-cli-2.png)

1. In a terminal on your computer, run:

   ```sh
   curl -fsSL https://sdsu-coder.nrp-nautilus.io/install.sh | sh
   ```

   ![Run the installation command](/images/coder/install-cli-3.png)

1. If prompted, enter your computer’s administrator password.

   ![Administrator password prompt](/images/coder/install-cli-4.png)

1. Wait for the installation to finish.

   ![Coder CLI installation complete](/images/coder/install-cli-5.png)

1. Connect the CLI to SDSU Coder:

   ```sh
   coder login https://sdsu-coder.nrp-nautilus.io
   ```

   ![Coder CLI login prompt](/images/coder/install-cli-6.png)

1. In the browser page opened by the CLI, click **Copy session token**. Sign in first if prompted.

   ![Copy session token](/images/coder/install-cli-7.png)

1. Paste the token into the terminal prompt and press Enter. Keep your token private.

   ![Paste session token in terminal](/images/coder/install-cli-8.png)

1. Confirm that the terminal reports you are authenticated.

   ![Successful CLI authentication](/images/coder/install-cli-9.png)

1. Verify the signed-in account with:

   ```sh
   coder whoami
   ```

   ![Verify CLI authentication](/images/coder/install-cli-10.png)

1. Configure your local SSH client to connect to Coder workspaces. To preview changes to your SSH configuration first, run:

   ```sh
   coder config-ssh --dry-run
   ```

1. Apply the configuration and follow any confirmation prompts:

   ```sh
   coder config-ssh
   ```

   This adds Coder workspace host configuration to `~/.ssh/config` by default. If you use WSL, run these commands in your Linux distribution to configure its SSH client. You can then connect to a workspace using a standard SSH client, for example:

   ```sh
   ssh my-first-workspace.coder
   ```

   Replace `my-first-workspace` with your workspace name. A stopped workspace starts automatically when you connect unless autostart has been disabled.

