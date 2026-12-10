# AGENTS.md

Instructions for contributors and AI coding agents working on `wsl-ssh-setup`.

## Project boundaries

This project configures SSH access from another machine on the LAN to an SSH server inside WSL. Windows PowerShell scripts coordinate Windows firewall/network settings and WSL shell scripts configure sshd. Keep Windows and WSL responsibilities explicit.

## Compatibility and safety

- Preserve Windows PowerShell 5.1 compatibility in `.ps1` files unless the project explicitly raises its minimum version.
- Keep setup and teardown idempotent; teardown must only remove settings created by this project.
- Explain elevation, prompts, and network-mode consequences before changing behavior.
- Never log, store, or commit private SSH keys or credentials.
- Keep the classic portproxy path and mirrored networking behavior distinct and documented.
- Prefer tests that can run without changing the host firewall or WSL configuration; do not run destructive setup or teardown on the host as a test.

## README standard

Keep the README task-oriented: requirements, safe install/uninstall steps, connection instructions, supported modes, and troubleshooting. Maintain the network diagram when behavior changes; Mermaid labels should use relevant emojis and match the implementation. State platform limitations clearly and keep remote-script execution guidance.

## Validation

- Review PowerShell syntax and quoting for Windows PowerShell 5.1.
- Review Bash scripts for shell syntax and safe quoting.
- Check README commands against script parameters and existing behavior.
- Run only non-destructive static checks unless the user explicitly requests a live setup.

## README footer

- End the repository README with the shared Bedatty Engineering footer from [the organization README](https://github.com/Bedatty-Engineering/.github/blob/main/README.md). Keep it identical across repositories.
- Do not add a separate `Credits` section just to repeat Bedatty Engineering ownership or maintainer attribution. Keep license and copyright notices in their own section.

## Workflow naming

- Put repository maintenance in `.github/workflows/routine.yml`, including labels, stale item handling, merged-branch cleanup, and manual backmerge when the repository uses backmerge lanes.
- Keep this file as a thin caller of `modules-hub` at the repository tier.
- Do not name consumer workflows `self-*`; that prefix is reserved for `modules-hub` internal entrypoints. Name other workflows after their purpose.
