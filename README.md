# Dotfiles

Personal macOS dotfiles: zsh, vim, tmux, git, gradle, VS Code and agent config.
`dotbot` symlinks every file into `$HOME`, so editing a file here changes the live config immediately.

## Prerequisites

Install the tooling with the bundled scripts (macOS + Homebrew):

```shell
./brew.sh    # shells, editors, jdk, pyenv/nvm/jenv, gh, docker...
./pipx.sh    # tldr, dotbot
```

Includes: zsh, tmux, vim, git/gh, pyenv, nvm, jenv, pipx, gradle, direnv, fzf, jq, yq.
`dotbot` is required — it does the linking.

## Install

```shell
pip install dotbot
dotbot -c install.conf.yaml
```

The source → target map lives **only** in `install.conf.yaml`. Re-run dotbot after adding or moving files.

## Notes

- Commits and tags are SSH-signed with `~/.ssh/id_git_repositories`; register it on GitHub as a **signing** key to get "Verified".
- Git hooks reject protected branches and newly added `TODO` comments. Test policy with `bash git/policy_test.sh`.
- `.exports` is private (gitignored as `.exports_private`) and sourced by `.zshrc`.
- No CI. Check edits with `zsh -n`, `bash -n` or `python -m py_compile`.

## Terminal

| Item             | Value        |
| ---------------- | ------------ |
| Background color | 1E1E1E       |
| Text color       | D3D7CF       |
| Font             | Monospace 12 |

## Disclaimer

These are my personal dotfiles; they may or may not work on your machine. Use at your own risk.
