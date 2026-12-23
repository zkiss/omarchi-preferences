---
name: omarchy-preferences
description: Use alongside the Omarchy skill when changing the user's Omarchy desktop or shell setup. Keep reusable personal preferences in the omarchi-preferences repository so they survive a fresh install; do not capture temporary diagnostics or one-off repairs.
---

# Keep Omarchy preferences reproducible

When the user requests a change to their Omarchy setup, consider whether they would probably want the same behavior after reinstalling. Capture clearly durable preferences in the preferences repository as part of the same task, without waiting for a separate request. Follow the built-in `omarchy` skill for how to make the live change safely.

## Find the preferences checkout

This skill is linked into the user's global skill directories by the repository's `apply` script. Resolve the source of this skill (for example, `readlink -f "$HOME/.agents/skills/omarchy-preferences/SKILL.md"`) and use Git to find its checkout root. Verify it is the checkout of `zkiss/omarchi-preferences` (the actual repository name) and inspect its `apply` script and local changes before editing. If the checkout cannot be located or is unavailable, report that instead of modifying an unrelated repository.

## Decide what belongs

- Preserve deliberate, lasting choices: shortcuts, desktop or terminal behavior, aliases, shell functions, tools or plugins the user wants installed, and portable system configuration.
- Do not record temporary toggles, workarounds used only to diagnose a problem, generated state, caches, logs, credentials, tokens, keys, or other private data. The repository is public.
- Avoid copying machine-specific values such as disk IDs, mount paths, monitor identifiers, or hostname-dependent settings as universal defaults. Ask whether to preserve them if the user's intent is unclear; if useful, make the preference conditional on the relevant device.
- A change explicitly requested for this session only should remain local.

## Capture the change

1. Make and verify the requested live change using supported Omarchy commands or user configuration. Identify the specific settings that implement it; avoid sweeping backups or copying whole generated configuration trees.
2. Reflect just those settings in the existing source layout:
   - Hyprland binding overrides: `hypr/bindings.lua`.
   - Bash aliases, functions, or exports: `sh/config.d/*.sh`; custom executables: `bin/`.
   - Omarchy plugins: `plugins.manifest` (ID, repository URL, branch or `-`).
   - Portable system drop-ins: `system/` mirrors absolute system paths.
   - For other durable user configs or installs, use the existing layout if applicable, otherwise add the smallest necessary source file and idempotent step to `apply`. Prefer targeted overrides over replacement of Omarchy defaults.
3. Keep the fresh-install path working. Use explicit desired values rather than toggles, preserve unrelated preferences and local edits, and do not edit Omarchy's package-owned files. Verify the preference is actually applied by `apply`; use a disposable home or focused checks instead of rerunning the full installer on the live machine just to test it.
4. Review the relevant Git diff for correctness and sensitive or host-specific content. Tell the user what was captured or why a change was deliberately left local. Do not commit or push unpublished preferences unless authorized; make clear if the repo changes are still local.
