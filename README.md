# Neovim Containers

This repo contains Containerfiles and helpers to allow defining as code Neovim + NvChad setup for different purposes, so that they can ba reused without minimal setup (just run a container!), keep the host lean and avoid repeating myself every time.


## Containerfiles

Below is a list of Containerfiles in this repository and their purposes:

- **[Containerfile.nvchad.core](./Containerfile.nvchad.core)**: Provides a minimal 
Neovim + NvChad setup for general use (LUA is the only configured language)

- **[Containerfile.nvchad.python](./Containerfile.nvchad.python)**: Pre-configured for Python development:
  - Derived from core image.
  - Parsers for Python, Lua, json and yaml.
  - Pyright as language server.
  - Pylint for nvim-lint.
  - Debugpy for nvim-dap.
  - Conda to handle Python environments.
  - Minimal dev environment in `~/workspace`
  - When host volume is mounted from host, python env will need to be created manually. 
    - In `.pydev` directory in the workspace.
    - Somewhere else by definiing `PYDEV_PYTHON` environment variable.

## Usage

Run for editing a Python project:
```
podman run --rm -it -v <PROJECT_PATH>:/home/dev/workspace quay.io/mabadper/neovim/nvchad-python:latest
```


Custom function for `~/.bashrc` if your UID/GID match the container's (1000:1000)
```
nvpy() {
	[[ -z "$1" ]] && fullpath=$(realpath .) || fullpath=$(realpath "$1")
	name=$(basename "$fullpath")
	if [[ -d "$fullpath" ]]; then 
	       fulldir=$fullpath
	       cmd=""
	else
	       fulldir=$(dirname "$fullpath")
	       cmd="nvim /home/dev/workspace/$name"
	fi
	podman run --rm -it --userns=keep-id -v $fulldir:/home/dev/workspace quay.io/mabadper/neovim/nvchad-python:latest $cmd
}
```
