---
layout: default
title: Using the Coder CLI
parent: Coder
nav_order: 8
description: ""
permalink: /coder/use-cli
---

# Using the Coder CLI

Use the Coder command-line interface (CLI) to create, connect to, stop, and delete workspaces from a terminal.

## Before you begin

Follow [Installing the Coder CLI](/coder/install-cli) to install the CLI and sign in to SDSU Coder. Run the commands below in your local terminal. The name `my-first-workspace` is an example; replace it with your own workspace name when working with an existing workspace.

## Create a workspace

1. List the templates available to you:

   ```sh
   coder templates list
   ```

   Example output:

   ```text
   NAME                   ORGANIZATION NAME  LAST UPDATED      USED BY
   desktop                coder              November 2, 2026  0 active developers
   jupyter-custom         coder              November 2, 2026  3 active developers
   jupyter-docker-stacks  coder              November 2, 2026  2 active developers
   kubernetes-envbuilder  coder              November 2, 2026  1 active developer
   ```

   Available templates and their details may change.

1. Create a workspace with an example name:

   ```sh
   coder create my-first-workspace
   ```

   Example prompt:

   ```text
   Select a template below to preview the provisioned infrastructure:
   ?  [Use arrows to move]
   > jupyter-custom used by 3 active developers
     jupyter-docker-stacks used by 2 active developers
     kubernetes-envbuilder used by 1 active developer
     desktop
   ```

1. Use the arrow keys to select a template and press Enter.

1. Follow the prompts to configure the workspace. For `jupyter-docker-stacks`, the prompts include the container image, home disk size, CPU cores, RAM, GPUs, GPU type, reservation, and dotfiles settings. The example defaults include a 50 GB home disk, 2 CPU cores, 4 GB RAM, and no GPUs. Reservation and dotfiles fields can be left blank when not needed.

   The home disk size is immutable; choose it carefully. Available options and defaults depend on the template and may change. See [Creating a Workspace](/coder/create-workspace) for an example of the settings.

1. Review your choices, confirm the creation when prompted, and wait for the workspace to finish building.

1. List your workspaces and check their status:

   ```sh
   coder list
   ```

   Example output:

   ```text
   WORKSPACE                    TEMPLATE               STATUS   HEALTHY  LAST BUILT  CURRENT VERSION     OUTDATED  STARTS AT  STOPS AFTER
     kkrick/my-first-workspace  jupyter-docker-stacks  Started  true     <1m         attractive_kelly81  false                12h
   ```

   The **WORKSPACE** column shows the owner and workspace name; **STATUS** shows whether it has started. Your output will reflect your own workspaces.

## Open a workspace

1. To start a stopped workspace, run:

   ```sh
   coder start my-first-workspace
   ```

   Example output (intermediate log lines omitted):

   ```text
   === ✔ Queued [0ms]
   ==> ⧗ Running
   ==> ⧗ Running
   === ✔ Running [408ms]
   ==> ⧗ Setting up
   === ✔ Setting up [146ms]
   ==> ⧗ Initializing Terraform Directory
   2026-12-10 07:46:23.021-08:00 Initializing modules...
   ...
   === ✔ Starting workspace [3026ms]
   ==> ⧗ Cleaning Up
   === ✔ Cleaning Up [301ms]

   The my-first-workspace workspace has been started at Dec 10 07:46:36!
   ```

   Follow any prompts and wait for the command to finish.

1. To open a shell in the workspace, run:

   ```sh
   coder ssh my-first-workspace
   ```

   To leave the remote shell and return to your local terminal, run:

   ```sh
   exit
   ```

   Leaving the shell does not stop the workspace.

1. To open the workspace in local VS Code instead, run the following from your local terminal:

   ```sh
   coder open vscode my-first-workspace
   ```

   Example output:

   ```text
   Opening my-first-workspace.main in VS Code Desktop
   ```

   Follow the prerequisites and connection prompts in [Opening a Workspace in VS Code Desktop](/coder/vscode-desktop).

## Stop a workspace

1. From your local terminal, stop the workspace:

   ```sh
   coder stop my-first-workspace
   ```

   Example output (intermediate log lines omitted):

   ```text
   > Confirm stop workspace? (yes/no) yes
   === ✔ Queued [0ms]
   ==> ⧗ Running
   ==> ⧗ Running
   === ✔ Running [568ms]
   ==> ⧗ Setting up
   === ✔ Setting up [142ms]
   ==> ⧗ Initializing Terraform Directory
   2026-12-10 07:44:55.690-08:00 Initializing modules...
   ...
   === ✔ Stopping workspace [3103ms]
   ==> ⧗ Cleaning Up
   === ✔ Cleaning Up [237ms]

   The my-first-workspace workspace has been stopped at Dec 10 07:45:08!
   ```

1. Confirm when prompted and wait for the command to finish. Stopping terminates running processes and disconnects active sessions. Use `coder list` to check the status.

## Delete a workspace

Deleting a workspace is irreversible. Save any data you need before deleting it.

1. From your local terminal, delete the workspace:

   ```sh
   coder delete my-first-workspace
   ```

   Example output (intermediate log lines omitted):

   ```text
   kkrick/my-first-workspace was last used 0 days ago
   > Confirm delete workspace? (yes/no) yes
   === ✔ Queued [0ms]
   ==> ⧗ Running
   ==> ⧗ Running
   === ✔ Running [945ms]
   ==> ⧗ Setting up
   === ✔ Setting up [139ms]
   ==> ⧗ Initializing Terraform Directory
   2026-12-10 07:49:40.759-08:00 Initializing modules...
   ...
   === ✔ Destroying workspace [3217ms]
   ==> ⧗ Cleaning Up
   === ✔ Cleaning Up [142ms]

   kkrick/my-first-workspace has been deleted at Dec 10 07:49:59!
   ```

1. Review and confirm the prompt, then wait for deletion to finish. Use `coder list` to verify that the workspace no longer appears.

For more options, run `coder --help` or append `--help` to a command, such as `coder create --help`.
