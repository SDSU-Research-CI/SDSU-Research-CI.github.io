---
layout: default
title: Creating a Workspace
parent: Coder
nav_order: 2
description: ""
permalink: /coder/create-workspace
---

# Creating a Workspace

This example creates a workspace using the Jupyter Docker Stacks template. Available templates and settings may differ.

1. On the Workspaces page, click **New workspace**.

   ![New workspace button](/images/coder/create-workspace-1.png)

1. Select **See all templates**.

   ![Workspace template menu](/images/coder/create-workspace-2.png)

1. Review the available templates.

   ![Templates list](/images/coder/create-workspace-3.png)

1. Click **Create Workspace** next to **Jupyter Docker Stacks**.

   ![Create a Jupyter Docker Stacks workspace](/images/coder/create-workspace-4.png)

1. Enter a workspace name. For example:

   ```text
   my-first-workspace
   ```

   ![Workspace name field](/images/coder/create-workspace-5.png)

1. Select a container image and set the home disk size. The disk size is marked immutable and cannot be changed after creation.

   ![Container image and home disk size](/images/coder/create-workspace-6.png)

1. Choose the number of CPUs and amount of RAM needed for your work.

   ![CPU and RAM settings](/images/coder/create-workspace-7.png)

1. Choose the number and type of GPUs if needed.

   ![GPU settings](/images/coder/create-workspace-8.png)

1. If applicable, enter a reservation code, dotfiles branch, and dotfiles URL. These fields may be left blank when not needed.

   ![Reservation and dotfiles settings](/images/coder/create-workspace-9.png)

1. Click **Create workspace**.

   ![Create workspace button](/images/coder/create-workspace-10.png)

1. Wait while the workspace starts. The build logs show its progress.

   ![Workspace build progress](/images/coder/create-workspace-11.png)

1. When the workspace is running, its available applications appear.

   ![Running workspace applications](/images/coder/create-workspace-12.png)

1. For example, click **code-server** to open a browser-based editor.

   ![Open code-server](/images/coder/create-workspace-13.png)

1. The code-server editor opens in your browser.

   ![Code-server editor](/images/coder/create-workspace-14.png)

1. When finished, use **Stop** to stop the workspace. See [Stopping a Workspace](/coder/stop-workspace) for details.

   ![Stop button on the workspace page](/images/coder/create-workspace-15.png)

