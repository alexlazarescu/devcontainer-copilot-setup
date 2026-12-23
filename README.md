# Copilot CLI workspace

This macOS setup runs Copilot CLI in a Podman devcontainer. The container uses
Ubuntu 26.04, runs as `ubuntu`, and installs Git, GitHub CLI and Copilot CLI
through Dev Container Features.

## Setup

1. Install [Podman](https://podman.io/docs/installation), Node.js and the
   [GitHub CLI](https://cli.github.com/). Install the Dev Container CLI:

   ```sh
   npm install -g @devcontainers/cli
   ```

2. Initialize and start the Podman machine, if it is not already running:

   ```sh
   podman machine init
   podman machine start
   ```

   `podman machine init` is only needed once. Use `podman machine list` to
   check for an existing machine.

3. Sign in to GitHub with an account that has access to Copilot, then create
   the Podman secret used by the container:

   ```sh
   gh auth login
   gh auth status
   gh auth token | podman secret create copilot-github-token -
   ```

4. Ensure the shared Copilot directory exists, then start the container from
   this workspace directory:

   ```sh
   mkdir -p "$HOME/.copilot"
   devcontainer up --workspace-folder . --docker-path podman
   ```

5. Start Copilot in the container:

   ```sh
   devcontainer exec --workspace-folder . --docker-path podman copilot
   ```

   Use `/model` to select an available GitHub model. The first build requires
   network access to the Ubuntu package repositories and feature registries.

For secret rotation, replace the Podman secret before recreating the container.
The workspace and the Mac's `~/.copilot` directory are bind mounts and are not
removed when the container is recreated.

## Shared state and security

Podman injects the `copilot-github-token` secret as both
`COPILOT_GITHUB_TOKEN` and `GH_TOKEN`. Processes in the container can read
these variables; use only trusted projects.
