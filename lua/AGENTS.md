# Repository Guidelines

## Project Structure & Module Organization

Run the commands below from the Git root, one level above this guide. This repository configures AstroNvim v4. The root `init.lua` bootstraps lazy.nvim. In `lua/`, `lazy_setup.lua` loads AstroNvim and imports the community and local plugin specs, `community.lua` lists AstroCommunity imports, and `polish.lua` runs after setup. Put plugin overrides in `lua/plugins/` and editor options, mappings, and autocommands in `lua/plugins/astrocore.lua`.

`lua/user_scripts/` holds shell utilities for project setup. Their supporting Docker, Python, and configuration templates live in `lua/user_scripts/project_files/`.

## Development Commands

- `nvim` launches the configuration when it is installed in Neovim's config directory. There is no separate build step.
- `:Lazy` shows plugin status and startup errors. Run `:Lazy sync` when you intend to install or update plugins, and review any resulting `lazy-lock.json` diff before committing.
- `stylua --check init.lua lua` checks Lua formatting. `selene init.lua lua` lints Lua with the repository's Neovim configuration. Both commands require their respective tools.

## Coding Style & Naming

Follow `.stylua.toml` for four-space indentation, Unix line endings, a 120-column formatting target, and a preference for double quotes. Name plugin spec files after the plugin, for example `nvim-dap-python.lua`. Return a lazy.nvim spec and use `opts` for settings that extend an existing plugin configuration.

## Testing Guidelines

The repository has no automated test suite or coverage requirement. Start Neovim, check `:messages` and `:checkhealth`, and exercise the changed behavior in a representative file. For a changed Bash script, run `bash -n path/to/script.sh` and try project generators in a disposable directory.

## Commit & Pull Request Guidelines

Git history uses short, lowercase subjects such as `add aerial config`. Use a specific subject that identifies the setting or plugin you changed. In a pull request, summarize the behavior change and how you verified it, link a related issue if one exists, and include a screenshot for visible UI changes.
